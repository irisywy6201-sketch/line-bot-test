# 晶圓製造 BOM 產品管理（Wafer BOM）

晶圓製造的多階 BOM 管理系統 UI prototype，用 **Puck Studio**（Ant Design 元件）建立。
範圍涵蓋：BOM 表頭維護、多階結構展開與反查、版次管理、替代料、料號主檔，以及已發行 BOM 的工程變更（ECN）流程。

> 產品、料號、供應商、人名與數字皆為虛構，僅供展示。

| 項目 | 值 |
|---|---|
| Puck Studio 專案 ID | `2cdc3214d5` |
| 應用名稱 | Wafer BOM |
| 主題 | 企業深藍 `navy`（主色 `#1d39c4`、modern 風格、深色側欄、圓角 4） |
| 版面 | 左側選單（side） |
| 設計檢查 | `review_project`：0 錯誤、0 警告、0 建議（2026-12-10） |

---

## 快速開始

Puck Studio 需在本機執行（預設 `http://localhost:5173`）。

| 頁面 | 預覽 | 編輯 |
|---|---|---|
| BOM 總覽 | [preview](http://localhost:5173/p/2cdc3214d5/ac01106f3a) | [edit](http://localhost:5173/p/2cdc3214d5/ac01106f3a/edit) |
| BOM 清單 | [preview](http://localhost:5173/p/2cdc3214d5/aeb87fc7bb) | [edit](http://localhost:5173/p/2cdc3214d5/aeb87fc7bb/edit) |
| BOM Explorer | [preview](http://localhost:5173/p/2cdc3214d5/f6f7ae5fcf?id=BOM-N7-A1024) | [edit](http://localhost:5173/p/2cdc3214d5/f6f7ae5fcf/edit) |
| BOM 編輯 | [preview](http://localhost:5173/p/2cdc3214d5/d5ec45e1a2) | [edit](http://localhost:5173/p/2cdc3214d5/d5ec45e1a2/edit) |
| 料號主檔 | [preview](http://localhost:5173/p/2cdc3214d5/89da1e5932) | [edit](http://localhost:5173/p/2cdc3214d5/89da1e5932/edit) |
| 工程變更 ECN | [preview](http://localhost:5173/p/2cdc3214d5/81233dcfba) | [edit](http://localhost:5173/p/2cdc3214d5/81233dcfba/edit) |

在預覽畫面右下角點「規格」可看到每個元件的規格註記（specNote）。

---

## 頁面地圖與導覽

```
側邊選單
├─ BOM 總覽 ─────────── 「開啟 BOM Explorer」→ BOM Explorer
│                        最近 ECN 列／「查看全部」→ 工程變更 ECN
├─ BOM 清單 ─────────── 點列 → BOM Explorer（?id=bomNo）
│                        「新增 BOM」→ BOM 編輯
├─ BOM Explorer ─────── ← 返回 BOM 清單
│                        「建立 ECN」→ 工程變更 ECN
│                        子件料號 → 料號主檔；反查 BOM 編號 → 切換 BOM
├─ 料號主檔
└─ 工程變更 ECN

不在選單
└─ BOM 編輯 ─────────── 「取消」/ ← 返回 BOM 清單
                         送審完成 → BOM Explorer
```

| 頁面 | route（程式碼匯出用） | 用途 | 主要元件 |
|---|---|---|---|
| BOM 總覽 | `dashboard` | 登入首頁，BOM 健康度與待辦 | 4 個 KPI、各節點 BOM 數長條圖、最近 ECN |
| BOM 清單 | `boms` | 查詢所有 EBOM / MBOM 表頭 | 篩選列、BOM 表格（分頁、批次）、Excel 匯入彈窗 |
| BOM Explorer | `boms/explorer` | 單一 BOM 的多階結構檢視 | 表頭摘要、多階結構樹、子件明細 / Where-used / 版次歷程 / 替代料 頁籤、版次比較抽屜、匯出彈窗 |
| BOM 編輯 | `boms/edit` | 新增或編輯「草稿」BOM | 表頭表單、子件表格、新增子件彈窗、儲存草稿結果、送審彈窗 |
| 料號主檔 | `materials` | BOM 可引用的物料 | 料號表格（類別 / 狀態篩選）、新增料號抽屜 |
| 工程變更 ECN | `ecns` | 已發行 BOM 的變更申請與核准 | 3 個 KPI、ECN 表格、建立 ECN 抽屜（含影響分析） |

---

## 領域模型

### BOM 階層

```
FG   封裝成品（例：AX1024 CoWoS）
└─ KGD  測試後晶粒
   └─ WFR  成品晶圓（300mm / 200mm）
      ├─ FEOL 前段製程 ── 矽晶圓、FEOL 光罩組、光阻、特殊氣體
      ├─ MOL  中段接觸層 ── 鎢靶材 …
      └─ BEOL 後段金屬層 ── 金屬層光罩、銅靶材、CMP slurry、化學品
├─ SUB  中介層 Interposer
├─ HBM  記憶體堆疊
└─ PKG  封裝基板
```

- **EBOM**（工程 BOM）：研發定義，編號結尾加 `E`。
- **MBOM**（製造 BOM）：含製程站別與良率損耗，用於工單。
- **單位用量**一律以「每 1 片成品晶圓」為基準，小數點後 4 位。
  實際需求 = 單位用量 × (1 + 損耗率)。

### 資料模型（Puck Studio entities）

表格、Descriptions、表單都直接綁定以下 entity。第一個欄位是記錄 ID，用在 `?id=` 連結。

**`Bom` BOM**

| 欄位 | 標籤 | 型別 | 必填 |
|---|---|---|---|
| `bomNo` | BOM 編號 | link | ✔ |
| `product` | 產品 | twoline（名稱｜規格） | ✔ |
| `techNode` | 製程節點 | text（N5 / N7 / N16 / N28 / N40） | ✔ |
| `bomType` | BOM 類型 | status：EBOM、MBOM | ✔ |
| `revision` | 版次 | text（A→B…Z→AA） | ✔ |
| `levels` | 階層數 | number（後端計算） | |
| `items` | 子件數 | number（後端計算） | |
| `status` | 狀態 | status：草稿、審核中、已發行、已停用 | ✔ |
| `owner` | 負責人 | user | |
| `effectiveDate` | 生效日 | date | |

**`Material` 料號**

| 欄位 | 標籤 | 型別 | 必填 |
|---|---|---|---|
| `partNo` | 料號 | link（`{類別碼}-{規格}-{序號}`） | ✔ |
| `name` | 品名 | twoline | ✔ |
| `category` | 物料類別 | status：晶圓/基板、光罩、光阻、化學品、特殊氣體、靶材 | ✔ |
| `uom` | 單位 | text | ✔ |
| `supplier` | 主要供應商 | text | |
| `leadTime` | 前置天數 | number（1–365） | |
| `status` | 狀態 | status：啟用、待認證、停用 | ✔ |

**`Ecn` 工程變更**

| 欄位 | 標籤 | 型別 | 必填 |
|---|---|---|---|
| `ecnNo` | ECN 編號 | link | ✔ |
| `title` | 變更主旨 | text | ✔ |
| `bomNo` | 影響 BOM | text（僅限已發行 BOM） | ✔ |
| `changeType` | 變更類型 | status：替代料、用量調整、新增子件、移除子件 | ✔ |
| `status` | 狀態 | status：草稿、審核中、已核准、已退回 | ✔ |
| `requester` | 申請人 | user（預設登入者，唯讀） | ✔ |
| `requestDate` | 申請日 | date | |

### 狀態顏色

| 狀態 | 顏色 |
|---|---|
| 已發行／已核准／啟用 | success（綠） |
| 審核中 | processing（藍） |
| 草稿／待認證 | warning（橘） |
| 已退回 | error（紅） |
| 已停用／停用 | default（灰） |

---

## 核心業務規則

**BOM 生命週期**

```
草稿 ──送審──▶ 審核中 ──核准──▶ 已發行 ──停用──▶ 已停用
  ▲              │
  └────退回──────┘
已發行 ──(ECN 核准)──▶ 產生新版次並發行，舊版保留為歷史
```

1. **只有「草稿」可直接編輯。** 已發行 BOM 的任何變更都必須建立 ECN。
2. **ECN 核准後系統自動**建立新版次 BOM、發行、把舊版標為歷史，並通知生管與採購。
3. **送審檢核**：表頭必填、至少 1 筆子件、子件料號必須是「啟用」或「待認證」、用量 > 0、替代料比例合計 = 100%。檢核沒過時捲動到第一個錯誤欄位。
4. **核准流程**：PE 主管 → 品保 → 生管（生管只審 MBOM）。審核人不能是自己。
5. **待認證料號**不能用在量產工單（發工時由 MES 檢查），也不參與 MRP 分配。
6. **替代料**：同一組（含主料）的使用比例合計必須 = 100%，否則後端拒絕儲存。
7. **停用 BOM**：若有在製 Lot 引用就禁止停用；停用前需二次確認。
8. **停用料號**：若有已發行 BOM 引用就禁止停用，須先用 ECN 替換。
9. **ECN 生效日**不得早於今天 + 3 天；變更原因至少 20 字；替代料類型的 ECN 必須附認證報告。
10. **循環引用**由後端阻擋。

---

## 權限

| 權限 | 可做的事 |
|---|---|
| `BOM_VIEW` | 檢視所有頁面 |
| `BOM_EDIT` | 新增 / 編輯草稿 BOM、匯入 Excel |
| `BOM_ADMIN` | 停用 BOM、還原停用 |
| `BOM_APPROVE` | 被選為 BOM 審核人 |
| `MATERIAL_EDIT` | 新增 / 停用料號 |
| `ECN_CREATE` | 建立 ECN |
| `ECN_APPROVE` | 核准 / 退回 ECN（不能審自己的） |
| `PROCUREMENT_VIEW` | 匯出時包含供應商欄位 |

沒有權限的按鈕直接隱藏，不用 disabled。例外是「編輯已發行 BOM」：按鈕顯示為 disabled，並提示要走 ECN。

---

## API 一覽（規格註記中定義）

| Method | Endpoint | 用途 |
|---|---|---|
| GET | `/api/dashboard/bom-summary` | 總覽數據（每 5 分鐘刷新） |
| GET | `/api/boms?keyword=&techNode=&bomType=&status=&page=&size=` | BOM 清單（伺服器端分頁，預設 20 筆） |
| POST | `/api/boms` | 新增 BOM（草稿） |
| PUT | `/api/boms/{bomNo}` | 儲存草稿 |
| PATCH | `/api/boms/{bomNo}` | 停用 |
| POST | `/api/boms/{bomNo}/submit` | 送審 |
| POST | `/api/boms/import` | Excel 匯入（.xlsx、≤ 5MB、≤ 2,000 列） |
| GET | `/api/boms/{bomNo}` | BOM 表頭 |
| GET | `/api/boms/{bomNo}/tree?depth=all` | 多階展開（> 500 節點改為逐階 lazy load） |
| GET | `/api/boms/{bomNo}/nodes/{nodeId}/children` | 下一階子件 |
| GET | `/api/boms/{bomNo}/revisions` | 版次歷程 |
| GET | `/api/boms/{bomNo}/diff?from=&to=` | 版次比較 |
| GET | `/api/materials?keyword=&category=&status=&page=&size=` | 料號清單 |
| POST | `/api/materials` | 新增料號（狀態固定為待認證） |
| PATCH | `/api/materials/{partNo}` | 停用料號 |
| GET | `/api/materials/{partNo}/where-used?includeDraft=true` | 反查 |
| GET | `/api/ecns` / POST `/api/ecns` | ECN 清單 / 建立 |
| GET | `/api/ecns/summary` | ECN KPI |
| GET | `/api/ecns/impact` | ECN 影響分析（BOM 數、在製 Lot 數） |
| GET | `/api/tech-nodes`、`/api/products` | 下拉選單來源 |

所有停用、匯出動作都要寫入稽核紀錄。

---

## 規格註記慣例

- **每個元件**都有 `specNote`，寫給工程師看：業務規則、資料來源、權限、驗證規則、空狀態。
- **頁面層級**的規則寫在 `root.props.specNote`（權限、API、URL 參數）。
- 業務規則只寫在 specNote，不放在畫面文字上。

### Prototype 的限制

- 表格列操作（停用、刪除、核准…）在 Puck Studio 裡**無法開啟彈窗**。這些確認框的樣子（標題、內文、按鈕顏色）寫在該表格的 specNote，實作時用 `Modal.confirm`（danger 樣式）。
- 「儲存草稿」在 prototype 中用結果彈窗表示，正式實作改為 toast。
- 樹狀結構選取、頁籤資料聯動、篩選即時查詢等互動都只用靜態示意，行為以 specNote 為準。

---

## 維護方式

透過 Puck Studio 的 MCP 工具或網頁編輯器修改：

| 需求 | 工具 |
|---|---|
| 新增 / 調整元件 | `insert_component`、`update_component`、`remove_component` |
| 整頁替換 | `update_page`（帶入 `baseVersion`） |
| 修改選單、主題 | `update_project_shell`（主題請用 `themePreset: navy`） |
| 修改欄位或假資料 | `set_entity`（`Bom`、`Material`、`Ecn`） |
| 版本回溯 / 比較 | `list_versions`、`diff_versions`、`restore_version` |
| 變更紀錄 | `project_changelog` |
| 匯出完整規格 JSON | `export_project` |

**修改後請一定要跑 `review_project`**，修掉錯誤和警告後再交付。
