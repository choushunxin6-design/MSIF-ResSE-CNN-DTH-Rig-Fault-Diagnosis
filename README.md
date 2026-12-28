# MSIF-ResSE-CNN 论文复现材料

论文《Transfer fault diagnosis for down-the-hole drilling rigs based on MSIF-ResSE-CNN》复现包：代码、数据集与 AMESim 仿真模型。

## 仓库内容

| 文件 | 说明 | 大小 |
| --- | --- | --- |
| `xunengqi.ame` | AMESim 蓄能器故障仿真模型 | 8,876,032 字节 |
| `bengxielou.ame` | AMESim 泵内部泄漏故障仿真模型 | 9,075,712 字节 |

## 论文复现上传包（Release v1.0）

原文件 `MSIF_论文复现_E盘上传包.zip`（261,645,123 字节，SHA-256 `4334B7FE255DF1F5F934FD6832033A1807C1803B426B77B47C57921FA3EA2B46`）因体积超过 GitHub 单文件限制，已按 60 MiB 切分为 5 个分卷放在 Release 附件中：

- `MSIF_reproduction_package.zip.part1` ~ `part5`

合并还原：

**Windows PowerShell**
```powershell
$out = [IO.File]::Create("$PWD\MSIF_论文复现_E盘上传包.zip")
1..5 | ForEach-Object { $in = [IO.File]::OpenRead("$PWD\MSIF_reproduction_package.zip.part$_"); $in.CopyTo($out); $in.Close() }
$out.Close()
```

**Linux / macOS**
```bash
cat MSIF_reproduction_package.zip.part{1..5} > MSIF_论文复现_E盘上传包.zip
```

合并后 SHA-256 应与上面一致，解压后包含：复现代码（`run_experiments.py`、`src/` 等）、`README_从这里开始.md`、`dataset.zip`（源域数据集，约 49.85 MB）、`60s数据集.zip`（目标域 60 s 数据集，约 199.53 MB）。