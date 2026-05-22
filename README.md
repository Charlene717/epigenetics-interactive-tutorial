# Epigenetics Interactive Tutorial

**🌐 Live demo / 線上瀏覽**: <https://charlene717.github.io/epigenetics-interactive-tutorial/>


雙語（繁體中文／英文）表觀遺傳學互動式教學，涵蓋 DNA 甲基化、ChIP-seq / CUT&Tag、ATAC-seq、Hi-C、單細胞表觀基因組學與多體學整合。

## 目錄結構

```
epigenetics-interactive-tutorial-main/
├── index.html              # 教學首頁（hub）
├── introduction.html       # Unit 0: 表觀遺傳學概論
├── dna-methylation.html    # Unit 1: WGBS / RRBS
├── methylation-array.html  # Unit 2: 甲基化晶片 (450K/EPIC)
├── chipseq.html            # Unit 3: ChIP-seq
├── cutrun.html             # Unit 4: CUT&RUN / CUT&Tag
├── atacseq.html            # Unit 5: ATAC-seq
├── hic.html                # Unit 6: Hi-C / 3D 基因組
├── single-cell.html        # Unit 7: 單細胞表觀基因組學
├── integration.html        # Unit 8: 多體學整合
├── references.html         # 文獻與資料庫
├── styles.css              # 共用樣式
├── i18n.js                 # 雙語切換
└── README.md
```

## 使用方法

直接以瀏覽器打開 `index.html`，右上角按鈕可切換 中文 / English。每一單元頁面包含：

- 🎯 概念說明
- 📊 互動圖表 / 模擬器（Chart.js）
- 🌳 決策樹引導
- 📋 比較表格
- 💻 R / Python / Bash 程式碼分頁
- 📝 自我檢測題

## 學習順序建議

1. Unit 0 概論
2. Unit 1–2 DNA 甲基化
3. Unit 3–4 ChIP-seq / CUT&Tag
4. Unit 5 ATAC-seq
5. Unit 6 Hi-C
6. Unit 7 單細胞
7. Unit 8 整合
8. References 補充閱讀
