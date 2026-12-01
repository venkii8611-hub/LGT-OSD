# LGT-OSD

Code for **"A Lightweight Graph Transformer with Energy Based Open Set Distillation for Cross Domain Intrusion Detection on Edge Gateways"** (Venkatesh R and Kumareshan N, submitted to *Discover Computing*).

LGT-OSD encodes every one-second window of flow fragments twice, as a sequence of flow tokens and as a bipartite host–flow graph, and reads both views with one parameter-shared Graph-Transformer. A four-block teacher, trained with class-balanced cross-entropy and an energy loss, is distilled into a two-block student (112,035 parameters). The student is pruned to a 2:4 pattern, quantised to INT8 and deployed on a gateway with an energy-based reject option.

The repository covers the whole study. It regenerates flows from packet captures, transfers labels, builds the blocked and time-ordered splits and the dual-view windows, and trains the teacher and student. It then compresses and exports the model, runs every baseline, the open-set, cross-corpus and robustness experiments and the statistics, measures performance on device, and regenerates every results table from the per-window prediction files.



---

## Where each part of the paper lives

| Manuscript | Code |
|---|---|
| §3.1 fragments, export-time windows (Eqs. 1–2) | `lgtosd/data/meter.py`, `lgtosd/data/runs.py::assign_windows` |
| §3.2 taxonomy (Eq. 3), dominant-attack rule, Table 2 | `lgtosd/data/taxonomy.py`, `lgtosd/data/windows.py::dominant_label` |
| §4.2 split-first firewall, Fig. 3 | `lgtosd/pipeline.py`, `lgtosd/data/features.py` |
| §4.3.1 degree-stratified token sampling, summary token [S] | `lgtosd/data/windows.py::select_tokens`, `build_window` |
| §4.3.2 host descriptors, degree cap, aggregate node h\* (Eqs. 12–13) | `lgtosd/data/windows.py`, `lgtosd/data/graph.py` |
| §4.4 shared Graph-Transformer (Eqs. 14–16), Fig. 5 | `lgtosd/models/lgt.py` |
| §4.5 energy head, Mixup and high-energy-tail outliers (Eqs. 17–18) | `lgtosd/train/trainer.py::OutlierSampler`, `lgtosd/train/losses.py` |
| §4.6 distillation (Eqs. 19–23), Algorithm 2 | `lgtosd/train/trainer.py::train`, `scripts/03_train_lgt.py` |
| §4.7 2:4 pruning, INT8 PTQ, QAT fallback, export, Algorithm 3 | `lgtosd/train/compress.py` |
| §4.8 gateway inference, top-4 edges, Algorithm 4 | `lgtosd/deploy/gateway.py` |
| §5.1 flow regeneration and label transfer | `scripts/01_regenerate_flows.py`, `lgtosd/data/labels.py` |
| §5.3 blocked / time-ordered / open-set / LODO splits | `lgtosd/data/splits.py`, `scripts/02_build_windows.py` |
| §5.4 baselines, window vote, Grey Wolf wrappers | `lgtosd/models/baselines.py`, `flow_models.py`, `gwo.py`, `scripts/04_baselines.py` |
| §5.5 metrics and statistics | `lgtosd/eval/metrics.py`, `lgtosd/eval/stats.py` |
| §6.3 open-set scores (MSP, OpenMax, energy, Mahalanobis, kNN, AE) | `lgtosd/eval/openset.py` |
| §6.3 external test on IoT-23 | `scripts/10_external_test.py` |
| §6.5 Tables 9–12, power | `lgtosd/eval/complexity.py`, `scripts/06_benchmark.py`, `lgtosd/deploy/lean_bench.py` |
| §6.6 ablation, token rules, chaff, L / N_max, Δt | `scripts/03_train_lgt.py --no-*`, `02_build_windows.py --token-rule/--L/--n-max/--dt`, `07_robustness.py --chaff` |
| §6.7 noise and constrained PGD | `lgtosd/eval/robustness.py`, `scripts/07_robustness.py` |
| §6.8 sliding-window threshold | `lgtosd/eval/openset.py::SlidingTau`, `scripts/08_threshold_drift.py` |
| §4.6 / Appendix C grids | `scripts/05_grid_search.py` |
| All results tables (4–8, 13–16, B1–B3) | `scripts/09_tables.py` |

