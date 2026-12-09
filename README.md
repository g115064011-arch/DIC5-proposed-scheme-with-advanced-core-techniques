# DIC5 — AI SOC Analyst Agent 2.0：進階核心技術研究提案

> **課程作業**：DIC5-proposed scheme with advanced core techniques（延續自 DIC4 第 16 組專題）  
> **研究題目**：*AI SOC Analyst Agent 2.0: Conformal Uncertainty-Driven Graph-Agentic RAG and Adaptive Test-Time Planning for Enterprise Alert Triage*  
> **繳交期限**：2026-12-12（比重 5%，不允許遲交）  

---

## 一、專案簡介與研究升級脈絡（DIC4 1.0 → DIC5 2.0）

本專案承接 **DIC4（AI SOC Analyst Agent）** 的八模組 RFC 2119 規格架構（在 Microsoft GUIDE 達到 `Macro-F1 = 0.895`、`TP FNR = 6.8%`、`HER = 18.2%`；在 ExCyTIn-Bench 達到 `Reward = 0.812`），針對其三大殘餘瓶頸進行 2026–2027 前沿技術升級：

1. **對應 Deep Learning Success Paths**：
   - **P6 — Knowledge-Augmented & Agentic Reasoning**（知識增強與代理推理）
   - **P7 — Uncertainty Quantification & Trustworthy AI**（不確定性量化與可信 AI）
   - **P8 — Test-Time Compute & Sequential Decision**（測試期計算擴展與序列決策）
2. **收斂 Top 3 核心技術（T1～T3）**：
   - **T1：Kill-Chain Graph-Augmented Agentic RAG（GraphRAG）** — 以 Entity–ATT&CK 二分知識圖譜取代扁平 Dense RAG，解決跨表多跳攻擊鏈語意斷裂問題。
   - **T2：Distribution-Free Conformal Prediction UQ** — 以 Split Conformal 預測集合 $\mathcal{C}_\alpha(\mathcal{E}_t)$ 取代啟發式邊界（$\delta = 0.05$），提供有限樣本 $1-\alpha$ 覆蓋率保證。
   - **T3：Uncertainty-Driven Adaptive Test-Time Planning（MCTS）** — 依即時 conformal 模糊度動態配置 SQL 查詢步數，取代固定上限 $B \le 5$ 迴圈。
3. **研究定位公式與典範轉移**：
   $$\text{Graph-Agentic RAG (T1: Structured Evidence)} + \text{Conformal UQ (T2: Guaranteed Reliability)} + \text{Adaptive Planning (T3: Cost-Aware Action)}$$
   > *From fixed-budget heuristic ReAct triage to uncertainty-calibrated, graph-grounded active cyber investigation.*

---

## 二、檔案結構說明

```text
DIC5-proposed-scheme-with-advanced-core-techniques/
├── README.md                              # 本中文說明文件
├── DIC5_Dialogue_Submission.md            # 【繳交項 1】完整對話與研究演進紀錄（課堂＋實驗室整併）
├── fig_dic5_infographic.svg               # 【繳交項 2】資訊圖表向量原圖（P6/P7/P8 演進＋Agent 2.0 架構）
├── infographic_dic5.html                  # 資訊圖表瀏覽器預覽與列印轉 PDF 工具
└── overleaf_dic5/                         # 【繳交項 2】Overleaf IEEEtran LaTeX 專案
    ├── main.tex                           # 論文主檔（IEEEtran conference 格式）
    ├── references.bib                     # 18 篇已查證之 BibTeX 參考文獻
    └── sections/
        ├── 01_introduction.tex            # I. Introduction（嚴格依 A2Z Outline G–L）
        ├── 02_related_work.tex            # II. Related Work（依 A2Z Outline M–O，含文獻摘要表、SWOT、4x5 比較表）
        └── 03_proposed_scheme.tex         # III. Proposed Scheme（依 A2Z Outline PA–PM，含演算法與 Theorem 1 證明）
```

---

## 三、Overleaf 匯入與編譯說明

Overleaf 的 **Existing project (.zip)** 功能需要上傳 `.zip` 壓縮檔（注意：免費版不支援直接從 GitHub 同步 Private Repo）。

1. 將本工作區中的 **`overleaf_dic5/`** 資料夾壓縮為 `overleaf_dic5.zip`（在 Windows 上對 `overleaf_dic5` 資料夾按右鍵 → **壓縮成 ZIP 檔案**）。
2. 登入 Overleaf → 點擊右上角 **New project** → 選擇 **Existing project (.zip)** → 上傳 `overleaf_dic5.zip`。
3. 點擊 **Recompile** 即可編譯出雙欄 IEEEtran 論文 PDF。

---

## 四、資訊圖表轉存說明

1. 用瀏覽器開啟 `infographic_dic5.html`。
2. 點擊頁面左上角 **Print / Save as PDF** 按鈕，選擇「另存為 PDF」即可取得高解析度資訊圖表 PDF 檔供作業繳交。
