---
title: "NeurIPS 2026 之後：Recursive Language Models 與 SkillRL 的最新進展 (Part 1)"
date: 2026-12-25
categories: ["machine learning", "llm"]
summary: "RLM 與 SkillRL 兩篇論文在 NeurIPS 2026 亮相後，開源生態、基準測試數據與後續衍生研究的進展整理：RLM 以遞迴查詢處理 10M+ Token 輸入，SkillRL 則以技能庫演化搭配強化學習，在 ALFWorld、WebShop 與搜尋增強任務上超越強力基線。"
math: false
toc: true
---

兩篇論文在 **NeurIPS 2026（2026 年 12 月）** 正式亮相後，目前在開源生態、基準測試數據與後續衍生研究上都有相當具體的進展：

## 1. MIT《Recursive Language Models》（RLM）

* **論文與開源狀態**：由 MIT CSAIL 團隊（Alex Zhang 等）於 2025 年底發布預印本（[arXiv:2512.24601](https://arxiv.org/html/2512.24601v1)），並於 **NeurIPS 2026** 正式錄取。官方程式碼已開源於 [GitHub (alexzhang13/rlm)](https://github.com/alexzhang13/rlm)，可直接作為現有模型的 drop-in wrapper 整合進應用中。
* **效能與成本數據**：實測可處理 **10M+ Token** 的輸入（超出單一模型有效視窗約兩個數量級）。在 BrowseComp-Plus（1K）任務上，使用 RLM (GPT-5) 的平均單次成本為 **$0.99**（低於 GPT-5-mini 直接吞下 6–11M Token 的 $1.50–$2.75），且表現比傳統摘要與檢索基線高出 **29% 以上**。
* **最新研究方向**：目前 RLM 主要是「推論期（Inference-time）」的外部框架。作者團隊指出，下一步的重點在於**原生訓練（Training as RLMs）**——將 RLM 在 REPL 環境中寫程式、切片與遞迴查詢的軌跡視為一種推理過程，透過純量獎勵（速度、Token 效率、準確率）直接訓練模型學會最有效率的遞迴拆解策略。

---

## 2. 《SkillRL》（Recursive Skill-Augmented RL）

* **論文與開源進度**：論文（[arXiv:2602.08234](https://arxiv.org/abs/2602.08234)）於 2026 年 10 月發布 v2 修訂版並確認錄取 **NeurIPS 2026**。官方 [GitHub (aiming-lab/SkillRL)](https://github.com/aiming-lab/SkillRL) 已釋出完整的訓練與復現資源：
  * 訓練程式碼與環境設定（ALFWorld、WebShop、Search）已完整開源。
  * **Hugging Face 模型權重（Checkpoints）** 已釋出，可直接作為後續 RL 訓練的 warm start。
  * **SFT 資料集與資料生成腳本** 也已於 2026 年中陸續公開。
* **技術細節與數據更新**：最新 v2 實驗在 ALFWorld、WebShop 與 7 個搜尋增強任務上，表現超越強力基線 **15.3% 以上**。相較於儲存原始軌跡（Raw Trajectories），其 SkillBank 搭配 `Qwen3-Embedding-0.6B` 檢索機制，可達到 **10%–20% 的 Token 壓縮率**，甚至能讓 7B 參數規模的模型在特定基準上擊敗 GPT-4o。
* **衍生與平行研究**：SkillRL 帶動了「技能演化 + 強化學習」的路線，近期已陸續出現多篇相關延伸研究，例如將技能庫改為圖結構演化的 **SkillGraph**、主打技能與策略共同演化的 **RSIPO**（*Recursive Self-Improving Policy Optimization*），以及專注於執行期記憶強化學習的 **MemRL**。

---

續篇：[Part 2：RLM 與 SkillRL 之外的 Agent 架構路線](/posts/rlm-skillrl-neurips-2026-part-2/)
