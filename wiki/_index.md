# Wiki Index

自動產生（`python3 scripts/km.py index`），請勿手改。更新日期：2026-12-27。
標記：`AI` = ai-new-tech，`SD` = system-design。引用格式：`KM:<slug>`。

## 主題總覽 Topics

- [[agent-harness-design]] `AI` — 使用者以檔案為中心的 agent system：入口地圖、EXEC_PLAN、五層記憶、三個省 token 機制、scale-out 與 Preprocess
- [[agent-memory]] `AI` — Transcripts → Notes → Wiki → Injected context，dreaming 在背景校正與整理各層
- [[ai-evaluation]] `AI` — 離線題庫加 paired test 擋壞版本、線上 A/B 證明更好；前提是題庫與 grader 都代表 User，決策過主指標與護欄兩關
- [[earnings-gcp-onprem-handover]] `SD` — Event Calendar 觸發 GCP 上的 AI 處理，結果先落地 GCS，再經單一 Adapter 交回 on-prem 的 Raw → Stage → Portal；三條流程只差 GCP 側
- [[gg-recycling-case-study]] `SD` — 用一個 3C 回收服務（估價 → 出價 → 收貨檢查 → 付款 → 轉售或回收）把狀態機、CAS、worker pool、outbox、audit、權限、例外流程串成一套完整設計
- [[identity-and-access]] `SD` — 從 OAuth/OIDC 概念、Gateway 集中驗證、Web 的 BFF，到 MCP server：祕密留在能保守祕密的一方，經過不可信一方的東西只放被看到也沒用的值，授權由程式強制
- [[knowledge-retrieval-design]] `SD` — 檢索方法的差別在關係何時建；實務上 SQL 縮範圍、摘要層找與排、原文當證據，精確欄位用結構化查詢不用向量猜
- [[reliable-event-processing]] `SD` — at-least-once 傳輸下讓業務效果只發生一次：outbox、冪等消費、lease 回收、Saga 補償、精準計時、明確完成信號

## 概念 Concepts

