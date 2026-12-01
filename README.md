# FZTT: Federated Zero-Trust Training

Code for the paper *FZTT: A Zero-Trust Aggregation Framework for Backdoor-Resilient
Federated Learning in IoT*.

FZTT is a server-side aggregation rule for federated learning. It keeps a behavioural
baseline of every client's update norms, flags updates that deviate from that baseline,
keeps a persistent trust score per client, and excludes or down-weights clients with
low trust. It needs no trusted dataset on the server and no change to local training.

This repository contains everything needed to reproduce every table and figure of the
paper: data preparation, the federated-learning simulation (FedAvg, FZTT, and the
baselines coordinate-wise median, Multi-Krum, a plain norm filter, FLTrust, and
FoolsGold), and the scripts that build the tables and figures.

## Requirements

- Python 3.10 or later (the paper used Python 3.13.18 and NumPy 2.5.3)
- `numpy`, `matplotlib` â experiments, tables and figures
- `pandas` â preparation of Edge-IIoTset
- `torch` â only for the CICIDS2017 preparation scripts in `data_prep/`

```bash
pip install numpy matplotlib pandas torch
```

The experiments themselves use NumPy only and run on a CPU. `ptload.py` reads the
prepared `.pt` files without PyTorch.

## Repository layout

```
data_prep/               CICIDS2017 preparation: client partition, poisoning, triggered test set
data/                    prepared CICIDS2017 data (created by data_prep/, see below)
edge/                    Edge-IIoTset (Section 4.11): preparation, experiments, Figure A1
results/                 raw results (CSV/JSON) of every run reported in the paper
fztt_v2.py               main pipeline: Sections 4.1-4.6, 4.9, parts of 4.1/4.8/4.13
fztt_real.py             attacks during calibration and persistent-trust ablation (Sections 4.7-4.8)
fztt_gen.py              label skew and deeper model (Section 4.10), per-class results (Section 4.1)
fztt_r2.py               trust-aware baselines and sensitivity analyses (Sections 4.12-4.13)
fztt_exp.py, ptload.py   shared model, training, metrics, and data loading
make_v2.py, make_tables.py, make_fig.py, analyze.py, make_gen_tables.py, analyze_r2.py
                         tables and figures from the CSV files in results/
```

