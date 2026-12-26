---
name: mat-to-df
description: Convert MATLAB .mat recordings (EEG, MEG, EMG, PSG or any multichannel time series, v5 or v7.3) into pandas .df pickles for model training. Use when building, extending or debugging a dataframe from .mat files, matching signals to text or labels, resampling, padding and masking, or splitting into train/val/test.
---

# Common .mat to .df workflow

A `.df` file here is a pandas pickle: write with `pd.to_pickle`, read with `pd.read_pickle`. Load only pickles you trust.

Only the config changes between datasets. The code in section 3 stays the same.

| Step | What you do | Output | Done when |
|---|---|---|---|
| 1. Inspect | Print the tree of one file per source | Notes on format, fields, shapes | You can name the signal, axes, rate and trial id |
| 2. Configure | Fill in one `Config` per source | `configs.py` | One file converts with the expected shape |
| 3. Convert | Run on all files | One shard per `.mat`, `drops.csv` | Kept + dropped = total, every drop has a reason |
| 4. Match | Join text or labels | Labelled dataframe | No unmatched rows **and** the pairing check passes |
| 5. Split | Split by group | `split` column | No group appears in two splits |
| 6. Check | Run `check()` | Printed report | All assertions pass |

Needs `numpy pandas scipy h5py`.

---

## 1. Inspect before writing any config

```python
from mat_to_df import tree
tree("raw/subject01.mat")
```

Answer these from the output and the dataset paper, not from the array shape alone:

- [ ] Which variable holds the signal, and is it one record per trial, one big array, or one continuous recording?
- [ ] Which axis is channels and which is time? How many channels are expected?
- [ ] Sampling rate and units (V or µV)?
- [ ] Are any channels reference, empty, EOG or trigger channels?
- [ ] What links a trial to its label: text in the file, an explicit id, or only its order?
- [ ] Has the signal already been filtered, re-referenced or cleaned?

**Formats.** Files up to v7 open with `scipy.io.loadmat`. Version 7.3 is HDF5 and needs `h5py`, which has two traps: axes come out **reversed**, and struct or cell fields are references that must be dereferenced. The loader below handles both, so either format gives the shape MATLAB shows.

| Layout | Looks like | `layout=` |
|---|---|---|
| Struct array, one record per trial | `data(i).rawData`, `data(i).content` | `"struct"` |
| One 3-D array, or a cell array of 2-D trials | `X` (trials × channels × time), `y` | `"array"` |
| One continuous recording plus event onsets | `eeg`, `onsets`, `codes` | `"continuous"` |

For EEGLAB `.set` or FieldTrip files, try the MNE-Python readers first. MATLAB `table`, `string` and other class objects are not readable this way; in MATLAB, convert them with `table2struct` or `cellstr` and save again.

---

## 2. Configure

```python
from mat_to_df import Config

cfg = Config(
    dataset="MyData",
    layout="struct",
    var="data",                      # variable holding the records
    signal="eeg",                    # field (struct) or variable (array/continuous)
    axes="ct",                       # as MATLAB shows it: c=channel, t=time, n=trial
    meta={"text": "content", "trial_id": "id"},   # output column -> field or variable
    subject_regex=r"(S\d+)",         # first group, matched on the file name
    n_channels=64,
    fs_in=500, fs_out=128,
    min_s=0.5, max_s=10.0,
    pad_channels=64, pad_time=1280,  # pad_time >= max_s * fs_out
)
```

| Decision | Default | Change it when |
|---|---|---|
| Resampling | `"poly"` (`resample_poly`, anti-aliased) | Use `"fft"` to reproduce a pipeline built on `scipy.signal.resample`; it assumes a periodic signal, so short trials can ring at the edges |
| Too long | Dropped | You decide to crop; then do it explicitly and record it |
| Channel padding | None beyond `pad_channels` | Several montages share one model |
| Filtering, re-referencing, artefact rejection | None | Your method needs it. Do it before resampling, and band-pass or notch **continuous** data before epoching |
| Normalisation | None | Do it in the data loader, with statistics from the **training split only** and real samples only (`mask == 1`) |

---

## 3. Code: save as `mat_to_df.py`

