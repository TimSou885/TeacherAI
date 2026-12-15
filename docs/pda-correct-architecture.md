# PDA Issue / Return — 正确架构（现行约定）

> Access 前端 + SQL Server `DB_Facility`  
> 表单：`FrmPDAIssueReturn`（Issue / Return Tab）  
> 本地购物车：`tempCart` + `SessionId`  
> 数据访问：统一 `modData_Sql.ExecStoredProc`

---

## 1. 分层

```text
┌─────────────────────────────────────────────────────────────┐
│ FrmPDAIssueReturn                                           │
│  Tab Issue | Return                                         │
│  扫描 / F2 Confirm / F4 Clear / 子表单 datasheet            │
│  Confirm 成功后 → BindCart（新 SessionId + 重设 RecordSource）│
└──────────────────────────┬──────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────┐
│ modBiz_PdaTran     HandleScan / AttachExchange / Confirm    │
│ modBiz_Season      SessionId（issue + return 各一）         │
│ modBiz_Maintenance （可选）Complete / 建议 TM               │
└──────────────────────────┬──────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────┐
│ modData_Season     tempCart CRUD / CartExchangeExists       │
│ modData_PdaTran    ReturnDeviceOne / IssueDeviceOne         │
│                    ExecCartBySession（两次 SP，不合并参数）   │
│ modData_Sql        OpenConnection + ExecStoredProc          │
│                    （Parameters.Refresh，按名赋值，空→Null）   │
└──────────────────────────┬──────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────┐
│ SQL Server                                                  │
│  facprpo.PDA_usp_ReturnDevice                               │
│  facprpo.PDA_usp_IssueDevice                                │
│  dbo.PDA_Dim_Device_Detail / PDA_Fact_LoanTransaction       │
│  dbo.PDA_Fact_MaintenanceLog（维修，可选）                   │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. SessionId 放哪

| 位置 | |
|------|--|
| **`tempCart.SessionId`** | 唯一持久存放（Access 本地表） |
| `modBiz_Season` 内存 | 当前 issue／return 工单 |
| 表单隐藏 `txtSessionIdIssue`／`Return` | 给子表单筛选 |
| SQL Server 业务表 | **不存** |

F2／F4 成功：`ResetSession` → 新 SessionId → **重绑子表单 RecordSource**（避免 `#Deleted`）。

---

## 3. `tempCart`（本地）

关键栏位（以你设计为准）：

- `CartLineID` PK  
- `SessionId`, `CartType` (`issue`|`return`)  
- `Facilities_Asset_No`, `DeviceID`, `DeviceSN`  
- `TM`, `Shop`, `SiteID`, `DueDate`  
- `ReturnCondition`, `Remark`  
- `Exchanged_Facilities_Asset_No`, `Exchanged_DeviceID`  
- `issuedAt`, `ScannedAt`, `AddedBy`  

- Unique 建议：`(SessionId, Facilities_Asset_No)`  
- 换机空值存 **Null**，不要 `""`  
- 防重复换机：`CartExchangeExists(sessionId, exchangedAssetNo)`（扫 Exchanged 时）

---

## 4. 扫描与换机

```text
Return 未勾 Exchange
  Scan → CartAddLine → 可连续扫 → F2

Return 勾 optIsExchange
  Scan 待还 → CartAddLine（Exchanged 空）→ AwaitingExchangeAsset
  ApplyReturnScanLocks：锁 Scan，焦点 Exchanged No
  Exchanged AfterUpdate → AttachExchange → CartSetExchange
  ClearAwaiting → 开 Scan
  F2（Awaiting 必须已空）
```

- Scan Input / Exchanged No **互斥启用**  
- `cmbScan_Change` 在 waiting 时直接 Exit（勿与 SetFocus 打架）  
- 删等待中的行 → `ClearAwaiting` + `ApplyReturnScanLocks`

---

## 5. Confirm（正确）

```text
Confirm(cartType)
  return 且 Awaiting 非空 → 拒绝
  cart 空 → 拒绝
  Validate cart
  ExecCartBySession
  ResetSession
  ClearAwaiting
```

### `ExecCartBySession` — 两次 SP，禁止参数合并