- [[agent-orchestration-patterns]] `AI` — 單一 agent 做大任務有自我檢查盲點、context 過長、指令層層變形三個問題；七種 pattern 各治其一，依成本由低到高選，預設先加逐字傳達
- [[asyncio-vs-threads]] `SD` — 兩者都是一個工作等 I/O 時讓別的先跑，差別在誰負責切換與每個等待中工作的 memory；並行數幾十個以內用 thread pool，數百以上、串流或統一 timeout 用 asyncio，CPU-bound 用 multi-process
- [[bootstrap-confidence-interval]] `AI` — 在既有成績單上放回式重抽，估計分數因題目難易組合而晃多大；比較兩版用 paired bootstrap 重抽題號，讓題目運氣對兩邊相同而抵消；不用重跑 agent
- [[btree-vs-lsm]] `SD` — B Tree 原地更新、偏重讀（點查與範圍查詢快、延遲穩定，代價是隨機寫）；LSM Tree 全部順序寫、偏重寫（吞吐高，代價是讀要查多檔與背景 compaction）；沒有明確寫入瓶頸就先用 PostgreSQL
- [[cuped]] `AI` — 用實驗前就有、且不受新版影響的資料扣掉本來的差異，變異約縮小為 (1 − ρ²) 倍
- [[dimension-reduction]] `AI` — 降維在保留結構的前提下把高維向量變成少數維度；UMAP 保鄰居但扭曲距離，PCA 旋轉後丟掉變化小的軸，LoRA 把同樣的 low-rank 想法用在微調的改動量
- [[dreaming]] `AI` — 離線回頭檢視 transcripts 與現有記憶，校正錯誤、建 wiki、提升關鍵筆記、補缺口
- [[ensemble-bias-variance]] `AI` — 先判斷錯誤是 bias（每次錯得一樣）還是 variance（每次錯得不同）再選方案：投票與 bagging 降 variance，boosting 與補資訊降 bias；成員錯誤越相關，投票越沒用
- [[git-merge-strategies]] `SD` — 三種把 feat 放回主線的方式程式碼結果通常一樣，差別只在 history；預設 Squash，commit 寫得好且要一直線才 Rebase + FF，要看出一組並整組 revert 才 Merge no-ff；只 rebase 還沒推出去的 commit
- [[golden-dataset]] `AI` — 固定題庫要代表 User 的需求：分 dev 與 held-out、對照題目分布、補尾部風險、持續回填失敗
- [[grader-alignment]] `AI` — 讓 LLM judge 的判斷與 User 一致、無偏、穩定：用 kappa、McNemar、mutation test、順序交換檢查，用理由與偏好修正
- [[harness2]] `AI` — 不改模型、不需標準答案，針對單一任務 Propose-Probe-Compose 改善 harness，並把有效的原因存進 library
- [[injected-context]] `AI` — 每個 session 都載入的一小層；放關鍵規則加指向下層的指標，錯誤會擴散到所有 session
- [[interface-protocols]] `SD` — 五者都在約定兩方怎麼溝通，但種類不同：Jinja 是工具、OpenAPI 是描述檔、GraphQL 是介面、MCP 與 A2A 是協定；LLM 只讀寫文字，協定格式給 framework 讀，說明文字給 LLM 讀
- [[inverted-index-bm25]] `SD` — Inverted index 是「詞 → 含這個詞的文件」對照表，負責找候選；BM25 給候選打分排序；向量搜尋用另一種索引（HNSW），擅長同義說法；兩者合用就是 hybrid search
- [[llm-wiki]] `AI` — LLM 把原始資料編譯成互相連結的頁面；跨文件問題幫助最大，但會膨脹、需要維護
- [[medallion-architecture]] `SD` — 資料分 bronze（原樣、不改）、silver（清理）、gold（業務聚合）三層，單向流動、下游可從上游重算；它是結構，SSOT 是「聽誰的」規則，兩者可並用
- [[memory-salience]] `AI` — 寫記憶是預測；強模型自己判斷什麼值得記比固定規則好，告訴它目的而不是規定怎麼用
- [[meta-harness]] `AI` — 凍結模型、只改 harness；Meta-Harness 在一組題目上用 dev set 的 rubric 分數挑候選，每個候選只加一個機制，最後用 held-out test 估計；修復題要升、回歸題要持平才採用
- [[oauth-oidc]] `SD` — OAuth 管授權（能做什麼），OIDC 加在 OAuth 上管登入（你是誰），SSO 是登入一次用多個系統的目標，Keycloak 是照兩者發 token 的 Identity Provider
- [[ontology-knowledge-graph]] `AI` — Ontology 規定允許哪些類型與關係，Graph 存真實的節點與邊；用 ontology 當 LLM 抽取與檢查的標準
- [[paired-test]] `AI` — 同一題 A、B 都回答，用每題的差做檢定，扣掉題目難度的雜訊；依結果型態事先選檢定
- [[pessimistic-lock]] `SD` — 先鎖再做讓後到者等待；和樂觀鎖的差別只在衝突何時處理，重做昂貴時選悲觀鎖或 single writer queue
- [[pubsub-delivery]] `SD` — Pub/Sub 的 queue、ack 狀態與 filter 都在 subscription 上；同一 subscription 的 listener 分工、不同 subscription 各收一份；ack deadline 重送加 dead letter 得到 at-least-once
- [[reflection-qa]] `AI` — 把文件改寫成可獨立理解的 QA，同時當 Q-Q 檢索索引、rerank 訓練與評測資料、evaluator 測試題；關鍵是每題記下 gold chunk，並把索引集與測試集分開
- [[rerank-strategies]] `AI` — 三種 rerank 的差別是 LLM 一次看幾份文件（1、2、整串）：看越多越能互相比較，但 context 越長；同樣三種方式也用在 LLM-as-judge
- [[scheduled-task-modes]] `SD` — 綁定 session 到點回到同一個對話、沿用上下文與授權但只能一次性；每次新 session 支援 cron、每次乾淨，但沒有記憶、需要人確認的動作沒人在就停
- [[skill-state]] `AI` — 每步只給程序規格、結構化狀態與最新觀察，推理用完即丟，prompt 大小固定
- [[time-ordered-id]] `SD` — 隨機 UUIDv4 讓寫入散在整棵 B Tree，目標頁多半不在記憶體、每次寫入先讀硬碟；UUIDv7 與 Snowflake 把時間戳放在最前面，ID 一直變大、寫入集中在最右邊的熱頁，同時保留各機器自己產生 ID 的好處
- [[vector-index-ann]] `AI/SD` — 向量相似搜尋是任務；brute-force 每筆都算、100% 準但慢，ANN 用「幾乎最近」換速度，HNSW 是最常用的 ANN（多層圖，上層大步跳、下層小步找）；要用 Recall@k 對照 brute-force 量漏了多少
- [[write-ahead-log]] `SD` — WAL 是只追加的日誌，規則是先寫 WAL 才改 data page，讓 commit 只需一次順序寫、當機後可重播；它回答「當機後怎麼不掉資料」，SSOT 回答「不一致時聽誰的」，兩者層次不同、共同點是方向單一、下游可重建