```python
"""Generic .mat (v5-v7.3) to pandas .df converter."""
from __future__ import annotations
import re
from dataclasses import dataclass, field
from fractions import Fraction
from pathlib import Path

import h5py
import numpy as np
import pandas as pd
import scipy.io
import scipy.signal


# ---------- reading ----------
def _attr(obj, name):
    v = obj.attrs.get(name, b"")
    return v.decode() if isinstance(v, bytes) else v


def _is_struct_array(g):
    """v7.3 struct arrays: every field is a reference dataset with no class."""
    return len(g) > 0 and all(
        isinstance(d, h5py.Dataset) and d.dtype == h5py.ref_dtype
        and "MATLAB_class" not in d.attrs for d in g.values())


def _h5(f, obj, fields=None):
    """HDF5 node -> Python, with axes in MATLAB order."""
    if isinstance(obj, h5py.Group):
        if _attr(obj, "MATLAB_sparse"):
            raise TypeError(f"{obj.name}: sparse matrix, save as full() in MATLAB")
        keys = [k for k in obj if fields is None or k in fields]
        if _is_struct_array(obj):
            refs = {k: obj[k][()].ravel() for k in keys}
            n = next(iter(obj.values())).size
            return [{k: _h5(f, f[refs[k][i]]) for k in keys} for i in range(n)]
        return {k: _h5(f, obj[k]) for k in keys}
    cls = _attr(obj, "MATLAB_class")
    if "MATLAB_empty" in obj.attrs and obj.attrs["MATLAB_empty"]:
        return "" if cls == "char" else np.empty(0)
    if obj.dtype == h5py.ref_dtype:                      # cell array
        return [_h5(f, f[r]) for r in obj[()].ravel()]
    a = obj[()]
    if a.dtype.names == ("real", "imag"):
        a = a["real"] + 1j * a["imag"]
    a = np.asarray(a).T                                  # undo HDF5 axis reversal
    if cls == "char":
        rows = ["".join(map(chr, r)) for r in np.atleast_2d(a)]
        return rows[0] if len(rows) == 1 else rows
    if cls == "logical":
        a = a.astype(bool)
    a = a.squeeze()
    return a.item() if a.ndim == 0 else a


def load_mat(path, variables=None, fields=None):
    """Load selected variables; `fields` limits top-level struct fields (v7.3)."""
    if h5py.is_hdf5(path):
        with h5py.File(path, "r") as f:
            names = [k for k in f if not k.startswith("#")
                     and (variables is None or k in variables)]
            return {k: _h5(f, f[k], fields) for k in names}
    m = scipy.io.loadmat(path, simplify_cells=True, variable_names=variables)
    return {k: v for k, v in m.items() if not k.startswith("__")}


def tree(path, max_depth=4):
    """Print names, types and shapes. Lists show their first element only."""
    def show(name, x, d):
        pad = "  " * d
        if isinstance(x, dict):
            print(f"{pad}{name}: struct")
            if d < max_depth:
                for k, v in x.items():
                    show(k, v, d + 1)
        elif isinstance(x, list) or (isinstance(x, np.ndarray) and x.dtype == object):
            print(f"{pad}{name}: list of {len(x)}")
            if len(x) and d < max_depth:
                show("[0]", x[0], d + 1)
        elif isinstance(x, np.ndarray):
            print(f"{pad}{name}: {x.dtype} {x.shape}")
        else:
            print(f"{pad}{name}: {type(x).__name__} = {str(x)[:60]!r}")
    print("v7.3 (HDF5)" if h5py.is_hdf5(path) else "v5-v7")
    for k, v in load_mat(path).items():
        show(k, v, 0)


# ---------- config ----------
@dataclass
class Config:
    dataset: str
    layout: str                       # struct | array | continuous
    signal: str
    n_channels: int
    fs_in: float
    fs_out: float
    pad_channels: int
    pad_time: int
    var: str | None = None            # struct layout: may be dotted, e.g. "S.trials"
    axes: str = "ct"                  # array layout: include n, e.g. "nct"
    meta: dict = field(default_factory=dict)
    extra: dict = field(default_factory=dict)       # constant columns, e.g. task
    subject_regex: str = r"^([^_]+)"
    zero_channels: tuple = ()         # 0-based; asserted all-zero, then removed
    min_s: float = 0.0
    max_s: float = float("inf")
    resample: str = "poly"            # poly | fft
    onsets: str | None = None         # continuous layout: 1-based sample indices
    window_s: tuple = (0.0, 1.0)


class Drop(Exception):
    """A trial that is excluded for a stated reason."""


# ---------- trials ----------
def _get(d, dotted):
    for k in dotted.split("."):
        d = d[k]
    return d


def _column(m, name, n):
    v = _get(m, name)
    v = [v] if isinstance(v, str) or np.ndim(v) == 0 else list(v)
    if len(v) != n:
        raise ValueError(f"{name}: {len(v)} values for {n} trials")
    return v


def iter_trials(path, cfg):
    """Yield (index, signal, axes, meta) for every trial in one file."""
    if cfg.layout == "struct":
        root, *rest = cfg.var.split(".")
        want = None if rest else {p.split(".")[0] for p in
                                  [cfg.signal, *cfg.meta.values()]}
        recs = _get(load_mat(path, [root], want), cfg.var)
        for i, r in enumerate([recs] if isinstance(recs, dict) else recs):
            yield i, _get(r, cfg.signal), cfg.axes, {
                c: _get(r, k) for c, k in cfg.meta.items()}
        return

    names = [cfg.signal, *cfg.meta.values()] + ([cfg.onsets] if cfg.onsets else [])
    m = load_mat(path, sorted({n.split(".")[0] for n in names}))
    x = _get(m, cfg.signal)
    if cfg.layout == "array":
        axes = cfg.axes.replace("n", "")
        if isinstance(x, list) or x.dtype == object:     # cell array
            trials = list(x)
        elif x.ndim == 3:
            trials = list(np.moveaxis(x, cfg.axes.index("n"), 0))
        else:                                            # a single trial, squeezed
            trials = [x]
        cols = {c: _column(m, k, len(trials)) for c, k in cfg.meta.items()}
        for i, t in enumerate(trials):
            yield i, t, axes, {c: v[i] for c, v in cols.items()}
    elif cfg.layout == "continuous":
        x = np.atleast_2d(x)
        x = x if cfg.axes == "ct" else x.T
        on = np.atleast_1d(_get(m, cfg.onsets)).astype(int) - 1
        cols = {c: _column(m, k, len(on)) for c, k in cfg.meta.items()}
        a, b = (int(round(s * cfg.fs_in)) for s in cfg.window_s)
        for i, o in enumerate(on):
            ok = o + a >= 0 and o + b <= x.shape[1]
            yield i, (x[:, o + a:o + b] if ok else None), "ct", {
                c: v[i] for c, v in cols.items()}
    else:
        raise ValueError(f"unknown layout {cfg.layout!r}")


def process(sig, axes, cfg):
    """One trial -> (pad_time, pad_channels) float32, mask, true length."""
    if sig is None:
        raise Drop("window outside recording")
    x = np.asarray(sig)
    if x.size <= 1:
        raise Drop("missing signal")
    x = np.atleast_2d(x)
    if axes == "tc" and np.ndim(sig) == 2:
        x = x.T
    if x.shape[0] != cfg.n_channels:                     # config error, not a bad trial
        raise ValueError(f"expected {cfg.n_channels} channels, got shape {x.shape}")
    if not np.isfinite(x).all():
        raise Drop("NaN or inf")
    if cfg.zero_channels:
        z = list(cfg.zero_channels)
        if np.any(x[z]):
            raise ValueError(f"channels {z} are not all zero")
        x = np.delete(x, z, axis=0)
    dur = x.shape[1] / cfg.fs_in
    if dur < cfg.min_s:
        raise Drop("too short")
    if dur > cfg.max_s:
        raise Drop("too long")
    x = x.astype(np.float64)
    if cfg.fs_in != cfg.fs_out:
        if cfg.resample == "fft":
            x = scipy.signal.resample(x, int(x.shape[1] * cfg.fs_out / cfg.fs_in), axis=1)
        else:
            r = Fraction(cfg.fs_out / cfg.fs_in).limit_denominator(10000)
            x = scipy.signal.resample_poly(x, r.numerator, r.denominator, axis=1)
    c, n = x.shape
    if c > cfg.pad_channels or n > cfg.pad_time:
        raise ValueError(f"({c}, {n}) does not fit the padded size")
    out = np.zeros((cfg.pad_time, cfg.pad_channels), np.float32)
    out[:n, :c] = x.T
    mask = np.zeros(cfg.pad_time, np.int8)
    mask[:n] = 1
    return out, mask, n


# ---------- converting ----------
def convert_file(path, cfg):
    path = Path(path)
    hit = re.search(cfg.subject_regex, path.stem)
    if not hit:
        raise ValueError(f"no subject in {path.name}")
    rows, drops = [], []
    for i, sig, axes, meta in iter_trials(path, cfg):
        key = dict(uid=f"{cfg.dataset}|{path.stem}|{i}", dataset=cfg.dataset,
                   subject=hit.group(1), source_file=path.name, trial_index=i)
        try:
            x, mask, n = process(sig, axes, cfg)
        except Drop as e:
            drops.append({**key, "reason": str(e)})
            continue
        rows.append({**key, **cfg.extra, **meta, "signal": x, "mask": mask,
                     "n_samples": n, "duration_s": n / cfg.fs_out})
    return pd.DataFrame(rows), drops


def convert(paths, cfg, out_dir):
    """One shard per file, so a crash or a new subject costs one file."""
    out = Path(out_dir)
    out.mkdir(parents=True, exist_ok=True)
    drops, kept = [], 0
    for p in sorted(map(Path, paths)):
        df, d = convert_file(p, cfg)
        df.to_pickle(out / f"{cfg.dataset}__{p.stem}.df")
        drops += d
        kept += len(df)
        print(f"{p.name}: kept {len(df)}, dropped {len(d)}")
    cols = ["uid", "dataset", "subject", "source_file", "trial_index", "reason"]
    drops = pd.DataFrame(drops, columns=cols)
    drops.to_csv(out / f"{cfg.dataset}__drops.csv", index=False)
    print(f"TOTAL kept {kept} of {kept + len(drops)}")
    print(drops["reason"].value_counts().to_string())


def load_shards(out_dir):
    df = pd.concat([pd.read_pickle(p) for p in sorted(Path(out_dir).glob("*__*.df"))],
                   ignore_index=True)
    assert df["uid"].is_unique, "duplicate uid: same file name in two folders?"
    return df


# ---------- labels, split, checks ----------
def match_labels(df, labels, on):
    """Many trials to one label row. Fails on duplicate keys or missing labels."""
    out = df.merge(labels, on=on, how="left", validate="m:1", indicator="_m")
    bad = out["_m"] != "both"
    if bad.any():
        raise ValueError(f"{bad.sum()} unmatched, e.g.\n{out.loc[bad, on].head()}")
    return out.drop(columns="_m")


def split_by_group(df, group, frac=(0.8, 0.1, 0.1), seed=42):
    """Assign whole groups (subject, text id, session) to one split."""
    g = np.array(sorted(df[group].unique()))
    np.random.default_rng(seed).shuffle(g)
    a, b = np.round(np.cumsum(frac)[:2] * len(g)).astype(int)
    where = {k: "train" if i < a else "val" if i < b else "test"
             for i, k in enumerate(g)}
    return df.assign(split=df[group].map(where))


def check(df, cfg, group=None, text=None):
    assert df["uid"].is_unique
    for x, m, n in zip(df["signal"], df["mask"], df["n_samples"]):
        assert x.shape == (cfg.pad_time, cfg.pad_channels) and x.dtype == np.float32
        assert m.sum() == n and m[:n].all() and not x[n:].any()
        assert np.isfinite(x).all() and x[:n].any()
    if group:
        assert (df.groupby(group)["split"].nunique() == 1).all(), "group leakage"
        print(df["split"].value_counts().to_string())
    if text:
        rho = df["n_samples"].corr(df[text].str.len(), method="spearman")
        print(f"signal length vs text length: Spearman {rho:.2f}")
    print("all assertions passed")
```