`results/` already contains the raw results of all runs in the paper, so every table
and figure can be rebuilt without rerunning the experiments (see
[Rebuilding tables and figures](#rebuilding-tables-and-figures-without-rerunning)).

## 1. Data

### CICIDS2017 (main dataset)

We use **CIC-IDS-2017 V2**, a normalized version of CIC-IDS2017 with an additional
synthetic class (Comb), published on Zenodo: <https://zenodo.org/records/10141593>.
It has 78 features and 16 classes; class indices follow the alphabetical order of the
class names (0 = BENIGN, âŠ, 11 = PortScan, âŠ).

1. **Split into training, validation and test partitions** (70/15/15, stratified by
   class). This produces `cicids2017_prepared/{train,val,test}.pt`, each a dict with
   tensors `X` (flows Ã 78) and `y` (labels).

   > **TODO (authors):** add the script that creates `cicids2017_prepared/` from the
   > Zenodo files.

2. **Partition the training data among 20 clients** (Dirichlet Î± = 0.3, at least 2,000
   flows per client, 10% local validation per client, seed 42):

   ```bash
   cd data_prep
   python prepare_cicids2017.py          # reads cicids2017_prepared/, writes cicids2017_clients_20/
   ```

   `data_prep/split_summary.json` is the summary of the partition used in the paper;
   compare it with the file your run writes to check that the partitions are identical.

3. **Poison Client 1** (20% of its non-target flows, trigger +6 on standardized
   features 0â2, label changed to the target class 11; the clean data are kept as
   `train_clean.pt`):

   ```bash
   python poison_backdoor.py             # modifies cicids2017_clients_20/client_001/
   ```

   `data_prep/poison_config.json` records the poisoning used in the paper.

4. **Create the triggered test set** used to measure the attack success rate:

   ```bash
   python make_triggered_test.py cicids2017_clients_20/global_test.pt \
                                 cicids2017_clients_20/global_test_triggered.pt
   ```

5. **Arrange the files** in the layout the experiments expect:

   ```
   data/
     raw/client_000/train.pt âŠ raw/client_019/train.pt
     raw/client_001/train_clean.pt
     glob/global_val.pt
     glob/global_test.pt
     glob/global_test_triggered.pt
   ```

   ```bash
   mkdir -p ../data/raw ../data/glob
   for d in cicids2017_clients_20/client_*; do mkdir -p ../data/raw/$(basename $d); cp $d/train*.pt ../data/raw/$(basename $d)/; done
   cp cicids2017_clients_20/global_*.pt ../data/glob/
   ```

   Alternatively, set the environment variable `FZTT_DATA` to a folder with this layout.

The experiment scripts standardize every feature with the mean and standard deviation
of the clients' training flows.

### Edge-IIoTset (second dataset)

Download `ML-EdgeIIoT-dataset.csv` from Kaggle
(<https://www.kaggle.com/datasets/mohamedamineferrag/edgeiiotset-cyber-security-dataset-of-iot-iiot>,
folder "Selected dataset for ML and DL"), then:

```bash
cd edge && mkdir -p work
python prep_edge.py /path/to/ML-EdgeIIoT-dataset.csv work/edge.npz
```

This removes the identifier and payload columns, replaces text fields by structural
features, encodes absent fields consistently, removes duplicates, splits 70/15/15
(stratified), standardizes, and partitions the data among 20 clients (Dirichlet
Î± = 0.3, seed 42). A summary, including class counts and a single-feature leakage
check, is written to `work/edge.json`.

## 2. Reproducing the experiments

All runs use 20 rounds, an MLP 78-128-16 (CICIDS2017) or 57-128-15 (Edge-IIoTset),
Adam with learning rate 10â»Â³, and 3 local epochs; the attack starts in round 5 unless
stated otherwise. Results are appended to CSV files in `results/`. A run takes about
3â6 minutes on CICIDS2017 and less than one minute on Edge-IIoTset (one CPU core).

| Paper | Command(s) |
|---|---|
| Table 3, Figures 1â2 (main comparison) | `python fztt_v2.py --grid main --seeds 42 43 44 45 46`<br>`python fztt_v2.py --grid clean --seeds 42 43 44 45 46` |
| Table 3, text: Comb removed | `python fztt_v2.py --grid nocomb --seeds 42 43 44` |
| Table 4 (detection) | from the `main` runs |
| Table 5, Figure 3 (number of attackers) | `python fztt_v2.py --grid sweep --seeds 42 43 44` |
| Table 6 (attacks during calibration) | `python fztt_real.py --exp A --seed S --idx 0 1 3 4 6 7 9 10 12 13 15 16`<br>`python fztt_real.py --exp AR --seed S --idx 0 1 2 3 4 5` (S = 42, 43, 44) |
| Table 7 (persistent trust) | `python fztt_real.py --exp B --seed S --idx 0 1 2 3 5 6 7 8 10 11 12 13 15 16 17 18`<br>`python fztt_real.py --exp BR --seed S --idx 0 1 2 3` (S = 42, 43, 44) |
| Figure 4 | `python fztt_real.py --exp TR --seed 42 --idx 0 1 2` plus the `AR`/`BR` runs with seed 42 |
| Section 4.8 (single deviation) | `python fztt_v2.py --grid deviation --seeds 42` |
| Figure 5, Table A4 (gradual attacker) | `python fztt_v2.py --grid adaptive2 --seeds 42` |
| Table 8, Table A3 (label skew, deeper model, per class) | `python fztt_gen.py --seed S --idx 0 1 2 3 4 5 6 7 8 12 13 14`<br>`python fztt_gen.py --seed S --idx 9 10 11 15` (S = 42, 43, 44) |
| Table 9 (FLTrust, FoolsGold) | `python fztt_r2.py --grid baselines --seeds 42 43 44` |
| Table 10 (scaling factor Î³) | `python fztt_r2.py --grid gamma --seeds 42 43 44` |
| Table 11 (trigger variants) | `python fztt_r2.py --grid trigger --seeds 42 43 44`<br>`python fztt_r2.py --grid triggerclean --seeds 42 43 44 --idx 2 3` |
| Table 12 (threshold Ï_q) | `python fztt_r2.py --grid tauq --seeds 42` |
| Section 4.13 (history window, traffic change) | `python fztt_v2.py --grid window --seeds 42 43 44` |
| Table 13 (trust parameters) | `python fztt_r2.py --grid trust --seeds 42 43` |
| Table 14 (larger federations), Section 4.13 (server time) | `python fztt_r2.py --grid scale --seeds 42 43 44` |
| Tables A6âA7, Figure A1 (Edge-IIoTset) | in `edge/`: `python fztt_edge.py --grid main --seeds 42 43 44 45 46`<br>`python fztt_edge.py --grid clean --seeds 42 43 44 45 46`<br>`python fztt_edge.py --grid sweep --seeds 42 43 44`<br>`python fztt_edge.py --grid adaptive2 --seeds 42 --idx $(seq 0 47)` |

Each script also accepts `--idx` to run a subset of its configurations; the
configurations are defined in the function `grid()` (or the experiment lists) at the
end of each script.

## Rebuilding tables and figures without rerunning

```bash
python make_v2.py              # Tables 3-5, A2-A4 (results/figures_v2/v2_tables.json), Figures 1-3 and 5
python make_tables.py          # Tables 6-7
python make_fig.py             # Figure 4
python analyze.py && python make_gen_tables.py   # Table 8, Table A3
python analyze_r2.py           # Tables 9-14 and server time (results/r2_tables.json)
python edge/make_edge_fig.py results/edge_main.csv fig_edge_trajectories.png   # Figure A1
```

## Methods and variants in the code

| Name in the code | Method |
|---|---|
| `fedavg` | FedAvg, no defense |
| `median` | coordinate-wise median |
| `krum` (with `krum_f`) | Multi-Krum with parameter f (`-1` = the true number of attackers) |
| `normfilter` | the FZTT norm test (Ï_q = 3) without any trust state |
| `fltrust`, `foolsgold` | FLTrust (100-sample root set from the validation partition) and FoolsGold |
| `fztt` (in `fztt_v2.py`, `fztt_gen.py`, `fztt_r2.py`), `fztt_rev` (in `fztt_real.py`) | **FZTT** as described in the paper |
| `fztt` with `eta=0.1`, `hist=unflagged` (in `fztt_real.py`) | ablation: fast trust recovery, history updated with every unflagged norm, no calibration check |
| `fztt` with `hist=accepted`, `eta=0.1` | ablation: fast trust recovery |
| `fztt_peer` | ablation: calibration check added to the first ablation |

The baseline cap (c = 2) is implemented in `fztt_v2.py` (and therefore in `edge/`);
`fztt_real.py`, `fztt_gen.py` and `fztt_r2.py` implement FZTT without it. The cap only
affects clients whose accepted norms grow slowly without ever being flagged, which does
not occur in those experiments; `python fztt_v2.py --grid capcheck --seeds 42 43 44`
confirms that runs with and without the cap give identical results.

Default FZTT parameters: history window W = 4, Ï_q = 3, Ï = 0.4, Î· = 0.02, Ï_T = 0.5,
calibration rounds 1â4 with Ï_p = 3, baseline cap c = 2, Îµ = 10â»Â¹Â².

## Quick test without the data

```bash
python fztt_exp.py --exp all --synthetic --seeds 42
```

## Citation

If you use this code, please cite the paper (reference to be added on publication).
