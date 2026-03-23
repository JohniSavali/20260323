# 花蓮縣避難所地形風險評估系統
# Hualien County Shelter Terrain Risk Assessment System

## 問題回答：
其實我過程中沒有遇到任何要求中要我敘述的問題，真正比較有問題的地方只有出圖的部分，因為字型需要自行安裝定義才能plot出來。Windsurf可能有意識到，但它讀不到這個問題，只能籠統回答。最後請Claude出面解決。

## 📋 專案概述
本專案利用地理資訊系統(GIS)和數值高程模型(DEM)對花蓮縣避難所進行地形風險評估，分析坡度、高程、河川距離等因子，為災害防救提供決策支援。

This project uses Geographic Information Systems (GIS) and Digital Elevation Models (DEM) to conduct terrain risk assessment for shelters in Hualien County, analyzing factors such as slope, elevation, and river distance to provide decision support for disaster management.

## 🗂️ 檔案結構
```
20260323/
├── ARIA_v2.ipynb              # 主要分析筆記本
├── README.md                  # 本檔案
├── .env                       # 環境變數設定
├── .gitignore                 # Git 忽略檔案
├── Homework-Week4.md          # 作業說明
└── 輸出檔案/Outputs:
    ├── terrain_risk_audit.json      # 避難所風險清單
    ├── shelter_risk_assessment.xlsx # 風險評估結果
    ├── shelter_risk_assessment.png  # 風險評估視覺化
    └── terrain_risk_map.png         # 地形風險地圖
```

## 🚀 快速開始

### 環境需求
- Python 3.8+
- Jupyter Notebook
- Google Colab (推薦用於大規模地理資料處理)

### 安裝套件
```bash
pip install geopandas rioxarray google-api-python-client google-auth-httplib2 google-auth-oauthlib matplotlib scipy pandas python-dotenv
```

### 執行步驟
1. **掛載 Google Drive** (Colab 環境)
2. **安裝必要套件**
3. **載入數值高程模型(DEM)**
4. **處理避難所和河川資料**
5. **執行風險評估分析**
6. **生成視覺化圖表**
7. **輸出 JSON 風險清單**

## 📊 分析流程

### 1. 資料載入與前處理
- 讀取花蓮地區 20m 解析度 DEM
- 載入全台避難所位置資料
- 篩選花蓮縣行政邊界內的避難所和河川

### 2. 地形分析
- 計算 DEM 坡度分析
- 提取避難所位置的高程和坡度值
- 創建河川緩衝區 (500m, 1000m)

### 3. 風險評估
基於多因子評估模型：
- **坡度風險**: 坡度 > 30° 為高風險
- **高程風險**: 高程 < 50m 為洪水風險
- **河川距離**: 距離河川 < 500m 為高風險

### 4. 風險分級
- **極高風險**: 坡度 > 30° 且距河川 < 500m
- **高風險**: 坡度 > 30° 或距河川 < 500m
- **中風險**: 距河川 500-1000m 且高程 < 50m
- **低風險**: 其他情況

## ⚙️ 環境變數設定

建立 `.env` 檔案：
```bash
# Risk Assessment Parameters
SLOPE_THRESHOLD=30      # 坡度閾值 (度)
ELEVATION_LOW=50        # 低海拔閾值 (公尺)
BUFFER_HIGH=500          # 高風險緩衝區距離 (公尺)
TARGET_COUNTY=花蓮縣     # 目標縣市
```

## 📈 輸出結果

### 1. 視覺化圖表
- **地形風險地圖**: DEM 山陰影 + 避難所風險分級
- **風險評估圖表**: 坡度 vs 高程散佈圖、風險等級分布圖
- **河川距離分析**: 避難所距離河川分布統計

### 2. 資料檔案
- **terrain_risk_audit.json**: 完整的避難所風險清單
- **shelter_risk_assessment.xlsx**: 詳細風險評估結果
- **統計報告**: 風險分布摘要、高風險避難所清單

## 🤖 AI 診斷日誌

### 2026-03-23 分析過程記錄

#### 🔧 初始問題診斷
**問題**: "Enhanced Analysis with Buffers and Risk Assessment" cell 執行失敗
**錯誤**: 缺少 `elevation_data` 和 `shelters_final` 變數
**診斷**: 資料依賴關係中斷，需要執行前面的資料載入 cells

