# Outlook 信件自動整合 Jira 開單工具：設計計劃（含必填欄位規格）

## 1. 目標與設計原則

### 1.1 目標
- 自動接收 Outlook 信件。
- 依規則擷取信件重點（主旨、內容、寄件者、附件等）。
- 自動建立 Jira Issue（以「新建單」為主，更新流程可後續擴充）。
- 提供可追蹤、可維護、可擴充的架構。

### 1.2 設計原則
- **低耦合**：Outlook 整合、內容解析、Jira 整合分離。
- **可配置**：透過設定檔管理欄位映射與規則，而非硬編碼。
- **可觀測**：完整紀錄處理流程、錯誤、重試與告警。
- **可測試**：核心邏輯可在本地端不連外測試。
- **可替換**：未來可替換 Teams/Slack 來源或其他工單系統目的端。

---

## 2. 建議整體架構

```text
Outlook (Microsoft Graph webhook/polling)
        ↓
Ingestion Service（接收器）
        ↓
Message Queue（事件佇列）
        ↓
Parser & Rule Engine（解析與規則）
        ↓
Jira Adapter（建立 Issue）
        ↓
Audit DB + Logs + Metrics（稽核與可觀測）
```

### 2.1 元件說明
1. **Ingestion Service**
   - 透過 Microsoft Graph API 訂閱新郵件通知（優先 webhook）。
   - 備援模式可採 polling。
   - 職責只負責「取得郵件與投遞事件」，不做重邏輯。

2. **Message Queue**
   - 推薦使用 RabbitMQ / SQS / Azure Service Bus 任一種。
   - 解耦接收與處理，避免 Jira 或解析延遲阻塞收信。

3. **Parser & Rule Engine**
   - 解析郵件格式（純文字/HTML）。
   - 擷取欄位（店家代碼、緊急程度、問題類型、寄件者來源）。
   - 規則由 YAML/JSON 設定，便於維護。

4. **Jira Adapter**
   - 封裝 Jira API 互動，提供：
     - `create_issue(payload)`
     - `validate_options(field, value)`
   - 加入 idempotency（避免重複建立）。

5. **Audit & Observability**
   - Audit DB 紀錄每封郵件處理狀態（成功/失敗/重試次數）。
   - 指標：處理延遲、成功率、重試率。
   - 告警：連續失敗、Jira API 錯誤率升高。

---

## 3. Jira 必要欄位映射規格（本案核心）

> 以下為目前已確認規則，工具需完全遵守。

### 3.1 固定值與選單欄位
1. **Project**（下拉）
   - 固定選擇：`GAMA TSE(TSE)`

2. **Issue Type**（下拉）
   - 依內容判斷：
     - 現場問題 → `BUG`
     - 現場需求 → `New Feature`
     - 現場活動 → `Promotion`

3. **Priority**（下拉）
   - 依信件內容判斷緊急程度：`Higest` / `High` / `Medium` / `Low` / `Lowest`

4. **Region**（下拉）
   - 依店家區域判斷：
     - 國內：`CT`
     - 國外：`PHI` / `POIPET` / `Other`

5. **Section**（下拉）
   - 填入店家代碼（例：`AA`），由信件內容判斷。

6. **定期追蹤頻率**（checkbox）
   - 固定勾選：`每周`

7. **Epic Link**（下拉）
   - 無用欄位，忽略不填。

8. **Assignee**（下拉）
   - 固定指派：`黃群哲`

### 3.2 Summary 生成規則
- 格式：`<SitePrefix>-<Section>-<YYYYMMDD>-<EmailTitle>`
- 範例：`CT-AA-20260302-GI異常`

欄位定義：
- `SitePrefix`：
  - 預設 `CT`（國內店家統稱）
  - 若寄件者帳號來自 PGI，改為 `PGI`
- `Section`：店家代碼（如 `AA`）
- `YYYYMMDD`：開單日期（系統執行日）
- `EmailTitle`：信件主旨（必要時去除無意義前綴）

### 3.3 Labels 規則
- 至少填入兩個資訊：
  1) 地區標籤：`CT` / `PHI` / `POIPET` / `Other`
  2) 系統版本標籤：需人工判斷，或後續串接 Google Sheet 共用表單
- 若 `Issue Type = Promotion`，需額外加上：`Promotion活動`

### 3.4 日期欄位規則
- **Start date**：開單日期（同 Summary 日期）。
- **End date**：`Start date + 7 天`。

### 3.5 Description 格式（Text 模式）
- Jira Description 需切到 `Text` 模式。
- 以下模板固定輸出，並將對應資訊填入：