## 設計模式 Patterns

- [[acceptance-criteria]] `AI` — 把「做好」拆成一條條能回答 pass / fail 的句子，存成 feature list 檔案，所有 passes 從 false 開始，由 evaluator 依證據逐條更新；對抗 agent 的規格不足與跨 session 失憶
- [[bff-token-handler]] `SD` — BFF 當 confidential client 跑 Authorization Code + PKCE，token 與祕密留在後端，瀏覽器只拿 HttpOnly 參考 cookie；每段連線各用一種信任方法，AuthZ 在 BFF、後端、DB RLS 各檢查一次
- [[build-vs-buy]] `SD` — 每個元件依「公司平台已有 → Postgres 能做 → Python 套件 → 新的開源或託管服務 → 自建」由便宜到貴選；自建只留給一張表加幾十行、和業務綁在一起、能用 golden cases 驗證的東西
- [[cache-invalidation]] `SD` — 先寫 DB 再刪 cache、TTL 當安全網；熱門 key 用請求合併、查不到的用 NOT_FOUND 加 Bloom filter；有幾份 cache 就要刪幾份，越靠近使用者越難刪
- [[coding-factory-flow]] `AI` — 一個需求先走 8 步（原文 → grill → AC → spec → 審查 → 定稿 → 架構與 Feature Map → 任務卡），再一次開發一個 leaf feature，接著 review、錯誤分析、交接；每一步由聊天驅動，順序由 db 強制，批准只由使用者給
- [[completion-marker]] `SD` — 用 completion marker、commit、idempotency key 這類明確信號判斷資料是否可讀或事件是否已處理，不用固定時間緩衝
- [[component-level-evals]] `AI` — 把系統拆成 retrieval、generation、tool call 幾段各自檢查；答錯時先從前段查起，知道哪一段壞了才修，避免改 prompt 修錯地方
- [[contextual-chunk-index]] `AI` — 每個 chunk 附上 context（解決文件側失去上下文）與常問問題（解決問句對陳述句的落差），兩者可疊加；先補 context 再產生問題，用多向量或分開索引起步以便消融
- [[deterministic-over-llm]] `AI/SD` — SQL、公式、程式、Code 評分能確定的部分不讓 LLM 猜；LLM 只做判斷意思、摘要與模糊決策
- [[downstream-trigger-modes]] `SD` — 下游得知「該做 B 了」有三種方式：上游推（webhook + outbox）、下游定期拉（cron polling + SKIP LOCKED）、下游計時（排程表 + 睡到 deadline）；時間不是事件，一定要有東西盯時鐘；NOTIFY 只是叫醒，資料列才是真相
- [[error-analysis-loop]] `AI` — 讀真實失敗、分類計數，再把失敗類型寫成測試並回填題庫、回歸集與 judge rubric
- [[eval-criteria-checkers]] `AI` — 標準要寫到兩位專家看同一份結果得到同一個 pass 或 fail；評分以最終狀態（outcome）為主、過程為輔；能用程式判斷就用 code，判斷意思才用 LLM rubric，主觀感受才交人
- [[eval-rubric]] `AI` — Rubric 把一種 failure mode 寫成可重複的 PASS/FAIL 標準（定義、條件、edge case、例子、Ignore、版本），讓不同的人與 LLM judge 得到同一個判定；用 Cohen's kappa 檢查寫得夠不夠清楚
- [[event-driven-timer]] `SD` — Scanner 讓排程表貼近現實，Executor 用 min-heap 或 timing wheel 睡到下一個事件才醒，取代固定間隔輪詢
- [[event-log-current-state]] `SD` — 事實只追加寫進 event log，現在狀態用 view 或 materialized view 算；明細可算出餘額，餘額不能還原明細
- [[event-vs-api]] `SD` — 要馬上拿答案才能繼續用 API；可以晚點處理、或多個模組想知道就用 event；共用一個 DB 時模組間交接用「狀態即事件」，要發到 queue 的訊息才用 outbox
- [[exception-state-branch]] `SD` — 例外不是出錯時補的程式碼，而是狀態機的支線；每個例外都要設計新狀態、轉換、唯一寫入者、權限列與出口，否則只能靠人手改資料、繞過所有保護
- [[gateway-authn-service-authz]] `SD` — 所有來源經單一 Gateway 入口，驗證規則與白名單寫死、不信任自稱來源；2026-12-02 起後面每一層也要自己驗，不再只靠 Gateway
- [[golden-regression-gate]] `SD` — 把正常與失敗路徑固定成可執行的 golden cases，改規則、prompt、schema 前先跑，結果變了就擋下
- [[hybrid-search-rrf]] `SD` — 關鍵字排名與向量排名各算一次，用 RRF 只看名次合併，同時抓到精確名詞與同義說法
- [[idempotent-consumer]] `SD` — 用已處理事件 ID 或 idempotency key 去重，讓重送、重試、補償都只生效一次
- [[lease-reaper]] `SD` — 用 FOR UPDATE SKIP LOCKED 領工作並設 lease，到期沒 ack 由 reaper 放回，worker 當機不會卡死
- [[llm-judge-calibration]] `AI` — LLM judge 照 rubric 標 PASS/FAIL 前，先和人的標註比對：分開看 TPR 與 TNR、在 dev 調 prompt、test 只跑一次；用 Rogan-Gladen 從 judge 的通過率反推真實通過率
- [[lost-update]] `SD` — Lock 只管不同時做，version check 只管舊的不能蓋新的；單 pod 時每個 key 一把 lock，把「讀 version → 處理 → 寫入」包在 lock 裡；多 pod 時把檢查與寫入交給儲存端
- [[mcp-server-auth]] `SD` — MCP server 是 OAuth resource server：只驗 token 不發 token、檢查 aud、不轉發使用者 token；不可信的一方是 LLM，所以授權由 server 強制、token 不進 LLM、每一層都再檢查
- [[ontology-guided-query]] `AI` — Query agent 把 ontology 當 catalog 與檢查表：先找入口 node，再依 node 類型的關係一步步走，或一次寫出查詢再用 ontology 檢查；Palantir 更進一步只讓 agent 透過包好的工具讀、算、改
- [[optimistic-concurrency]] `AI` — 寫入時附上讀到的版本 hash，不符就失敗並重讀重試，避免 last-write-wins
- [[partition-by-key]] `SD` — 用 hash(key) % N 把同一個 key 永遠交給同一個 worker，讓衝突在源頭消失；分區 hash 決定「誰來做」，版本 hash 判斷「資料變了沒」，分區之後仍要保留 CAS 並保護跨 key 的共用位置
- [[pass-by-reference]] `AI/SD` — 大資料留在執行環境，context 只放 handle 與有界預覽，模型寫程式取聚合結果
- [[primary-guardrail-gate]] `AI` — 一個主指標下結論，加幾個事先定好門檻的「不能變差」指標；任何一個沒過就不採用
- [[progressive-disclosure]] `AI` — 給 agent 一個小而穩定的入口，再用指標教它往哪裡找細節，而不是一次塞進所有規則
- [[promotion-gate]] `AI/SD` — 新教訓、規則、決策先放待定區，在多個案例重複出現且有證據才升到長期或常駐層
- [[read-replica]] `SD` — 寫入只交給一台 primary，讀取分給多台 replica；replica 靠重播 primary 的 WAL 同步，所以有複寫延遲，而且加 replica 不會讓寫入變快
- [[recall-improvement]] `SD` — 漏掉文件只有兩種洞：index 沒記下來，或記了但說法接不到；先量 Recall@k 診斷，再由便宜到貴選「更完整」（alias、同義詞、上下文前綴）或「多入口」（多 analyzer、多向量），最後才換 model 或 fine-tune
- [[red-team-eval]] `AI` — 上線前沒有真實失敗 trace，就用 Red Team agent 依「角色 × 資料領域」矩陣產生攻擊並收集失敗，再做 error analysis；Red Team 題另成必須全過的一套，零容忍的安全靠系統權限強制，測試只是驗證
- [[retrieval-sufficiency-evaluator]] `AI` — 把真實問題 Q-Q 比對到 reflection QA，借答案當預期事實，造出「夠 / 不夠」案例，人工抽驗後依相似度放進 evaluator prompt；索引、範例池、評測集三份互不重疊
- [[saga-compensation]] `SD` — 跨服務流程拆成多個本地交易，失敗先冪等重試，用盡就反向補償，補償失敗進 dead-letter 交人
- [[seat-hold]] `SD` — 先用 CAS 暫時占住並設到期時間，再確認買下；到期由 reaper 釋放，確認與釋放兩邊都用條件寫入，讓資料庫決定唯一贏家
- [[shared-model-pvc]] `SD` — 大模型由一個 Job 從 MinIO 下載一次到 ReadWriteMany 的 PVC，多個 Pod 唯讀掛載共用；省下載次數與磁碟空間，但每個 Pod 的 memory 仍要各放一整份
- [[single-source-of-truth]] `SD` — 只有一個地方可以編輯，其他都是單向產生、可重建的複本；發布時整組寫入不可變 release，最後原子切換 pointer
- [[single-writer]] `AI/SD` — 每份資料只讓一個寫入者負責，從結構上消除並行寫入衝突
- [[state-machine-ownership]] `SD` — 把業務流程拆成模組，用存在 DB 的狀態機串起來；每個狀態只有一個寫入者，合法轉換放在 order_transitions 表由 trigger 強制，模組只透過 seam 測試
- [[state-transition-authz]] `SD` — 授權是「角色 + 範圍 + 目前狀態 → 狀態轉換」，權限表就是轉換表多兩欄；自動 worker 用各自最小權限的 service account，事件只帶事實不帶權限
- [[transactional-outbox]] `SD` — 業務變更與要發出的事件寫進同一個 DB transaction，再由 relay 送出，避免資料改了事件沒發
- [[trigger-audit-log]] `SD` — 每次狀態轉換由 DB trigger 在同一個 transaction 追加一列到 append-only 表，同時記 DB 身份 writer 與程式傳入的 actor；缺 actor 就拒絕，讓「狀態變了卻沒紀錄」在結構上不可能
- [[two-layer-judge-check]] `AI` — 第一層 pointwise 依 rubric 打分保留絕對尺度；只在容易錯的相鄰分數才啟動第二層，和相鄰分數的 anchor 兩種順序各比一次，矛盾才重打一次，仍矛盾交人；要用人工標註與便宜基準線驗證值不值得
- [[versioned-write]] `SD` — 多個寫入者寫同一個 object 時，比 input version、不比較新就 skip，再用儲存端的條件寫入（GCS ifGenerationMatch）讓檢查與寫入成為同一個原子動作；412 就重讀重試，用盡交給重送
- [[web-content-acquisition]] `SD` — 官方 API → 背後 JSON → web fetch → headless / 爬蟲服務 → browser agent，由便宜到貴；被擋就停交人，網頁內容一律當不可信輸入
- [[worker-pool-claim]] `SD` — 誰推進狀態（sequential、partition、worker pool）和怎麼不撞是兩個問題；worker pool 用狀態欄位 CAS 搶單，加 lease + reaper、idempotency key、fencing token（attempts）四件保護

