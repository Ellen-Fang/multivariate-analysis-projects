# Multivariate Analysis Projects

多變量統計分析課程學習成果整理。本專案包含四份完整的統計分析報告，涵蓋羅吉斯迴歸、K-means 集群分析、主成分分析與因素分析等核心方法。

## 📋 Projects Overview

### 01 PCA Analysis - 主成分分析

#### 品牌態度主成分分析
運用主成分分析將品牌認知、品牌印象、信任程度、使用經驗與未來購買意願等多個指標濃縮為單一品牌整體態度構面，協助理解不同產業中消費者對品牌的整體評價。

**使用方法** - Principal Component Analysis、Scree Plot、Component Matrix

---

#### 鄉野觀光動機之主成分分析與因素命名
以 390 筆樣本、24 個鄉野觀光動機變項進行主成分分析與因素命名。經題項修正後，最終保留 21 個變項，萃取出 6 個因素，累積解釋變異量為 63.809%。

**使用方法** - Principal Component Analysis、Factor Naming、KMO、Bartlett Test

---

### 02 Clustering Analysis - 集群分析

#### 年輕族群生活型態分群與汽車行銷策略分析
透過 K-means 集群分析探討年輕族群的生活型態差異，將年輕族群區分為五類：
- 穩健理財生活型
- 品牌物質導向型
- 網路依存低規劃型
- 親情安逸生活型
- 家庭規劃自主型

進一步提出汽車行銷策略建議。

**使用方法** - K-means Clustering、Market Segmentation、Profile Analysis

---

### 03 Logistic Regression - 羅吉斯迴歸

#### 信用違約戶之羅吉斯迴歸模型分析
以違約戶預測為目的，先將類別型變數轉換為 dummy variables，再以羅吉斯迴歸建立分類模型。模型在 modeling data 與 testing data 中分別達到 98.0% 與 97.8% 的整體正確率，但對違約戶辨識能力仍相對有限。

**使用方法** - Logistic Regression、Dummy Variables、Classification Accuracy

---

## 📁 Project Structure

```
multivariate-analysis-projects/
├── 01-pca-analysis/
│   ├── brand-attitude-pca/
│   │   └── 品牌態度主成分分析/
│   │       ├── 品牌態度主成分分析.docx
│   │       └── 品牌態度主成分分析.pdf
│   └── rural-tourism-motivation/
│       └── 鄉野觀光動機之主成分分析與因素命名/
│           ├── 鄉野觀光動機之主成分分析與因素命名.docx
│           └── 鄉野觀光動機之主成分分析與因素命名.pdf
├── 02-clustering-analysis/
│   └── lifestyle-clustering-auto-marketing/
│       └── 年輕族群生活型態分群與汽車行銷策略分析/
│           ├── 年輕族群生活型態分群與汽車行銷策略分析.docx
│           └── 年輕族群生活型態分群與汽車行銷策略分析.pdf
├── 03-logistic-regression/
│   └── credit-default-prediction/
│       └── 信用違約戶之羅吉斯迴歸模型分析/
│           ├── 信用違約戶之羅吉斯迴歸模型分析.docx
│           └── 信用違約戶之羅吉斯迴歸模型分析.pdf
├── README.md
└── .gitignore
```

---

## 🎯 Skills Demonstrated

- 多變量資料分析與解釋
- 羅吉斯迴歸模型建立與評估
- K-means 集群分析與市場區隔
- 主成分分析與因素提取
- SPSS 統計分析軟體應用
- 質性因素命名與解釋
- 市場區隔與行銷策略建議
- 報告撰寫與資料視覺化

---

## 🛠️ Tools Used

- **SPSS** - 主要統計分析工具
- **Microsoft Word** - 報告撰寫
- **PDF** - 文件輸出與展示

---

## 📚 Statistical Methods

| 方法 | 用途 | 應用案例 |
|------|------|--------|
| **Principal Component Analysis (PCA)** | 降維、因素提取 | 品牌態度、觀光動機 |
| **K-means Clustering** | 市場區隔、分群分析 | 年輕族群生活型態 |
| **Logistic Regression** | 二分類預測、變數篩選 | 信用違約預測 |
| **Factor Analysis** | 因素提取、構面命名 | 觀光動機因素命名 |

---

## 📝 Notes

- 本專案為課程學習成果整理
- 資料僅作為統計分析與方法展示用途
- 各報告已進行完整的數據分析與解釋
- 歡迎用於教學、參考或討論之用

---

## 📄 License

This project is provided for educational purposes. All course materials and analyses are for learning and reference only.

---

**Created:** May 2026  
**Author:** Ellen Fang  
**Course:** Multivariate Statistical Analysis
