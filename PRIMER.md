# Knowledge-Management Primer

由 Claude 維護的 LLM wiki，整合「AI new tech & studies」與「system design & code style」兩個 project 的討論。更新：2026-12-27（weekly）。

## 怎麼用
- 查東西：先讀 `wiki/_index.md`，再讀相關頁，沿 `[[slug]]` 走；需要原文時看頁面 `sources` 指向的 `raw/`。
- 引用：`KM:<slug>`，對應 `wiki/**/<slug>.md`；slug 不改名。
- 可信度看 `{標記}`：原文 / 官方文件 > 討論結論 > 我的判斷；`{使用者決定}` 是已做的決定，不必重談。
- 跨領域連結在 `wiki/bridges/`。複習看 `review/` 週報。

## 主題入口
- Agent 記憶與 dreaming：KM:agent-memory
- Agent harness 與省 token：KM:agent-harness-design
- AI 評估：KM:ai-evaluation
- 可靠的事件處理：KM:reliable-event-processing
- 知識檢索設計：KM:knowledge-retrieval-design
- 身分驗證與授權：KM:identity-and-access
- 有金流的多步驟流程（3C 回收案例）：KM:gg-recycling-case-study
- Earnings 流程與 GCP ↔ on-prem：KM:earnings-gcp-onprem-handover

## 反覆出現的原則
- 每份資料只有一個寫入者；做不到才用樂觀或悲觀鎖，重做昂貴（LLM 呼叫）時避免樂觀鎖：KM:single-writer、KM:optimistic-concurrency-x-pessimistic-lock
- 能用程式決定的不交給 LLM；LLM 只判斷意思：KM:deterministic-over-llm
- 大資料留在環境，prompt 只放 handle 與預覽：KM:pass-by-reference
- 用明確信號取代猜測的時間差：KM:completion-marker
- 流程用 DB 狀態機串起來，每個狀態一個寫入者，轉換一律 CAS；例外也是狀態：KM:state-machine-ownership、KM:exception-state-branch
- 檢查與寫入要在儲存端一次完成；擋過期 worker 用 fencing token：KM:versioned-write、KM:worker-pool-claim
- 衝突最便宜的處理是讓它不發生：依 key 分給唯一的執行者：KM:partition-by-key
- 讀分給 replica、寫仍只有 primary；replica 會落後：KM:read-replica
- Lock 只管互斥、不管順序；舊事件不能蓋新結果要靠 version check：KM:lost-update
- 時間不是事件，要有東西盯時鐘；NOTIFY 只負責叫醒，資料列才是真相：KM:downstream-trigger-modes
- 先診斷錯誤是 bias 還是 variance，再決定補資訊或投票；分數要報區間：KM:ensemble-bias-variance、KM:bootstrap-confidence-interval
- 先占後確認、到期自動釋放，確認與回收都用條件寫入：KM:seat-hold
- 發布寫不可變 release 再切 pointer；回滾是指回舊版，不刪新版：KM:single-source-of-truth
- at-least-once 加冪等，得到只生效一次：KM:idempotent-consumer、KM:transactional-outbox
- 入口小、細節往下找；常駐層只放規則與指標：KM:progressive-disclosure、KM:injected-context
- 新教訓先 pending，重複出現且有證據才升級：KM:promotion-gate
- 改規則前先跑 golden cases；改版決策看主指標加護欄：KM:golden-regression-gate、KM:primary-guardrail-gate
- 驗收標準問「做完沒有」、eval 問「新版好不好」；零容忍的安全靠權限強制，測試只驗證：KM:acceptance-criteria、KM:red-team-eval-x-every-layer-authn-authz
- 先找出壞在哪一段再修：分段測試定位、Recall@k 分類漏掉的文件：KM:component-level-evals、KM:recall-improvement
- 一份 rubric 管一種失敗；judge 先和人對答案，分開看 TPR 與 TNR：KM:eval-rubric、KM:llm-judge-calibration
- 外部文字是資料不是指示；縮小權限、關鍵動作交人：KM:dreaming-x-web-content-acquisition
- LLM 呼叫 tool 時，授權由 server 依 scope 強制，token 不進對話：KM:mcp-server-auth
- 衍生複本錯了回 source 重建；資料改了刪 cache，TTL 兜底：KM:cache-invalidation、KM:injected-context-x-cache-invalidation
- 檢索評測的索引、few-shot、測試三份資料不重疊：KM:reflection-qa

## 已做的決定（不必重談）
- 使用者 agent system 的五層記憶與升級規則：KM:agent-system-memory-layers
- 使用者的 PM agent 系統（唯一寫入口、db 強制順序、批准只有使用者）是各概念的對照實例：KM:pm-agent-system
- Dreaming 實作 D1–D5 與本 repo 的分工：KM:km-dreaming-design
- 專案分層 common / worker / monitor / helper：KM:worker-monitor-split
- 每一層都驗 token、只做自己那層的授權，不相信上一層（2026-12-02）：KM:every-layer-authn-authz；入口白名單寫死：KM:gateway-authn-service-authz
- 規模小時預設一個 Postgres：KM:postgres-hub；元件由便宜到貴選，只自建小而和業務綁在一起的：KM:build-vs-buy