```text
{panel:title=Site：|borderStyle=solid|borderColor=#cccccc|titleBGColor=#e8f1ff}
<填入 Site/店家資訊>
{panel}
{panel:title=Time：|borderStyle=solid|borderColor=#cccccc|titleBGColor=#e8f1ff}
<填入發生時間>
{panel}
{panel:title=Sender：|borderStyle=solid|borderColor=#cccccc|titleBGColor=#e8f1ff}
<填入寄件者>
{panel}
{panel:title=Task / New Feature：|borderStyle=solid|borderColor=#cccccc|titleBGColor=#e8f1ff}
ECR版本：
玩家資訊：
機台資訊：
機台種類：
遊戲種類：
發生問題模組：
彩金模式：
問題描述與觸發行為：

現場已處理動作：

緊急程度：
{panel}
{panel:title=Email Title：|borderStyle=solid|borderColor=#cccccc|titleBGColor=#e8f1ff}
<填入信件主旨>
{panel}
{panel:title=Ragic Title：|borderStyle=solid|borderColor=#cccccc|titleBGColor=#e8f1ff}
<若無可留空>
{panel}
```

---

## 4. 建議實作方式（可維護）

### 4.1 技術棧
- 語言：**Python**
- Web：**FastAPI**（webhook + health check）
- 背景任務：**Celery + Redis**（或雲端 queue）
- 設定：`pydantic-settings` + `.env` + `mappings.yaml`
- 測試：`pytest` + Outlook/Jira API mock

### 4.2 專案目錄（建議）
```text
app/
  ingestion/
    outlook_client.py
    webhook_handler.py
  parser/
    email_parser.py
    rule_engine.py
    label_resolver.py
  jira/
    jira_client.py
    issue_mapper.py
    description_builder.py
  workflow/
    processor.py
  config/
    settings.py
    mappings.yaml
tests/
  unit/
  integration/
```

### 4.3 設定檔範例（mappings.yaml）
```yaml
jira:
  project: "GAMA TSE(TSE)"
  assignee: "黃群哲"
  weekly_tracking: "每周"
  ignore_fields:
    - "Epic Link"

issue_type_rules:
  - keyword: ["異常", "錯誤", "bug", "故障"]
    value: "BUG"
  - keyword: ["需求", "新增", "優化"]
    value: "New Feature"
  - keyword: ["活動", "promotion"]
    value: "Promotion"

priority_rules:
  - keyword: ["緊急", "無法營運", "urgent"]
    value: "Higest"
  - keyword: ["高", "high"]
    value: "High"
  - keyword: ["中", "medium"]
    value: "Medium"
  - keyword: ["低", "low"]
    value: "Low"
  - keyword: ["可排程", "lowest"]
    value: "Lowest"
```

---

## 5. 核心流程（落地版）

1. 收到 Outlook 新郵件事件。
2. 擷取寄件者、主旨、內文、附件。
3. 解析店家代碼（Section）、區域（Region）、問題類型（Issue Type）、緊急程度（Priority）。
4. 產生 Summary：`SitePrefix-Section-YYYYMMDD-EmailTitle`。
5. 組裝 Labels（地區 + 版本；Promotion 再加 `Promotion活動`）。
6. 產生 Description（固定 Text 模板）。
7. 呼叫 Jira API 建單。
8. 成功則寫入 audit；失敗則重試並告警。

---

## 6. 維運與擴充策略

### 6.1 維護便利性
- 所有欄位映射與關鍵字規則由 `mappings.yaml` 管理。
- `description_builder.py` 專責模板，避免散落在程式各處。
- 欄位驗證（下拉合法值）在 `jira_client.py` 先行檢查。

### 6.2 後續優化
- 串接 Google Sheet（版本資訊）自動補 Labels 第 2 項。
- 增加 NLP 分類模型提升 Issue Type / Priority 判斷準確率。
- 提供人工覆核 UI（只在信心度低時介入）。

### 6.3 安全與權限
- Outlook/Jira 皆採最小權限憑證。
- Token 放 Secret Manager。
- 信件內敏感資訊進行日志脫敏。

---

## 7. 分階段落地路線圖

### Phase 1（1~2 週）
- 先實作固定 Project + Assignee + Description 模板 + Summary 規則。
- 完成 BUG/New Feature/Promotion 三分類。
- 完成 Start/End date 自動計算。

### Phase 2（2 週）
- 增加 Labels（地區 + 版本）處理。
- 串接 Google Sheet 版本對照（可選）。
- 加入監控、重試、告警。

### Phase 3（2~4 週）
- 強化文本解析與信心度分數。
- 加入低信心人工覆核流程。

---

## 8. 立即下一步
1. 先確認 Jira 欄位 API 名稱（含自定義欄位 ID）。
2. 收集 30~50 封歷史信件建立規則測試集。
3. 先做 PoC：單一信箱 → Jira 建單全欄位成功。
4. 驗證 1 週後再擴大到完整信箱範圍。

---

## 9. 如何部署工具（Deployment Runbook）

以下以 **Docker Compose（單機/測試）** 與 **Kubernetes（正式環境）** 兩種方式說明。

### 9.1 部署前準備
1. **Outlook / Microsoft Graph**
   - 建立 Azure App Registration。
   - 取得 `TENANT_ID`、`CLIENT_ID`、`CLIENT_SECRET`。
   - 指定 webhook callback URL（正式站 HTTPS）。
   - 權限建議：`Mail.Read`、`MailboxSettings.Read`（依需求最小化）。