---

## 4. Run

```python
from pathlib import Path
import pandas as pd
from mat_to_df import convert, load_shards, match_labels, split_by_group, check

convert(Path("raw").glob("*.mat"), cfg, "tmp/shards")
df = load_shards("tmp/shards")
df = match_labels(df, pd.read_csv("labels.csv"), on=["trial_id"])
df = split_by_group(df, group="subject")
check(df, cfg, group="subject", text="text")
df.to_pickle("tmp/mydata.df")
```

**Row schema:** `uid`, `dataset`, `subject`, `source_file`, `trial_index`, your `meta` and `extra` columns, `signal` (time × channels, float32), `mask` (1 = real sample), `n_samples`, `duration_s`, then label columns and `split`.

**Size:** each row takes `pad_time × pad_channels × 4` bytes, so 1280 × 128 is about 0.66 MB and 20,000 rows about 13 GB. If the full dataframe does not fit in RAM, keep the shards and load them per subject.

---

## 5. Matching signals to labels

This step fails silently, so prefer the strongest key available:

1. **Explicit trial id** in both the file and the label table.
2. **Text or stimulus name** stored in the file. Fix typos with one shared lookup, and treat repeated stimuli separately: text alone cannot tell them apart.
3. **Order of presentation.** Last resort. Use `trial_index`, never the dataframe row number, and never shuffle or drop rows first.