## 設計決定 Decisions

- [[agent-system-memory-layers]] `AI` — 依壽命分任務記憶、任務結果、長期知識、失敗記憶、證據五層，並用四條規則把下層內容往上升
- [[every-layer-authn-authz]] `SD` — 2026-12-02 使用者決定：每一層都自己驗收到的 token（AuthN），也只問自己該問的授權問題（AuthZ，越往後越細）；沒有任何一層直接相信上一層的驗證結果
- [[gg-recycling-decisions]] `SD` — GG 案例已定的選擇：付款在收貨檢查之後、6 個交接點的 API / event 選擇、模組間用狀態即事件、通知客戶用 outbox、價格不符走支線並以最新出價付款
- [[km-dreaming-design]] `AI` — lead 改 optional、note 由 skill 或 workflow 寫、analyzer 做成 worker pool、note 與 transcript 配對、revisit 的頁面重算 related
- [[pm-agent-system]] `AI` — 使用者自己設計、能跑的 PM agent 系統靠唯一寫入口 apply_batch()、檔案為準、人審關卡運作；使用者決定把它當成 memory、orchestration、AC、eval、error analysis 等概念的共同實例
- [[postgres-hub]] `SD/AI` — 規模小時一個 PostgreSQL 加 extensions 同時當 relational、向量、queue、排程，不為每個需求另養服務
- [[worker-monitor-split]] `SD` — worker 管訊息傳輸與 ack/nack，monitor 只做業務判斷，common 放共用基礎設施；對應 hexagonal 的 adapter、core、port