2. **Jira**
   - 建立 API Token（或 OAuth）。
   - 取得 `JIRA_BASE_URL`、`JIRA_USER_EMAIL`、`JIRA_API_TOKEN`。
   - 先確認自定義欄位 ID（如 Region、Section、定期追蹤頻率）。

3. **基礎設施**
   - Redis / Queue 服務。
   - Audit DB（PostgreSQL 可選）。
   - Log 與監控（至少要有應用 log + 告警）。

### 9.2 Docker Compose（PoC 最快上線）

#### (A) 建立 `.env`
```env
APP_ENV=prod
APP_PORT=8080
TIMEZONE=Asia/Taipei

GRAPH_TENANT_ID=xxx
GRAPH_CLIENT_ID=xxx
GRAPH_CLIENT_SECRET=xxx
GRAPH_SUBSCRIPTION_RESOURCE=/users/<mailbox>/mailFolders('Inbox')/messages
GRAPH_WEBHOOK_URL=https://your-domain/webhook/outlook

JIRA_BASE_URL=https://your-company.atlassian.net
JIRA_USER_EMAIL=xxx@company.com
JIRA_API_TOKEN=xxx
JIRA_PROJECT_KEY=TSE
JIRA_ASSIGNEE=黃群哲

REDIS_URL=redis://redis:6379/0
AUDIT_DB_URL=postgresql://user:pass@db:5432/outlook_jira

MAPPINGS_FILE=app/config/mappings.yaml
```

#### (B) 建立 `docker-compose.yml`（範例）
```yaml
version: '3.9'
services:
  api:
    image: your-registry/outlook-jira:latest
    env_file: .env
    ports:
      - "8080:8080"
    depends_on:
      - redis
      - db

  worker:
    image: your-registry/outlook-jira:latest
    env_file: .env
    command: ["celery", "-A", "app.workflow.processor", "worker", "-l", "INFO"]
    depends_on:
      - redis
      - db

  redis:
    image: redis:7

  db:
    image: postgres:15
    environment:
      POSTGRES_DB: outlook_jira
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
```

#### (C) 啟動與驗證
1. 啟動：`docker compose up -d`
2. 健康檢查：`GET /health`
3. 訂閱檢查：確認 Graph subscription 成功建立/續期。
4. 寄一封測試信件，確認 Jira 建單與欄位映射正確。

### 9.3 Kubernetes（正式環境）
- 建議切分為：
  - `deployment/api`（webhook 接收）
  - `deployment/worker`（解析 + 建單）
  - `cronjob/subscription-renew`（Graph 訂閱續期）
- Secret 放 K8s Secret（或 External Secrets + Vault）。
- `mappings.yaml` 放 ConfigMap，更新後 rolling restart。
- 配置 HPA：依 queue lag / CPU 伸縮 worker。

### 9.4 CI/CD 建議
1. PR 時：lint + unit tests + build image。
2. merge main 後：推 image 到 registry。
3. CD：
   - staging 自動部署 + smoke test（寄測試信 -> Jira 建單）。
   - production 人工批准後部署。

---

## 10. 相關設定與維運重點

### 10.1 必要設定清單（最小可運行）
- `GRAPH_TENANT_ID` / `GRAPH_CLIENT_ID` / `GRAPH_CLIENT_SECRET`
- `GRAPH_WEBHOOK_URL`
- `JIRA_BASE_URL` / `JIRA_USER_EMAIL` / `JIRA_API_TOKEN`
- `JIRA_PROJECT_KEY`
- `REDIS_URL`
- `MAPPINGS_FILE`

### 10.2 `mappings.yaml` 建議補充欄位
```yaml
region_rules:
  - keyword: ["國內", "台灣", "CT"]
    value: "CT"
  - keyword: ["PHI"]
    value: "PHI"
  - keyword: ["POIPET"]
    value: "POIPET"
  - keyword: ["海外", "other"]
    value: "Other"

section_rules:
  - regex: "\\b([A-Z]{2})\\b"   # 例如抓 AA

site_prefix_rules:
  - sender_domain: "pgi"
    value: "PGI"
  - default: "CT"

date_rules:
  timezone: "Asia/Taipei"
  end_date_offset_days: 7
```

### 10.3 啟用與維護 SOP
1. **首次上線**
   - 先用 1 個信箱、1 個 Jira Project 驗證。
   - 先開啟「只記錄不建單（dry-run）」1~2 天比對結果。
   - 確認準確率後切換正式建單。

2. **日常維護**
   - 每週檢查失敗案件與錯誤分類。
   - 每月更新 `mappings.yaml`（新關鍵字、新店家代碼）。
   - 監控 Graph 訂閱有效期，避免 webhook 中斷。

3. **異常排查順序**
   - 先看 webhook 是否有收到事件。
   - 再看 queue 是否堆積。
   - 再看 Jira API 回應（欄位值是否合法）。
   - 最後看 mapping 規則是否漏判（Priority / IssueType / Section）。

### 10.4 建議告警門檻
- 5 分鐘內建單失敗率 > 10%。
- queue lag 持續 > 100 筆超過 10 分鐘。
- Graph subscription 24 小時內到期未續期。
- Jira API 4xx/5xx 錯誤率異常升高。