**A 100% match rate does not show the pairing is right.** It only shows that every key exists in the table. Test the pairing with something that did not take part in the join:

| Data | Independent check |
|---|---|
| Self-paced reading | Signal length rises with text length |
| Speech or audio | Signal length equals stimulus duration |
| Any | A count or duration stored in the record agrees with the label |
| Event-related | The class average shows the known response |

Compare the result with the same check on shuffled labels. If the two look alike, the mapping is wrong: do not use the labels. Fixed-length trials cannot use a length check.

---

## 6. Splitting

Split by whatever the paper claims to generalise to. A random split over rows leaks.

| Claim | `group=` |
|---|---|
| New people | `subject` |
| New sentences or stimuli | a stimulus id, `pd.factorize(df["text"])[0]` |
| New sessions | subject + session |
| New people **and** new stimuli | Hold out both, and discard the mixed rows |

If the same stimulus appears in several datasets or tasks, compute its id over the combined table so it cannot land in two splits.

---

## 7. Common failures

| Symptom | Likely cause |
|---|---|
| `expected N channels, got shape (T, N)` | Wrong `axes`; use `"tc"` |
| `KeyError` on a field | Wrong `var`, or a nested field: use a dotted name |
| Text is a list of numbers | Character codes from a hand-written h5py reader; use `load_mat` |
| `channels are not all zero` | This source differs from the others; do not reuse the config |
| One subject has far fewer trials | Missing recordings; read `drops.csv` before continuing |
| Amplitudes differ by about 10⁶ between sources | Volts versus microvolts |
| Loss is NaN | Masked attention over an all-zero mask, or division by a zero-variance padded channel |

