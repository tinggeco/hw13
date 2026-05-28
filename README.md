# Week 14 Homework - ARIA v9.5 Resilience Monitor

本資料夾為「遙測與空間資訊之分析與應用」Week 14 作業成果，主題為 **ARIA v9.5 - The Resilience Monitor**。本作業使用 Google Earth Engine 分析 Landsat 5/7/8/9 於 2000-2026 年的長期時序資料，並完成太魯閣 / 秀林植被趨勢、桃園埤塘消失、震後植被韌性與加分分析。

## 主要檔案

| 檔案 | 說明 |
|---|---|
| `Homework-Week14-Resilience-Monitor-executed.ipynb` | 已完整執行並保留輸出的作業 Notebook，建議繳交此檔。 |
| `taoyuan_ponds_223.geojson` | 桃園 223 口已知埤塘中心點驗證資料。 |
| `outputs/` | Notebook 執行後產生的圖表、CSV 統計與 GIF。 |
| `outputs/google_drive.png` | GEE 匯出 GeoTIFF 至 Google Drive 的截圖證明。 |


## 核心分析結果

### Task 1: 26 年 NDVI 長期趨勢

太魯閣 / 秀林研究區 2000-2026 年 Landsat NDVI 呈現明確長期綠化趨勢，趨勢線斜率為 **+0.00279 NDVI/year**。最低 NDVI 出現在 **2005 年**與 **2007 年**，2024 花蓮地震當年並未形成 26 年最低值，但 **2025 年 NDVI 下降**，顯示震後影響在隔年較明顯；2026 年則已有回升跡象。

### Task 2: Pixel-Level Linear Trend

逐像素趨勢統計顯示：

| 類別 | 面積比例 |
|---|---:|
| Greening | 82.63% |
| Browning | 4.72% |
| Stable | 12.65% |

結果表示太魯閣大部分區域在 26 年尺度下屬於長期綠化，少數 browning 熱區才是後續監測與災害管理的重點。

### Task 3: 桃園埤塘消失分析

以桃園都市化廊帶為統計範圍，MNDWI 水體變化結果如下：

| 指標 | 面積 |
|---|---:|
| 早期水體面積 | 4386.97 ha |
| 近期水體面積 | 4089.63 ha |
| 消失水體 / 埤塘 | 348.05 ha |
| 新增水體 | 50.71 ha |
| 淨變化 | -297.34 ha |

223 口已知埤塘驗證中，MNDWI 偵測到 **199 口**，偵測率為 **89.2%**。

### Task 4: 植被韌性指標

震後受損像素的 recovery ratio 分類結果：

| 類別 | 比例 |
|---|---:|
| Degrading | 20.07% |
| Slow recovery | 37.34% |
| Recovering | 23.69% |
| Exceeded baseline | 18.63% |

結果顯示太魯閣震後並非全面恢復，也不是全面退化，而是呈現明顯空間差異。約四成以上受損像素已有明顯恢復或超過災前基準，但仍有約五分之一持續退化。

## 加分成果

### Bonus 1: Multi-Index Dashboard

已產出 NDVI、MNDWI、NBR 三指標 2000-2026 年時序儀表板：

- `outputs/bonus1_multi_index_dashboard.png`
- `outputs/bonus1_taroko_multi_index_timeseries.csv`

NDVI 支持長期綠化結論；NBR 對近年崩塌、裸露地或地震擾動更敏感。

### Bonus 2: NDVI 26 年動畫

已產出太魯閣 2000-2026 年 NDVI 年度動畫：

- `outputs/bonus2_taroko_ndvi_26yr_timelapse.gif`

動畫顯示 2005-2007 年 NDVI 較低，2013 年後整體綠度提高，2024-2025 年震後局部下降，2026 年已有回升。

### Bonus 3: Landsat x Sentinel-2 Cross-Sensor Analysis

已產出跨感測器 NDVI 比較與多解析度災損面積統計：

- `outputs/bonus3_landsat_s2_ndvi_scatter.png`
- `outputs/bonus3_multires_damage_area.csv`

地震損害面積估算：

| 感測器 | 解析度 | 估計受損面積 |
|---|---:|---:|
| Landsat | 30 m | 7006.76 ha |
| Sentinel-2 | 10 m | 7947.30 ha |

Sentinel-2 偵測到較大的受損面積，顯示 10 m 解析度能捕捉更多細碎崩塌與局部裸露地。

## 輸出檔案清單

| 檔案 | 說明 |
|---|---|
| `outputs/taroko_annual_ndvi_2000_2026.csv` | 太魯閣年度 NDVI 與影像數。 |
| `outputs/task1_taroko_26yr_ndvi_trend.png` | Task 1 NDVI 長期趨勢圖。 |
| `outputs/task2_taroko_trend_class_stats.csv` | Task 2 greening / browning / stable 統計。 |
| `outputs/task3_taoyuan_pond_change_area.csv` | Task 3 桃園水體變化面積統計。 |
| `outputs/task4_taroko_recovery_ratio_stats.csv` | Task 4 recovery ratio 分類統計。 |
| `outputs/bonus1_multi_index_dashboard.png` | Bonus 1 多指標趨勢圖。 |
| `outputs/bonus1_taroko_multi_index_timeseries.csv` | Bonus 1 多指標年度數值。 |
| `outputs/bonus2_taroko_ndvi_26yr_timelapse.gif` | Bonus 2 NDVI 年度動畫。 |
| `outputs/bonus3_landsat_s2_ndvi_scatter.png` | Bonus 3 Landsat 與 Sentinel-2 NDVI 散佈圖。 |
| `outputs/bonus3_multires_damage_area.csv` | Bonus 3 多解析度受損面積比較。 |
| `outputs/google_drive.png` | GEE GeoTIFF 匯出截圖。 |

## GEE 匯出

Notebook 已啟動並完成以下 GEE GeoTIFF 匯出任務：

- Description: `taroko_ndvi_trend_26yr`
- Output folder: `GEE_Exports`
- CRS: `EPSG:32651`
- Scale: 30 m

## 備註

2026 年資料為作業執行當時的部分年度資料，因此 2026 年的 NDVI、NBR 與恢復狀態應保守解讀。Landsat 7 在 2003 年後有 SLC-off 條帶問題，但本作業使用年度 median composite 降低條帶對長期趨勢的影響。
