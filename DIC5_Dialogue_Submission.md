# DIC 5 完整對話與研究演進紀錄（Dialogue Submission）

> **作業名稱**：`DIC5-proposed scheme with advanced core techniques`  
> **專題名稱**：AI SOC Analyst Agent 2.0（延續自 DIC4 第 16 組：AI SOC Analyst Agent）  
> **繳交項目**：1. 對話（本文件整併課堂筆記脈絡與實驗室專題設計討論）  
> **日期**：2026-12-09  

---

## 第一階段（課堂階段）：作業規格與方法論確立

### 1.1 課堂白板三大核心目標
- **目標 1（脈絡搞清楚 DL）**：盤點 Deep Learning 技術演進分支（Top 10 DL Success Paths），對齊 2026–2027 前沿方向。
- **目標 2（定位自己的研究發展）**：從既有專題基礎出發，往 2026–2027 推進並收斂至 **Top 3 互補核心技術（T1、T2、T3）**，形成完整閉環系統。
- **目標 3（Article Summary Table 與 A2Z 寫作）**：建構與研究直接相關的真實文獻摘要表與深度討論，並嚴格依課程 **`A2Z Outline`**（`I. Intro G–L`、`II. Related Work M–O` 含 SWOT 與 `4x5 table`、`III. Proposed Scheme PA–PM`）產出 **Overleaf LaTeX** 與 **資訊圖表（Infographic）**。

### 1.2 課堂關鍵 Prompts 與格式共識
1. **Success Path 盤點與反查**：使用 `List top 10 DL success path and their important techniques up to date` 與 `[技術] belong to which success path` 雙向定位。
2. **收斂原則（Focus on Top 3）**：避免技術關鍵字堆疊，每項核心技術對應一個明確研究問題。
3. **寫作邊界**：`Related Work` 僅介紹基本原理與優缺點比較（`4x5 table`），完整數學推導與演算法保留至 `III. Proposed Scheme (PA–PM)`。
4. **資訊圖表風格**：採用垂直時間軸演進圖（歷史里程碑灰底、選定 2026–2027 技術深綠高亮）搭配閉環系統架構圖。

---

## 第二階段（實驗室階段）：結合 DIC4 專題與 AI SOC Analyst Agent 2.0 設計

### 2.1 DIC4 既有基礎與殘餘瓶頸盤點
- **使用者提供 DIC4 專題資料**：`AI SOC Analyst Agent: A Spec-Driven Multi-Tier System Orchestrating Machine Learning Triage, MITRE ATT&CK Reasoning, and Bounded LLM Planning`（採用 IEEEtran Overleaf LaTeX）。
- **DIC4 已達成基準**：
  - 八模組 RFC 2119 規格架構、GBDT + TreeSHAP、靜態 MITRE ATT&CK STIX 2.1 Dense RAG、固定上限 $B \le 5$ ReAct + Evidence Gate。
  - 在 Microsoft GUIDE（707k 事件、6,100 租戶）達到 `Macro-F1 = 0.895`、`TP FNR = 6.8%`、`HER = 18.2%`；在 ExCyTIn-Bench 達到 `Reward = 0.812`。
- **識別出的三大瓶頸**：
  1. 扁平 Dense RAG 切斷了跨表多跳攻擊鏈（Kill-Chain）語意關聯。
  2. 啟發式融合邊界（$\delta = 0.05$）在跨租戶分佈漂移（Distribution Shift）下缺乏有限樣本覆蓋率保證。
  3. 固定 $B \le 5$ 迴圈對顯著良性告警（BP）浪費算力，卻對複雜橫向移動調查過早截斷。

### 2.2 補齊 Top 10 DL Success Paths 與雙向定位
- **討論結論**：補齊課堂未顯示的 P6～P10（涵蓋 Knowledge-Augmented & Agentic Reasoning、Uncertainty Quantification、Test-Time Compute & Sequential Decision、Multimodal Fusion、Edge/Federated Deployment），並將本專題精準定位於 **P6、P7、P8** 三條路徑。

### 2.3 收斂 Top 3 進階核心技術（T1～T3）
- **T1 — Kill-Chain Graph-Augmented Agentic RAG (GraphRAG)**（*Structured Evidence*｜P6）：建構 Entity–ATT&CK 二分知識圖譜，解決多跳日誌關聯推理斷裂問題。
- **T2 — Distribution-Free Conformal Prediction UQ**（*Guaranteed Reliability*｜P7）：以 Split Conformal Prediction 集合 $\mathcal{C}_\alpha(\mathcal{E}_t)$ 取代啟發式 $\delta=0.05$，提供數學可證的 $1-\alpha$ 覆蓋率保證。
- **T3 — Uncertainty-Driven Adaptive Test-Time Planning (MCTS)**（*Cost-Aware Action*｜P8）：依即時 conformal 模糊度 $|\mathcal{C}_\alpha| > 1$ 動態配置 SQL 查詢步數，兼顧延遲與 API 成本。
- **研究定位公式**：
  $$\underbrace{\text{Graph-Agentic RAG}}_{\text{T1: Structured Evidence}} + \underbrace{\text{Conformal UQ}}_{\text{T2: Guaranteed Reliability}} + \underbrace{\text{Adaptive Planning}}_{\text{T3: Cost-Aware Action}}$$
- **典範轉移宣言**：*From fixed-budget heuristic ReAct triage to uncertainty-calibrated, graph-grounded active cyber investigation.*

---

## 第三階段：文獻查證、Overleaf LaTeX 與資訊圖表產出

### 3.1 真實論文檢索與查證
- **AI 核心技術文獻**：Edge et al. (2024, GraphRAG `arXiv:2404.16130`)、Singh et al. (2025, Agentic RAG Survey `arXiv:2501.09136`)、Zhang et al. (2025, Robust Conformal IDS)、Gan et al. (2025, MASTER LLM-MCTS `arXiv:2501.14304`)、Wang et al. (2025, MCTS-Judge `arXiv:2502.12468`)。
- **資安領域（Domain Knowledge）文獻**：Alahmadi et al. (2022)、Freitas et al. (2024, CGR)、Lekssays et al. (2025, TechniqueRAG ACL)、Wei et al. (2025, CORTEX)、Tsegai et al. (2026, AIDA)、Wu et al. (2026, ExCyTIn-Bench ICML)、Tilbury & Flowerday (2026, Vigilance Paradox)。

### 3.2 最終交付產物清單
1. **Overleaf LaTeX 專案（`overleaf_dic5/`）**：
   - `main.tex`、`references.bib`
   - `sections/01_introduction.tex`（嚴格對應 A2Z `G–L`）
   - `sections/02_related_work.tex`（嚴格對應 A2Z `M–O`，含 Article Summary Table、SWOT 與 `4x5` 比較矩陣）
   - `sections/03_proposed_scheme.tex`（嚴格對應 A2Z `PA–PM`，含 Algorithm 1 虛擬碼、具體範例與 Theorem 1 數學證明）
2. **資訊圖表（Infographic）**：
   - `fig_dic5_infographic.svg` 與 `infographic_dic5.html`（含 P6/P7/P8 垂直演進高亮圖 + Agent 2.0 閉環系統架構圖）
3. **對話紀錄**：`DIC5_Dialogue_Submission.md`（本文件）