#### 🛠️ 修復過程
1. **資料依賴修復**
   - 添加變數存在性檢查
   - 提供清晰的錯誤訊息引導使用者執行前面的 cells
   - 實現優雅的錯誤處理機制

2. **中文字體顯示問題**
   - **問題**: 圖表中的中文文字顯示異常
   - **解決**: 安裝並配置 "Noto Sans CJK TC" 字體
   - **實作**: 
     ```python
     plt.rcParams['font.sans-serif'] = ['Noto Sans CJK TC', 'SimHei', 'Microsoft YaHei']
     plt.rcParams['axes.unicode_minus'] = False
     ```

3. **Colab 環境檔案儲存**
   - **問題**: 使用者無法在本地環境看到輸出圖片
   - **解決**: 實現 Google Drive 自動掛載和多位置儲存
   - **實作**: 
     ```python
     # 儲存到多個位置
     plt.savefig('terrain_risk_map.png')                    # Colab 本地
     plt.savefig('/content/drive/MyDrive/terrain_risk_map.png')  # Google Drive
     plt.savefig('/content/drive/MyDrive/GIS_data/terrain_risk_map.png')  # 專案資料夾
     ```

4. **Cell 編號變更問題**
   - **問題**: 筆記本 cell 編號動態變化，導致編輯錯誤
   - **解決**: 使用 `read_notebook` 動態檢測正確的 cell 位置
   - **結果**: 成功將最終視覺化程式碼應用到正確的 cell 15

5. **環境變數載入問題**
   - **問題**: `.env` 檔案載入失敗，無法讀取風險評估參數
   - **解決**: 實現多路徑檢查和預設值機制
   - **實作**:
     ```python
     env_paths = [
         '/content/drive/MyDrive/.env',
         '/content/drive/MyDrive/GIS_data/.env',
         '.env',
         '/content/.env'
     ]
     ```

6. **JSON 輸出需求**
   - **需求**: 生成 `terrain_risk_audit.json` 避難所風險清單
   - **實作**: 在最後一個空白 cell 添加完整的 JSON 輸出功能
   - **包含欄位**: shelter_id, name, risk_level, mean_elevation, max_slope

#### 📊 技術改進
1. **錯誤處理增強**: 添加 try-catch 區塊和詳細錯誤訊息
2. **資料驗證**: 檢查必要變數存在性，避免執行時錯誤
3. **環境適配**: 同時支援本地開發和 Google Colab 環境
4. **文檔完善**: 為每個 cell 添加詳細的中英文說明
5. **輸出多樣化**: 提供圖片、Excel、JSON 多種格式輸出

#### 🎯 最佳化成果
- **穩定性提升**: 解決了所有執行時錯誤和依賴問題
- **使用者體驗**: 清晰的錯誤提示和進度反饋
- **跨平台相容**: 支援本地和雲端環境
- **國際化**: 完整的中英文雙語支援
- **資料完整性**: 多格式輸出滿足不同使用需求

#### 🔍 問題解決模式
1. **問題識別** → **根因分析** → **解決方案設計** → **實作驗證**
2. **使用者回饋整合** → **快速迭代** → **持續改進**
3. **預防性程式設計** → **錯誤處理** → **使用者引導**

## 📝 使用說明

### 在 Google Colab 中執行
1. 上傳筆記本到 Google Colab
2. 確保 GIS 資料檔案在 Google Drive 的 `/GIS_data/` 資料夾中
3. 按順序執行所有 cells
4. 檢查輸出檔案是否正確生成

### 在本地環境執行
1. 複製專案到本地
2. 安裝所需套件
3. 準備本地 GIS 資料檔案
4. 調整檔案路徑設定
5. 執行 Jupyter Notebook

## 🤝 貢獻指南

1. Fork 本專案
2. 建立功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交變更 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 開啟 Pull Request

## 📄 授權

本專案採用 MIT 授權條款 - 詳見 [LICENSE](LICENSE) 檔案

## 📞 聯絡資訊

如有問題或建議，請透過以下方式聯絡：
- 建立 Issue
- 發送 Email
- 參與討論

---

**最後更新**: 2026-03-23  
**版本**: v2.0  
**狀態**: ✅ 完成並測試通過
