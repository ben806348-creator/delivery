# HW3｜LaDe 末端物流配送分析

物聯網與大數據策略課程作業 3。使用菜鳥網絡公開的 LaDe 末端物流資料集，做探索性分析、到達時間（ETA）預測，以及取件/派件路線預測（Graph2Route、CPRoute、STG 等模型）。

**網頁報告**：https://ben806348-creator.github.io/delivery/

## 檔案

| 檔案 | 說明 |
|---|---|
| `index.html` | 網頁報告 |
| `hw3_delivery.ipynb` | 主程式 |
| `eda.ipynb` | 探索性資料分析 |
| `eta.ipynb` | 到達時間預測 |
| `route.ipynb`、`route_all.ipynb` | 路線預測（單一城市／五個城市） |
| `stg.ipynb` | STG 時空圖模型 |
| `test.ipynb` | 測試用筆記本 |
| `*.pt` | 訓練好的模型權重（Graph2Route、CPRoute，各城市） |
| `graph2/` | Graph2Route 模型程式（`Graph2Route.py`、`gcn.py`、`decoder.py`、`train.py`） |
| `delivery.md` | 報告原稿 |
| `image-*.png` | 報告圖表 |

## 資料集與參考文獻

- 資料集（Hugging Face）：Cainiao-AI/LaDe — https://huggingface.co/datasets/Cainiao-AI/LaDe
  - LaDe-D（派件）與 LaDe-P（取件），涵蓋上海、杭州、重慶、吉林、煙台五個城市
- 論文：Wu, L., Wen, H., et al. *LaDe: The First Comprehensive Last-mile Delivery Dataset from Industry.* KDD 2024. — https://arxiv.org/abs/2306.10675 （Hugging Face 論文頁：https://huggingface.co/papers/2306.10675）
- 官方程式碼：https://github.com/wenhaomin/LaDe

原始資料 `data/`（約 1.6GB）壓縮後放在 Releases：https://github.com/ben806348-creator/delivery/releases/tag/data-v1 （`lade_delivery_data.zip`、`lade_pickup_data.zip`，解壓到 repo 根目錄），也可以直接從 Hugging Face 下載。

本機另有 LaDe 論文 PDF 與第 5 週課程講義，屬於他人著作，沒有上傳，論文請見上方 arXiv 連結。
