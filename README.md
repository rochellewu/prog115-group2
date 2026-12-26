# 期末專案｜第 2 組｜D：血糖變化有多快？

> 程式設計概論 115-1｜連續血糖監測（CGM）資料分析。本 README 為期末報告與 Demo 的入口。

## 要回答的問題

正常量測間隔為 15 分鐘時，相鄰且連續的兩筆血糖紀錄之間，血糖上升或下降最多是多少？平均每次絕對波動是多少（mg/dL）？

進一步以固定血糖門檻 70–180 mg/dL（含端點）及依跨日共同時間區間建立的個人歷史血糖基準進行雙軌式比較，辨識相對於個人歷史的偏離；此為研究分析，非臨床診斷。

## 組員與 GitHub 帳號

| 姓名 | GitHub 帳號 | 負責 | 代表性 commit |
|---|---|---|---|
| 吳瑢萱 | rochellewu | 提案書、PRD；依時刻建立血糖分級警戒之資料整理與計算基準；圖表、程式與簡報精進；講稿；Q&A | [e1dab5e](https://github.com/rochellewu/prog115-group2/commit/e1dab5e1625d613df4748bdd5f94fb49012a3bcf) |
| 許博甯 | p0n7n9 | 繪製全部圖表 | [86d5192](https://github.com/rochellewu/prog115-group2/commit/86d519269eedbff27fac34c889bdef1c74b65316) |
| 雷詠晴 | 1110-Emily | 資料前處理、資料變化量計算；Q&A | [6d8f1ef](https://github.com/rochellewu/prog115-group2/commit/6d8f1ef66d6a5822eeceac0c106ff2d51d2382be) |
| 林邑璇 | yvonne970612 | 簡報製作 | [aa4f3af](https://github.com/rochellewu/prog115-group2/commit/aa4f3afdf5d8f0b96a5148cc1be0435f1eb6508c) |
| 陳羽葳 | yuwei-527 | 依時刻建立血糖分級警戒之設定三級警戒 | [47afd02](https://github.com/rochellewu/prog115-group2/commit/47afd02be286b23fbcad4b737c4f7d53a7921ed8) |
| 呂芷儀 | luzhiyi7（貢獻者頁顯示 luzhiyi7-boop） | 口頭報告、上台簡報 | [138cce3](https://github.com/rochellewu/prog115-group2/commit/138cce361771c7235ffc8c219713e465bce8c94b) |
| 王心彤 | tk94sr2fmb-commits | 口頭報告、上台簡報 | [a80219e](https://github.com/rochellewu/prog115-group2/commit/a80219edd5afad396646514366f0c7d684902ff6) |

分工依本組里程碑二工作分配表整理，正式簽名分工表另附於報告。

## 檔案說明

| 檔案 | 做什麼 |
|---|---|
| [1224_吳瑢萱_最終版](./1224_吳瑢萱_最終版) | 本組最終版分析檔，12/25 確認完成，包含資料處理、統計、個人化警戒及視覺化成果。 |
| [1224_吳瑢萱_同病患不同資料集時間區建分析版.ipynb](./1224_吳瑢萱_同病患不同資料集時間區建分析版.ipynb) | 支援同病患不同資料集的時間區間分析版本。 |
| [處理函式.py](./處理函式.py) | 處理函式檔；目前 repo 內仍為舊版，須與本組最終方法同步後使用。 |
| [檢查.py](./檢查.py) | 自動化檢查檔；目前 repo 內仍為舊版，指定測資的新版驗證結果已另行完成，尚待同步。 |
| [AI錯誤紀錄.md](./AI錯誤紀錄.md) | 三項 AI 錯誤、發現方式、修正方法與相關驗證證據。 |
| [data/](./data/) | 資料檔與資料來源、授權說明。 |

## 主要分析結果

| 指標 | 結果 |
|---|---:|
| 原始血糖資料筆數 | 3,710 筆 |
| 有效血糖變化量 | 3,707 筆 |
| 最大單次上升幅度 | +48.60 mg/dL |
| 最大單次下降幅度 | −70.20 mg/dL |
| 平均每次絕對波動 | 8.11 mg/dL |
| 變化量樣本標準差 | 11.69 mg/dL |
| 上升／下降／持平 | 1,681／1,634／392 筆 |

## 怎麼執行（Colab）

1. 下載最終版分析檔（GitHub 綠色 Code 按鈕 → Download ZIP，或在檔案頁面下載），以 Google Colab 開啟 Notebook。若下載檔為 Notebook 格式但沒有副檔名，可在本機副本加上 .ipynb 後上傳 Colab。
2. 依程式內的資料載入指示，上傳單一 CSV 或同一病患多份 CSV 的 ZIP 檔案。
3. 依序執行所有儲存格：資料品質確認、變化量計算、時間區間分組、個人化基準與三級警戒、視覺化。
4. 確認分析結果：1,681 + 1,634 + 392 = 3,707，等於有效變化量筆數；非連續時間間隔不計算變化量。

指定測資 H1（邊界）、H2（缺值）、H3（空組）已另行完成驗證，結果記錄於期末報告相關附件。待新版處理函式與自動化檢查檔同步至 repo 後，可在 Colab 執行：

```python
!python 檢查.py
```

看到「全部檢查通過」才可視為該自動化檢查完成；目前不以舊版檢查.py 代表新版分析通過。

## 資料來源與授權

ShanghaiT1DM，CC BY 4.0。資料來源及授權說明見 [data/README.md](./data/README.md)。
