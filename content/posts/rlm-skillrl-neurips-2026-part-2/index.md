---
title: "NeurIPS 2026 之後：RLM 與 SkillRL 之外的 Agent 架構路線 (Part 2)"
date: 2026-12-25
categories: ["machine learning", "llm"]
summary: "RLM 與 SkillRL 分別解決長文本推論與經驗累積兩個痛點，但都不是全面最強的單一 Agent 框架。本文整理平行與互補路線：圖結構記憶、MemRL、RSIPO、Hybrid RAG、Context Compression，以及生產級的 Coding-as-Action 與分層式多代理編排。"
math: false
toc: true
---

> 本文是 [Part 1：Recursive Language Models 與 SkillRL 的最新進展](/posts/rlm-skillrl-neurips-2026/) 的續篇。

**RLM（Recursive Language Models）** 和 **SkillRL** 並不是「全面最強的單一 Agent 框架」，而是各自在**長文本推論**與**經驗累積**這兩個痛點上，提出了目前最具代表性的前沿解法。

在 2026 年底的實務與研究中，這兩者解決的都是「怎麼減少無腦塞 Context Window」的問題：

* **RLM** 專注於「**推論期（Inference-time）的輸入拆解**」——靠寫程式把超長文本切成小塊，再遞迴呼叫子模型去讀。
* **SkillRL** 專注於「**訓練與演化期的經驗吸收**」——把過去成功與失敗的執行軌跡蒸餾成結構化的避坑規則（SkillBank），並與 RL 策略一起迭代。

它們彼此並不衝突，甚至可以結合使用。但如果你問的是「還有沒有更強、或在不同維度上更值得參考的方案」，目前的 Agent 生態主要有以下幾條並行且成熟的路線：

## 1. 記憶與經驗演化（SkillRL 的平行與進階路線）

SkillRL 把經驗存成文字規則並搭配 RL 微調，如果你在工程上不想走完整的 RL 訓練，或是希望記憶結構更強大，可以參考這幾個方案：

* **圖結構技能與記憶（如 Graph-based Memory / SkillGraph）**：SkillRL 的技能庫偏重扁平/分層檢索，而圖結構方案會把「實體、前置條件、操作步驟、失敗原因」連成知識圖譜。在跨多步驟、有強烈相依性的企業流程中，比單純用 Embedding 撈規則更不易漏掉關鍵條件。
* **MemRL / 執行期動態記憶**：專注於在推論與執行期即時更新、淘汰過時記憶，適合狀態變化很快的環境（例如客服系統或維運監控）。
* **RSIPO（Recursive Self-Improving Policy Optimization）**：同樣走「遞迴自我改進」路線，更強調在沒有人工標註的情況下，讓策略與輔助工具/技能共同演化。

## 2. 長上下文與超長文件處理（RLM 的互補與替代方案）

RLM 用 Python REPL 遞迴切片非常適合「需要跨全文做精準多跳推理、或是寫程式探勘資料（如大型 Codebase、跨年度財報）」的場景，但它的缺點是**延遲較高、需要嚴格的沙盒安全隔離**。其他常見方案包括：

* **混合式檢索增強（Hybrid RAG + ColBERT 晚交互檢索）**：對於企業級的知識庫問答，與其每次都讓模型從零寫 Python 腳本去 `grep` 文件，不如先用向量 + 關鍵字 + ColBERT 這類高精準度重排（Rerank）把候選段落壓縮到幾千 Token，速度會比 RLM 快上許多。
* **Context Compression / 記憶體管理型架構（如 MemGPT / Letta 概念）**：模擬作業系統的虛擬記憶體，讓 Agent 主動把不常用的資訊換出（Page out）到外部資料庫，只保留當前工作需要的重點在 Context Window 裡。

## 3. 主流工程界真正「最強」的生產級做法：Coding-as-Action 與 Multi-Agent 編排

在 2026 年的實際落地中，單純靠論文裡的單一技巧很難打天下。目前公認最穩健的架構通常是**組合拳**：

* **CodeAct / 沙盒工具執行**：這其實和 RLM 的精神一致——與其設計一堆死板的 JSON Function Calling，不如直接給模型一個受控的 Python/Shell 沙盒，讓它自己寫程式呼叫 API、處理資料、驗證結果。
* **分層式多代理（Hierarchical Multi-Agent）**：把「規劃者（Planner，用最強的推理模型）」、「執行者（Worker，用便宜快速的輕量模型）」與「審查者（Critic/Verifier，負責跑測試或檢查輸出）」拆開。這比單一 Agent 硬扛到底更穩定，也更容易控制 API 成本。
* **測試時運算擴展（Test-Time Compute / Reasoning Models）**：搭配本身就具備長鏈推理與自我驗證能力的模型，在關鍵決策點多花一點思考 Token，往往比外部套用複雜的 Prompt 框架更直接有效。

## 總結建議

如果你做的是**超長文件分析或大型專案重構**，RLM 的「沙盒切片 + 遞迴派發輕量模型」非常值得借鏡，但實務上建議先搭一層檢索（RAG）縮小範圍再進沙盒。如果你做的是**客服、維運或自動化測試代理**，SkillRL 的「不存冗長 Log，只把失敗原因蒸餾成避坑規則」是非常實用、且**不需要重新訓練模型就能立刻落地**的設計模式。

如果你目前正在開發特定的 Agent 應用（例如長文件問答、寫程式代理或內部流程自動化），可以說說你的場景，我可以幫你評估哪幾種架構組合最省成本又有效。