`tests/test_model.py` checks that the student and teacher have exactly the 112,035 and 833,783 parameters of Table 9, that the analytic MAC count gives 14.9 MFLOPs, that predictions do not change when host indices are permuted (the address-permutation test of §6.1), that every flow node has at most two host edges, and that the ONNX export reproduces the PyTorch outputs.

---

## Installation

```bash
git clone https://github.com/<user>/lgt-osd.git && cd lgt-osd
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt          # workstation: training, evaluation, tables
pytest -q                                 # 16 unit tests
```

On the gateway, install only `requirements-gateway.txt`. It needs numpy, PyYAML, NFStream and either `tflite-runtime` or `onnxruntime`, but no PyTorch, pandas or scikit-learn (see "Gateway" below).

## Quick start on synthetic data

```bash
bash scripts/smoke_test.sh               # ~15 min on a laptop CPU; writes results/tables.md
```

## Reproducing the paper

1. **Download the captures.** CICIoT2023 PCAPs (UNB CIC), Edge-IIoTset PCAPs (IEEE DataPort), ToN_IoT network PCAPs and the `Network_dataset_*.csv` files (UNSW), and IoT-23 (Stratosphere Lab).
2. **Edit `configs/corpora.yaml`.** Set the paths, and copy the per-scenario **attacker addresses** for CICIoT2023 and Edge-IIoTset from each release's documentation; the shipped values are placeholders.
3. **Run the matrix.**
   ```bash
   bash scripts/run_all.sh
   ```
   or run single steps:
   ```bash
   python scripts/01_regenerate_flows.py --corpus cic
   python scripts/02_build_windows.py --corpora cic --protocol blocked --split 0            # + --fold A|B|C, --protocol time
   python scripts/03_train_lgt.py --data data/windows/cic_blocked_s0 --seed 0 --tflite
   python scripts/04_baselines.py --data data/windows/cic_blocked_s0 --seed 0
   python scripts/02_build_windows.py --corpora cic,edge,ton --train cic,edge --test ton --split 0   # LODO
   python scripts/09_tables.py
   ```
4. **Outputs.** `runs/<dataset>/<variant>/seed<r>/` holds `metrics.json`, `pred_test.csv` (one row per test window: labels, INT8/FP32/teacher predictions, energies and every open-set score), `pred_cal.csv`, the model files, and `robustness.json` or `threshold_drift.json` where applicable. `results/tables.md` and `results/tables/*.csv` are regenerated from these files. Upload `data/windows/*/manifest.json`, the split indices (`*_meta.csv`) and the `pred_*.csv` files with the paper (Section 5.7).

Approximate cost on one RTX 4090: about 25 min per (split, seed, fold) for teacher, student and compression on CICIoT2023, plus about 40 min for all baselines.

## Gateway

```bash
# on the workstation: export TFLite INT8 for the Raspberry Pi (needs onnx2tf + tensorflow)
python scripts/03_train_lgt.py --data data/windows/cic_blocked_s0 --seed 0 --tflite
# copy to the Pi: runs/.../tflite/*full_integer_quant.tflite, data/windows/cic_blocked_s0/features.json, runs/.../metrics.json
pip install -r requirements-gateway.txt
python -m lgtosd.deploy.gateway --model student_int8.tflite --features features.json --metrics metrics.json --interface eth0
```

Each window produces one JSON line with the decision (family or `reject`), the free energy, the four highest-weighted attention edges and per-stage timings. `features.json` holds the scaler fitted on the training partition, so the gateway process needs neither scikit-learn nor pandas. On x86 with ONNX Runtime, the lean benchmark peaks at about 64 MB RSS.