---

## 8. Adding a dataset

1. Run `tree()` on one file **per source**, even within one dataset: releases of the same corpus can differ in format, channels and fields.
2. Copy a config and change it. Do not edit the code for one dataset.
3. Convert one file and plot one trial next to the raw signal.
4. Convert all, then compare the kept count with the number in the dataset paper.
5. Record in the project notes: source version, config, kept and dropped counts, pairing check result.

### Example: ZuCo

```python
common = dict(layout="struct", var="sentenceData", signal="rawData", axes="ct",
              meta={"text": "content"}, n_channels=105, zero_channels=(104,),
              fs_in=500, fs_out=128, min_s=0.5, max_s=10.0,
              pad_channels=128, pad_time=1280, resample="fft")
zuco1_sr = Config(dataset="ZuCo1-SR", extra={"task": "task1"},
                  subject_regex=r"(Z[A-Z]{2})", **common)      # v5
zuco2_nr = Config(dataset="ZuCo2-NR", extra={"task": "task2"},
                  subject_regex=r"(Y[A-Z]{2})", **common)      # v7.3, same config
```

Check `subject_regex` against your file names. The held-out ZuCo2 benchmarking files need their own config: they have no `content` field and their 105th channel is not zero. Their sentence mapping is unresolved, so convert the signal only.
