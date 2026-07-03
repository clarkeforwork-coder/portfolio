# Build Roadmap（精簡版）

> 目標：3-6 個月內有一套「少而精」、可以直接拿進面試的 portfolio。
> 完整的 repo 清單（100+ 個）保留在 [`repo-map.md`](repo-map.md) 作為長期選單，
> 本 roadmap 只列真正要動工的項目。

## 核心原則

1. **不到動工那一刻，不建 repo。** 空殼 repo 是扣分項。
2. **寧可 6 個高品質，不要 60 個半成品。**
3. 每個 repo 都必須達到下方的 Definition of Done 才算完成、才能被 pin 或寫進 profile README。

## Definition of Done（各類型完成標準）

| 類型 | 最低標準 |
|---|---|
| Profile README | 定位清楚、無失效連結、只列「已存在且完成」的專案 |
| `sample-` | 一個指令可跑起來（`docker compose up` 或 `./gradlew bootRun`）、README 說明它示範什麼、關鍵程式碼有註解 |
| `template-` | 設為 GitHub Template Repository、有測試、有 CI（GitHub Actions）、README 含架構圖與使用方式 |
| `project-` | 可部署、有測試與 CI/CD、README 含架構圖 + 設計決策說明、有 Demo 方式（截圖 / 影片 / live URL） |
| `knowledge-` | 有目錄結構、至少 5 篇有實質內容的筆記（非空標題） |
| Infra（如 `terraform-gcp`） | module 可 `terraform plan` 通過、README 說明用途與變數 |

## Phase 1: GitHub Identity ✅ 進行中

> 注意：同名 repo `clarkeforwork-coder/clarkeforwork-coder` 已有現成的 profile 頁面，
> **不要動它**。Portfolio 入口做成獨立的 `portfolio` repo。

- [ ] 建立獨立 repo `portfolio`（portfolio 總入口 / repo 導覽）
- [ ] README 只放：定位、About Me、Repository Guide、Current Focus、聯絡方式
      —— **Featured Projects 先不放**，等 Phase 4 有真專案再加
- [ ] 在同名 repo 的現有頁面加一個連到 `portfolio` 的連結
- [ ] 補上 LinkedIn / Blog 連結（若有）

## Phase 2: Java 教育訓練軌道 ⭐ 優先

> 背景：正在準備公司的 Java 教育訓練（涵蓋 Java 語言核心、Spring Boot、
> 架構與設計、工程實務）。教材與 portfolio 互相餵養：
> 每備一堂課，講義沉澱成 knowledge 筆記、課堂程式碼沉澱成 sample repo。
>
> ⚠️ 公開前必須去除公司內部資訊（系統名稱、內部規範、業務案例），
> 只發布通用化的版本。

- [ ] `knowledge-java` — 訓練講義的通用公開版
      - 先建 Java 語言核心 + 工程實務兩個主題的目錄
      - Spring Boot / 架構筆記先併入，內容多了再拆 `knowledge-spring`
- [ ] `template-clean-architecture` — 架構課程的主軸教材，同時是招牌模板
      - 課堂上直接用它示範分層與 DDD，一份心力兩份產出
      - 完成後 pin 到 profile
- [ ] 課程配套 samples — **照課綱進度建，教到才建**
      - 候選：`sample-jpa`、`sample-jwt`、`sample-testing`（工程實務）
      - 每個都要達到 sample 的 Definition of Done 才公開

## Phase 3: 代表性 Samples（各領域挑一個就好）

- [ ] `sample-kafka` — 後端 / 訊息代表作
- [ ] `sample-rag` — AI 工程代表作
- 其他 sample **做了再列**，不預先排程

## Phase 4: 主力專案（做深做完整）

- [ ] `project-ai-platform` — 唯一的主力 project，整合 Phase 2/3 的成果
      - 用 `template-clean-architecture` 起手，展示模板的實際價值
      - 完成後更新 profile README 的 Featured Projects

## Phase 5: 深度與廣度補強

- [ ] `knowledge-system-design` — 展現系統設計思考深度
- [ ] `terraform-gcp` — 展現 IaC / Cloud 能力
- [ ] Pin 6 個 repo：portfolio、template-clean-architecture、knowledge-java、
      sample-rag、project-ai-platform、knowledge-system-design

## 之後呢？

Phase 5 完成後，再回 [`repo-map.md`](repo-map.md) 挑下一批。
挑選標準：**「這個 repo 能不能在面試中講出一個故事？」** 不能的就不做。
