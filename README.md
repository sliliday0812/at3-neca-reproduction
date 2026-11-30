# AT4 NeCA：雙視角冠脈重建簡化復現與形變敏感性分析

彭楚天（D26092110395）。本倉庫為課程 AT4 期末整合報告的完整程式與實驗紀錄，在既有 AT3 單例復現與形變對照的基礎上，將可執行源碼、觀測與評分資料、多種子／預算實驗結果及 Agent 來源整理流程直接展開，透過根目錄 `run.py` 統一調度執行。

- **公開倉庫**：[sliliday0812/at3-neca-reproduction](https://github.com/sliliday0812/at3-neca-reproduction)（已於 2026-11-18 設為 Public）
- **完整論文**：[paper.pdf](paper.pdf)（9 頁，涵蓋摘要、文獻綜述、方法、實驗、討論與 10+1 篇參考文獻）

## 快速驗證（CPU 環境）

使用 Python 3.10 及以上版本即可在 CPU 上完成上游碼校驗、獨立三維評分、圖表重生成與 Agent 軌跡重放（Agent 模組僅依賴 Python 標準庫）：

```bash
python -m pip install -r requirements.txt
python run.py verify
python run.py evaluate --output results/current/cpu-evaluation.json
python run.py plot
python run.py analyze-at4
python run.py agent-validate
python run.py agent-replay
python run.py agent-selfcheck
```

若需獨立復算歷史形變對照（C0、C1、C2同理）：

```bash
python run.py evaluate --run results/historical/C0 --reference results/historical/C0/reference_A.npy --observations results/historical/C0/projections.npy --output results/historical/C0/cpu-evaluation.json
```

各子命令說明：
- `verify`：校驗 `vendor/NeCA/` 下 23 個原作者檔案的 SHA256 完整性。
- `evaluate`：讀取鎖定輸出與離線參考體，以嚴格 `>0.5` 閾值計算三維 Dice、IoU 與投影 MSE。
- `plot`：從保存的 `.npy` 陣列重新繪製基礎與形變結果圖（`figures/01–05`）。
- `analyze-at4`：彙總五個條件的評分並更新 `results/at4/summary.json`、`comparison.csv` 與圖 6（`figures/06_seed_budget.png/.pdf`）。

## 實驗結果總覽

### 1. 基線與 AT4 種子／更新預算對照

實驗基於一個由公開處理 CCTA 陣列經 2×2×2 max-pooling 降採樣而成的 64³ 數位血管體積與兩張 128² 模擬投影（單 bin ODL 夾角約 19.865°）。完整保留 NeCA 原核心網路、投影器與損失函數，作者訓練迴圈包含索引 0，故 `epochs=5000` 實際執行 5001 次更新。三維參考體僅用於離線生成觀測與訓練後評分，不參與訓練。

| 條件 | 前景體素 | Dice | IoU | 投影 MSE |
|---|---:|---:|---:|---:|
| seed 0 / 5001 | 510 | 0.726358 | 0.570300 | 1.191e-04 |
| seed 1 / 5001 | 464 | 0.778481 | 0.637306 | 7.413e-05 |
| seed 42 / 1001 | 0 | 0.000000 | 0.000000 | 1.443e+00 |
| seed 42 / 3001 | 487 | 0.667353 | 0.500773 | 3.139e-04 |
| seed 42 / 5001 | 484 | 0.772727 | 0.629630 | 6.261e-05 |

- **種子穩定性（5001 更新，n=3）**：Dice 均值 0.759189、樣本標準差 0.028577；IoU 均值 0.612412、樣本標準差 0.036671。`seed 42 / 5001` 沿用 2026-10-28 基線，其餘四組條件於 2026-11-18 在同機 NVIDIA A30 實測完成；三個 `seed 42` 條件共享一致的初始網路參數雜湊。
- **短預算負結果（1001 更新）**：已完成全部 1001 次優化與保存（checkpoint 重載最大差為 0），但因固定 0.5 閾值下尚無前景體素，未通過非空品質檢查（訓練封裝返回退出碼 1），作為早停收斂不足的負結果完整保留。

### 2. 歷史跨視角形變敏感性（2026-10-08）

`results/historical/` 保存同一數位案例的三組受控對照（固定 A 視角）：C0 同步參考的對 A Dice 為 0.7727；B 視角整體平移名義 2 mm 的 C1 降至 0.3399；B 視角施加局部高斯形變（峰值約 1.997 mm）的 C2 降至 0.4421。

### 3. Agent 來源整理對照（AT3 延伸）

`agent/` 基於學生依 NeCA、3DGR-CAR 與 DeepCA 原文自建的來源摘編（`S1–S3`）與 13 項本地終態檢查器執行對照。完成搜索、讀取三個來源、寫入簡報與驗證最少需 6 步呼叫：
- `max_steps=3`：讀取兩個來源後耗盡預算，通過 6/13 項檢查。
- `max_steps=6`：完成 3 來源讀取並生成 6 處引用，通過 13/13 項本地檢查（`agent-replay` 與 `agent-selfcheck` 均通過）。

## 目錄結構與依賴分離

| 路徑 | 用途 |
|---|---|
| `src/` | 訓練封裝、獨立 CPU 評分、繪圖、資料準備與上游雜湊校驗 |
| `vendor/NeCA/` | 鎖定 commit `77246df` 的 NeCA 原碼與 MIT LICENSE |
| `data/observed/` | 訓練用模擬投影與相機幾何設定 |
| `data/evaluation_only/` | 僅供離線準備與訓練後評分使用的三維參考體 |
| `results/current/` | 2026-10-28 `seed 42 / 5001` 基線輸出 |
| `results/at4/` | 2026-11-18 種子與預算實驗輸出、彙總與訓練日誌 |
| `results/historical/` | 2026-10-08 C0/C1/C2 歷史形變對照 |
| `figures/` | 結果圖表（`01–06`）與來源紀錄 |
| `agent/` | 來源包、軌跡日誌、驗證器與重放腳本 |
| `docs/` | 環境紀錄、資料來源說明、恢復清單與雜湊檔 |

`requirements.txt` 僅包含 CPU 分析與繪圖依賴（NumPy、Matplotlib、PyYAML、scikit-image）；大型 checkpoint 未隨庫上傳（`run.json` 保留其雜湊與重載差紀錄）。

## CUDA 訓練復現（Linux + NVIDIA GPU）

原始訓練環境為 Linux、NVIDIA A30、Python 3.10.16、PyTorch 2.5.1+CUDA 11.8、ODL 0.8.3 與 ASTRA 2.2.0。安裝對應版本的 PyTorch 後可執行：

```bash
python -m pip install -r requirements-training.txt
export CUDA_HOME=/usr/local/cuda-11.8
export MAX_JOBS=2
export TORCH_CUDA_ARCH_LIST=8.0
python run.py train --epochs 5000 --seed 42 --output results/rerun
python run.py evaluate --run results/rerun --output results/rerun/evaluation.json
```

## AT3 歷史入口與資料聲明

倉庫根目錄同時保留原始 AT3 提交壓縮包與 [SUBMISSION_CHECKLIST.md](SUBMISSION_CHECKLIST.md) 以供追溯。實驗血管案例衍生自 [DeepCA](https://github.com/WangStephen/DeepCA) 公開的 `CCTA_GT/1.npy`（處理細節見 `data/PROVENANCE.json` 與 `docs/data-preparation.md`），NeCA 程式碼採用 MIT 授權，上游資料之再分發權利仍依原作者規定為準。報告文字、程式封裝與圖表整理過程中曾使用 AI 工具輔助，所有數值與文獻內容均依原始輸出與原論文核對確認。
