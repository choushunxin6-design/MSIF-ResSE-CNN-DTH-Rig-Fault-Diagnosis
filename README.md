# MSIF-ResSE-CNN Paper Reproduction Package

Reproduction package for the paper **"Transfer fault diagnosis for down-the-hole drilling rigs based on MSIF-ResSE-CNN"**: code, datasets, and AMESim simulation models.

All files in this repository and in the release package are in English (file names, folder names, documentation, comments, log and table text).

## Repository contents

| File | Description | Size |
| --- | --- | --- |
| `accumulator_fault.ame` | AMESim accumulator fault simulation model (classes 3–4: accumulator precharge 10 bar / 2 bar) | 8,876,032 bytes |
| `pump_internal_leakage.ame` | AMESim pump internal leakage fault simulation model (classes 0–2: pump orifice 0 / 1 / 2 mm) | 9,075,712 bytes |
| `README.md` | This file | – |

## Reproduction upload package (Release v1.0)

The complete upload package `MSIF_reproduction_package.zip` (260,742,158 bytes, SHA-256 `94a361a78cb01a3853f4929056890db110b109e383187b275ef54c13e90bdf5f`) exceeds the GitHub single-file size limit, so it is split at 60 MiB into 5 volume parts attached to Release `v1.0`:

- `MSIF_reproduction_package.zip.part1` (62,914,560 bytes)
- `MSIF_reproduction_package.zip.part2` (62,914,560 bytes)
- `MSIF_reproduction_package.zip.part3` (62,914,560 bytes)
- `MSIF_reproduction_package.zip.part4` (62,914,560 bytes)
- `MSIF_reproduction_package.zip.part5` (9,083,918 bytes)

### Merging the parts

**Windows PowerShell**

```powershell
$out = [IO.File]::Create("$PWD\MSIF_reproduction_package.zip")
1..5 | ForEach-Object {
    $in = [IO.File]::OpenRead("$PWD\MSIF_reproduction_package.zip.part$_")
    $in.CopyTo($out)
    $in.Close()
}
$out.Close()
```

**Linux / macOS**

```bash
cat MSIF_reproduction_package.zip.part{1..5} > MSIF_reproduction_package.zip
```

After merging, the SHA-256 of the archive must equal `94a361a78cb01a3853f4929056890db110b109e383187b275ef54c13e90bdf5f`.

### Archive structure

After extraction, the archive contains the folder `MSIF_reproduction_package/`:

- `README_START_HERE.md` – running instructions and mapping between code and manuscript sections
- `run_experiments.py`, `prepare_data.py`, `export_paper.py`, `sensor_importance.py`, `describe_datasets.py`, `robustness_eval.py`, `verify_data.py`, `self_test.py`, `summarize_results.py`, `verified_results.py`, `paths.py`, `src/` – reproduction code for the MSIF-ResSE-CNN main model and its ablation variants only (the WT-SVM, CNN and SENet-CNN baseline models have been removed)
- `run_windows.cmd`, `requirements.txt` – Windows launcher and dependencies
- `dataset.zip` – source-domain dataset (CSV files under `dataset/{FS1,FS2,PS1,PS2,PS3}/{Normal,Minor_Leakage,Severe_Leakage}/`, 11,025 files, 5 channels)
- `dataset_60s.zip` – target-domain 60 s simulation dataset (`X.npy`, `y.npy`, `meta.csv`, `class_map.json`, `samples_stats.csv`, `summary_60s_dataset.xlsx`, `README.txt`, `run_log.txt`, and the 6:2:2 split arrays)

The running instructions state the required steps before training. Note that the upload package does not include model training or testing logs, result directories, or model weights; the only log file is the data-generation progress log `run_log.txt` inside `dataset_60s.zip`, kept as data provenance.