**Measurements for Tables 11 and 12 (run on the device):**

```bash
python scripts/06_benchmark.py --model student_int8.tflite --data data/windows/cic_blocked_s0 --threads 1 --repeats 10
python scripts/06_benchmark.py --model ... --data ... --metrics metrics.json --frag data/fragments/cic.parquet --rates 500,5000,20000
python scripts/06_benchmark.py --model ... --data ... --pcap sample.pcap        # NFStream metering CPU cost
python scripts/06_benchmark.py --tables-only                                    # Tables 9-10 (analytic)
```

Measure power with an inline USB-C meter while the benchmark runs with `--repeats 10`. Record idle power with the meter process stopped, and report board-level energy (P × t) and energy above idle, as described in Section 5.6.

---

## Implementation notes and known differences from the manuscript text

Please check these points against the revised manuscript before submission.

1. **Idle timeout.** The meter uses an **idle timeout of 1 s** (`configs/default.yaml`), whereas the manuscript's highlighted value is 15 s. With a 15 s idle timeout, flows shorter than one second would be exported, and therefore detected, up to 15 s after they end, which contradicts the ~1 s detection delay reported in Section 6.5. Either keep 1 s and update Section 5.1, or set 15 s and report the longer delay.
2. **Table 9 rounding.** The analytic count gives 196.9 K MACs for the teacher's attention scores per block and 58.199 M for all teacher blocks. The manuscript has 196.6 K and 58.197 M; the teacher total (58.36 M MACs, 116.7 MFLOPs) is unchanged.
3. **Window transformer size.** The re-implemented window transformer uses an FFN width of 192, which gives the 0.091 M parameters of Table 11.
4. **INT8 file size.** The ONNX INT8 file (QDQ format, used on the Orin NX) is larger than the TFLite file because of its quantise/dequantise metadata. Report the TFLite size from `--tflite` for the Pi (Table 10).
5. **Constrained PGD (§6.7).** The attack perturbs the *tokenised* attack fragments and updates the byte and packet totals of `[S]`; host descriptors are not recomputed, and derived rates are recomputed only when their components are among the 32 selected features. If you need exact re-windowing, apply the perturbation to the fragment table and rebuild the windows with `02_build_windows.py`.
6. **Grid-search AUROC (Appendix C).** On the inner fold only known families are available, so validation AUROC compares inner-validation windows with Mixup windows built from them.
7. **E-GraphSAGE** is implemented in plain PyTorch on the same dense host–flow graph rather than with PyTorch Geometric. It follows the original algorithm: constant host inputs, edge-feature aggregation, and edge embeddings formed by concatenating the two endpoint embeddings. **GTAE-IDS** is not implemented (positioned, not ranked).
8. **Labels for CICIoT2023 and Edge-IIoTset** come from the attacker-address rule, so they are only as good as the attacker lists you enter in `configs/corpora.yaml`. Run `lgtosd.data.labels.audit_sample` to draw the 500-window audit of Section 5.1.
9. **Optuna.** `04_baselines.py` trains each baseline with the default hyperparameters given in the code. The 50-trial search of Section 5.4 needs a wrapper around the same functions; `optuna` is listed as optional.

## Repository layout

```
configs/            default.yaml (all hyperparameters), corpora.yaml (paths, attacker IPs)
lgtosd/data/        meter, labels, taxonomy, runs, splits, features, windows, graph, dataset, synthetic
lgtosd/models/      lgt.py (teacher/student/window transformer), baselines.py, flow_models.py, gwo.py
lgtosd/train/       losses.py, trainer.py, compress.py
lgtosd/eval/        metrics.py, openset.py, stats.py, complexity.py, robustness.py
lgtosd/deploy/      gateway.py (live loop), lean_bench.py (latency / RSS without PyTorch)
scripts/            01-10 numbered steps, run_all.sh, smoke_test.sh
tests/              unit tests
```

## Citation

See `CITATION.cff`. Released under the MIT licence.
