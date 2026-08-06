

# Active Learning Studio

**Label less, get a model standing sooner — an active-learning labeling tool**

A single executable · 100% offline · GUI and headless CLI in one

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)


Instead of labeling everything, it asks you about whatever the model is least sure of. The
model retrains after every single label, and the decision boundary moves on screen as it does.

Measured, it reaches the same accuracy with **51-66% fewer labels** than choosing at random
(see [BENCHMARK.md](BENCHMARK.md)). Accuracy is always reported on the **holdout** — never on
the points the model just trained on.

**Single-label classification only.** No detection, segmentation or NER, and no team features.

---

## Install

Download `active-learning.exe` from the releases and run it — no installation, no runtime, no
internet. The installer in `installer/` additionally registers Start menu and uninstall entries.

```bash
cargo build --release    # or build it: Rust 1.85+, pinned by rust-toolchain.toml
```

<details>
<summary>Packages needed for a Linux build</summary>

```bash
sudo apt-get install -y libgtk-3-dev libxcb-render0-dev libxcb-shape0-dev \
  libxcb-xfixes0-dev libxkbcommon-dev libssl-dev libgl1-mesa-dev
sudo apt-get install -y fonts-noto-cjk    # for CJK text in your data
```
</details>

## GUI

Run it with no arguments.

1. **Open data** — `Open CSV` or `Open image folder`. Synthetic data is loaded by default.
2. **Answer** — the current item appears at the top centre; press `1`-`9` to label it.
3. **Export** — labels as JSON/CSV/COCO, the audit log as CSV.

| Key / action | What it does |
|---|---|
| `1` - `9` | Label with that class |
| `Enter` | Accept the model's prediction as is |
| `Ctrl` + `Z` | Undo (500 steps) |
| Click a point | Move it to the front of the query queue |
| Double-click it | Cancel that selection (labels are untouched) |
| Hover a point | Preview the probabilities and the thumbnail |

Work is saved automatically every 2 minutes, every 20 labels (stretching to 250 on large
datasets) and on close. After an abnormal exit, restart and use **`Recover autosave`**.

### Data formats

| Format | Rules |
|---|---|
| **CSV (numeric)** | Numeric columns are the features; a `label`/`class`/`target`/`y` column is read as ground truth |
| **CSV (text)** | With no numeric column, text columns become a 256-dimensional hash embedding |
| **Image folder** | **Subfolder name = class** — `dataset/cat/*.png`, `dataset/dog/*.png` |

## CLI

Passing any argument runs it without a GUI.

```bash
# one AL simulation (ground-truth labels act as the oracle)
active-learning run --data data.csv --strategy entropy --budget 200 --out-labels labels.json

# compare strategies
active-learning eval --data data.csv --strategies entropy,coreset,random --out cmp.csv

# find error candidates among labels you already have
active-learning review --data labeled.csv --top 30 --out suspects.csv

# duplicates and outliers, before labeling
active-learning hygiene --data data.csv --top 20
```

`--data` takes `synthetic:K`, a `.csv` or an image folder. `--json` prints machine-readable
output, `--recipe FILE` loads settings from JSON, and `--help` lists every option. An unknown
option is **an error**, not a silent default.

## Query strategies

| Strategy | Picks | When |
|---|---|---|
| `least-confidence` | Lowest top probability | **Default** — the most stable in measurement |
| `margin` | Smallest gap between the top two | Many classes |
| `entropy` | Most uncertain distribution | Also a good default |
| `bald` | Largest disagreement across an ensemble | Costs more training |
| `coreset` | Broadest coverage of the space | **Cold start, zero labels** |
| `random` | At random | The baseline |

With no labels at all, k-center diversity selection is used regardless of the strategy. On easy
data active learning gains nothing over random and can lose — cases in BENCHMARK.md section 5.

## Library

`active-learning = { path = "../active-learning" }`

```rust
use active_learning::{al::{self, Strategy}, data, model::SoftmaxModel};
use rand::{rngs::StdRng, SeedableRng};

let mut rng = StdRng::seed_from_u64(0);
let ds = data::synthetic(3, &mut rng);
let model = SoftmaxModel::new(3, ds.dim);
let picks = al::select_queries(Strategy::Entropy, &ds, &model, &[], 5, &mut rng);
```

## Development

```bash
cargo test --all-targets --all-features   # --all-features is required: with `testdata` off,
                                          #   the GUI invariant matrix is not compiled at all
cargo clippy --all-targets --all-features -- -D warnings
cargo fmt --all -- --check
```

Releasing is `packaging/release.ps1`, followed by `verify-installer.ps1` and
`verify-doc-numbers.ps1` — see [DEPLOYMENT_READINESS.md](DEPLOYMENT_READINESS.md).


## Licence

[MIT](LICENSE) — Copyright (c) 2026 lightgo · lightgo1230@gmail.com
