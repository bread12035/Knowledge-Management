---
id: gateway-authn-service-authz
title: Gateway 入口驗證與白名單（AuthN at gateway）
type: pattern
summary: 所有來源經單一 Gateway 入口，驗證規則與白名單寫死、不信任自稱來源；2026-12-02 起後面每一層也要自己驗，不再只靠 Gateway
domains: [system-design]
sources: [raw/system-design/trino-gateway-oidc-watermark-pattern.md#為什麼採用這些技術, raw/system-design/pagerduty-escalation-chatops-runbook-pattern.md#Why, raw/system-design/webhook-idempotent-worker-outbox-pattern.md#Why, raw/system-design/onprem-to-gcp-traffic-flow-dns-proxy-gateway-mesh-pattern.md#設計原因, raw/system-design/mcp-authn-architecture-and-server-build-pattern.md#4, raw/system-design/bff-keycloak-authn-trust-links-pattern.md#7, raw/system-design/authn-authz-every-layer-verifies-decision.md#2]
evidence: [使用者決定, 討論結論]
related: [reliable-event-processing, worker-monitor-split, earnings-gcp-onprem-handover, identity-and-access, bff-token-handler, mcp-server-auth, every-layer-authn-authz]
status: active
created: 2026-11-18
last_dreamed: 2026-12-06
review_count: 0
next_review: 2026-12-13
---
# Gateway 認證、服務授權（AuthN at gateway, AuthZ in service）

> Authentication 集中在單一入口的 Gateway，白名單寫死不信任自稱來源；後端服務只做 Authorization

## 重點
- Chat-service：Client 從 Keycloak 拿 JWT，API Gateway（FastAPI）驗簽與 issuer {使用者決定}。原本的「後端只做 Authorization」已被 2026-12-02 的決定取代：後端也要驗自己收到的 token（[[every-layer-authn-authz]]）{使用者決定}
- Realm URL 與演算法白名單寫死在 Gateway，不信任 client 傳來的值，防 JWT algorithm confusion 與 issuer 偽造 {使用者決定}
- 每個下游各自驗證除了重複，還容易出現「相信呼叫方宣稱的來源」的漏洞 {討論結論}
- 已取代：「驗證收斂到 Gateway 後，worker 與 monitor 可假設身份為真，不必每層重驗」（webhook 原文，2026-11-18）不再成立；現行決定是每一層都驗、沒有任何一層直接相信上一層 {使用者決定}
- Log 系統的 PowerBI、自建 App、Claude（MCP）都經同一個 stateless Gateway 查 Trino；PowerBI 不可直接下 SQL {使用者決定}

## 細節
- 併發 < 3、每 3 小時更新，Gateway 不需要狀態層或快取，有狀態中間層是過度設計 {使用者決定}
- Webhook：Stripe 帶簽章、GitHub 帶 `X-Hub-Signature`；Web 層只驗簽、丟 queue、立刻回應 {討論結論}
- 單一出入口：企業出口 reverse proxy、GCP 入口 GKE Gateway、跨邊界的 Adapter，都是為了集中管控與稽核 {討論結論}
- Lyft trino-gateway：多個 Trino 前放 stateless gateway，負責路由、限流、集中驗證 {討論結論}

## 在設計中怎麼用
- 什麼情況用：有多種來源（Slack、webhook、App、BI、agent）呼叫同一組服務。
- 怎麼用：一個入口驗身份（簽章、issuer、演算法白名單寫死）並做粗粒度 scope 檢查 → 後面每一層再驗自己收到的 token、做自己那一層的授權（[[every-layer-authn-authz]]）。
- 代價：Gateway 是單點，要做高可用；Gateway 保持 deep module，只轉發與驗證，不扛快取等額外職責。

## 未解與衝突
- 已解決（2026-12-02）：原本的 CONFLICT（集中驗證 vs 每層都驗）由使用者決定採用每層都驗，見 [[every-layer-authn-authz]]。

## 相關
- [[reliable-event-processing]]：事件進來的第一層
- [[worker-monitor-split]]：驗證之後的分層
- [[earnings-gcp-onprem-handover]]：單一出入口的實例
- [[identity-and-access]]：身分與授權的主題總覽
- [[bff-token-handler]]、[[mcp-server-auth]]：Web 與 MCP 的分段驗證
- [[every-layer-authn-authz]]：取代「後面不必重驗」的現行決定