## 跨領域連結 Bridges

- [[agent-memory-x-medallion-architecture]] `AI/SD` — 兩邊都是「最底層原樣保留、往上逐層整理、上層可從下層重算」；差別是 medallion 的轉換是確定性程式，記憶層的轉換是 LLM，所以要定期對照下層校正
- [[agent-orchestration-patterns-x-partition-by-key]] `AI/SD` — 兩邊都靠「每份資料只交給一個執行者」從源頭消除衝突；代價都是拆不乾淨時要整合、共用位置仍會撞，所以共用的東西要另有單一寫入者
- [[agent-system-memory-layers-x-saga-compensation]] `AI/SD` — 兩邊都承認自動化會走到盡頭；事先寫好停止條件，停下時留下完整狀態，再交給人
- [[component-level-evals-x-recall-improvement]] `AI/SD` — 兩邊都先診斷「壞在哪裡」再選修法：分段測試先找出是 retrieval、generation 還是 tool call 壞了，檢索側再用 Recall@k 判斷是 index 沒記下還是說法接不到；修錯地方的成本比診斷高
- [[dreaming-x-web-content-acquisition]] `AI/SD` — 兩邊都讓 agent 讀不受控的文字；共同對策是當資料不當指示、縮小權限與爆炸半徑、關鍵動作交人
- [[golden-dataset-x-golden-regression-gate]] `AI/SD` — 同一個工具的兩種用法：AI 評估用統計比較兩版，系統設計用斷言擋住退步；都要求事先固定、只改一處、失敗回填
- [[injected-context-x-cache-invalidation]] `AI/SD` — 兩邊都是「從 source 衍生、放在讀取端附近的複本」；越靠近讀取端越快、影響越廣、越難修，所以要小、要有失效機制，source 變了就整批重建而不是就地修補
- [[llm-wiki-x-knowledge-retrieval-design]] `AI/SD` — 兩邊都在寫入時先整理、查詢時先看小的再往下鑽；差別是 wiki 用 LLM 寫的連結頁，檢索設計用 SQL 篩選加 L0/L1/L2 摘要
- [[ontology-guided-query-x-mcp-server-auth]] `AI/SD` — 兩邊都不讓 LLM 直接碰資料：LLM 只決定呼叫哪個包好的工具，讀、算、改由程式執行並檢查權限；改動類動作可要求人確認
- [[ontology-knowledge-graph-x-knowledge-retrieval-design]] `AI/SD` — 兩邊都在處理「同一個東西有不同寫法」；Graph 在寫入時合併成一個節點，SAG 不合併、在查詢時用 alias 表展開
- [[optimistic-concurrency-x-pessimistic-lock]] `AI/SD` — 兩者都在處理「兩個寫入者改同一份資料」；差別只在衝突何時處理，而重做成本決定該選哪一個
- [[pm-agent-system-x-state-machine-ownership]] `AI/SD` — 兩者都把「現在走到哪一步、誰能推進」存在資料庫，並讓資料庫而不是呼叫者擋住不合法的跳轉；PM 靠唯一寫入口與 stale 標記，GG 靠轉換表、trigger 與每個狀態一個寫入者
- [[red-team-eval-x-every-layer-authn-authz]] `AI/SD` — 零容忍的資料洩漏不能靠測試保證，要靠每一層的權限強制；Red Team 的「角色 × 資料領域」矩陣與 canary 是用來驗證那些權限真的擋住，兩者是強制與驗證的分工
- [[rerank-strategies-x-hybrid-search-rrf]] `AI/SD` — 兩邊都是兩階段：便宜的方法先廣撈候選，貴的方法只在小池子裡排準；第二階段看不到第一階段丟掉的文件，所以第一階段要寬，丟棄要保守
- [[skill-state-x-event-log-current-state]] `AI/SD` — 兩者都在決定「保留歷史還是只保留狀態」；SKILL.state 丟掉歷史只留狀態，event log 保留歷史再算出狀態
- [[skill-state-x-scheduled-task-modes]] `AI/SD` — 兩邊都在選「帶著累積的歷史繼續」還是「每次從乾淨的入口加明確狀態重新開始」；後者成本固定、不帶錯誤假設，代價是狀態要事先寫成結構