```text
issue:
  每行 → IssueDeviceOne(...)     ' 一次 ExecStoredProc

return:
  每行 → ReturnDeviceOne(...)    ' 第一次 ExecStoredProc
  若 Exchanged_* 有值
       → IssueDeviceOne(...)     ' 第二次 ExecStoredProc
```

Immediate 调试：一次呼叫不应同时出现 Return 参数 + Issue 参数。

---

## 6. `modData_Sql.ExecStoredProc`（正确约定）

1. `OpenConnection`（与连结表同一库，如 OLE DB / 正确连线字串）  
2. `CommandType = adCmdStoredProc`  
3. **`Parameters.Refresh`**（取服务器真实类型）  
4. 按 **参数名** 赋值（`cmd.Parameters("@AssetTag").Value = ...`）  
5. 空字串／空日期 → **`Null`**（禁止 `""` 进 date）  
6. Refresh 出来但未赋值的 **date** 参数 → 强制 `Null`  
7. `Execute` 后 **`cn.Close`**（错误路径也要关，防锁表）  
8. ParamArray 顺序尽量与 SP `ORDINAL_POSITION` 一致（双保险）

`IssueDeviceOne`／`ReturnDeviceOne` **只**透过 `ExecStoredProc`，参数名与 SSMS 成功的 `EXEC` 一致。

---

## 7. 子表单（正确，避免 `#Deleted`）

```text
AllowAdditions = False
Asset / Exchanged 栏 Locked
ReturnCondition / Remark 可编

Confirm / Clear 成功后：
  txtSessionId* = GetSessionId(...)   ' 已是新 Session
  subform.Form.RecordSource = SELECT ... WHERE SessionId=新值 ...
  不要只对「已 DELETE 的旧结果」Requery
```

---

## 8. 设备状态与维修

| Device.Status | 含义 |
|---------------|------|
| Spare | 可借 |
| In Operation | 借出中 |
| Maintenance | 维修中（不可借） |

Return Condition：

- `normal` → Spare  
- `maintenance` → Maintenance（± 可选 Exchange）  

维修 Log（可选）`PDA_Fact_MaintenanceLog`：

- Open → InProgress → Completed（Device→Spare）／Cancelled  
- `TM_No` 快照 = 修好后建议还给谁  
- 真正「给他」= 再 **Issue** 或 **换回**（还替換 + 发原机）

时间戳：业务用 **`SYSDATETIME()`**（澳门／服务器本地），不用 `SYSUTCDATETIME()`（UTC），除非另存 Utc 栏。

---

## 9. 模块职责一览

| 模块 | 职责 |
|------|------|
| `FrmPDAIssueReturn` | UI、锁格、BindCart、F2／F4 |
| `modBiz_Season` | 双 Session |
| `modBiz_PdaTran` | 扫描规则、换机、Confirm |
| `modData_Season` | tempCart |
| `modData_PdaTran` | 查询 + One SP 包装 + ExecCartBySession |
| `modData_Sql` | 连线 + ExecStoredProc |
| `modUtil_Config` / `Error` | 连线字串、提示 |

---

## 10. F2 成功标准流程（Return）

```text
1. Confirm("return")
2. ExecCart: ReturnDeviceOne [+ IssueDeviceOne if exchange]
3. ResetSession("return") → 新 SessionId，DELETE 旧 cart 行
4. BindReturnCart（新 SessionId + 新 RecordSource）
5. ClearAwaiting / ApplyReturnScanLocks
6. 子表单空白，无 #Deleted
```

---

## 11. 常见错误 ↔ 正确做法

| 错误 | 正确 |
|------|------|
| Return+Issue 参数一次 ExecStoredProc | 两次呼叫 |
| 一律 adVarWChar + `""` | Refresh + Null |
| Confirm 后只 Requery | 新 Session + 重设 RecordSource |
| SessionId 进 SQL 业务表 | 只在 tempCart |
| 空日期写 `""` | `Null` / `ToAccessDate` |
| SYSUTCDATETIME 当柜台时间 | SYSDATETIME |

---

## 12. 相关文档

- `docs/pda-issue-return-vba-architecture.md`
- `docs/pda-return-exchange-complete-vba.md`
- `docs/pda-maintenance-functional-architecture.md`
- `docs/pda-maintenance-log-sql-vba.md`
