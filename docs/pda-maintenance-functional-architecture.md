# PDA 维修功能架构（Maintenance）

> 设施管理部 PDA：归还进维修 → 修好 → 把机还给谁／是否换回。  
> 对齐现有 `FrmPDAIssueReturn`、`tempCart`、`facprpo.PDA_usp_ReturnDevice` / `IssueDevice`。

---

## 1. 目标

| 目标 | 说明 |
|------|------|
| 送修入库 | Return Condition = Maintenance → Device = `Maintenance`，Loan 结案 |
| 可选换机 | 对方仍需用机时 IsExchange → 发 Spare 替換机 |
| 知道还给谁 | 有换机：看替換机持有人；无换机：末笔 Loan／Maintenance Log 快照 |
| 修好出库 | Maintenance → Spare；可选一键 Issue 给建议对象或换回 |

---

## 2. 功能总览

```text
┌─────────────────────────────────────────────────────────────┐
│ 柜台操作（Access）                                            │
│  FrmPDAIssueReturn  Return / Issue                          │
│  FrmMaintenance（建议新）待修清单 / 完成维修 / 发给建议对象      │
│  FrmPDASwap（可选）换回                                       │
└──────────────────────────┬──────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────┐
│ VBA                                                          │
│  modBiz_PdaTran   Return/Issue/Exchange Confirm             │
│  modBiz_Maintenance  完成维修、建议对象、触发 Issue/换回        │
│  modData_* + modData_Sql  SP / 连结表查询                     │
└──────────────────────────┬──────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────┐
│ SQL Server DB_Facility                                       │
│  PDA_Dim_Device_Detail     Status: Spare|In Operation|Maintenance │
│  PDA_Fact_LoanTransaction  借还（含已结案历史）                 │
│  PDA_Fact_MaintenanceLog   送修快照 + 进度（建议）               │
│  LoanSwap（可选）           换机配对 active                     │
│  SP: ReturnDevice / IssueDevice / CompleteMaintenance        │
│      SwapBack（可选）                                          │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. 状态机（设备）

```text
Spare ──Issue──► In Operation
                      │
         Return Normal│              Return Maintenance
                      ▼                      │
                    Spare ◄──Complete── Maintenance
                      ▲                      │
                      └────（修好入库）────────┘

In Operation ──Exchange──► 故障机→Maintenance，替換机→In Operation
```

---

## 4. 功能模块一览

### 4.1 已有／沿用：归还进维修

| 功能 | 入口 | 行为 |
|------|------|------|
| 维修归还 | Return + Condition=Maintenance | `PDA_usp_ReturnDevice` → Loan 结案，Device=`Maintenance` |
| 维修+换机 | 同上 + optIsExchange | Return 故障机 + Issue 替換机 |
| 纯正常归还 | Condition=Normal | Device=`Spare`，不建维修单 |

**不强制换机。**

### 4.2 建议新增：维修台帐

**表 `dbo.PDA_Fact_MaintenanceLog`（建议）**

| 栏位 | 用途 |
|------|------|
| MaintenanceId | PK |
| DeviceId / Facilities_Asset_No | 哪台机 |
| LoanId | 送修时结案的那笔借出 |
| TM_No / Borrower 快照 | **修好后建议还给谁** |
| ReplacementAssetNo / ReplacementLoanId | 若当时有换机 |
| FaultDescription | 来自 Return Remark |
| MaintenanceStatus | Open / InProgress / Completed / Cancelled |
| ReportedAt / CompletedAt / HandledBy / ResolutionNotes | 进度 |

**写入时机**：`PDA_usp_ReturnDevice` 在 `@ReturnCondition <> 'normal'` 时同一事务 `INSERT` Log（Status=`Open`）。

### 4.3 建议新增：维修工作台 `FrmMaintenance`

| 画面区 | 功能 |
|--------|------|
| 待修清单 | Status=`Maintenance` 或 Log=`Open`/`InProgress` |
| 建议对象 | 显示 TM／姓名（来自 Log；无 Log 则末笔 Loan） |
| 换机提示 | 若有替換机未还：显示「对方持有 B」 |
| 开始维修 | Log → InProgress |
| 完成维修 | SP Complete → Log=Completed，Device=`Spare` |
| 发给建议对象 | 调 Issue 流程（预填 TM + Asset） |
| 换回 | 引导还 B 再发 A（或 SwapBack） |

### 4.4 沿用：Issue／换回把机给对方

| 情境 | 功能路径 |
|------|----------|
| 当时无换机 | Complete → **Issue** 给建议 TM（或另选对象） |
| 当时有换机且要原机 | Complete A → **归还 B** → **Issue A**（或 SwapBack） |
| 当时有换机且不换回 | Complete A → A 留 Spare；对方继续用 B |

---

## 5. 端到端流程

### 5.1 无换机：送修 → 修好 → 再借给他

```text
① Return Maintenance（无 Exchange）
     Loan 结案，Device=Maintenance
     Log.Open（TM 快照 = 当时借用人）

② 维修中（FrmMaintenance）
     可选 InProgress

③ Complete Maintenance
     Device=Spare，Log=Completed

④ Issue 给建议 TM（职员确认后 F2）
     Device=In Operation，新 Loan
```

### 5.2 有换机：送修+顶用 → 修好 → 换回原机

```text
① Return Maintenance + Exchange
     A→Maintenance；B→Issue 给同一人
     Log.Open + ReplacementAssetNo=B

② Complete A
     A→Spare

③ 换回
     Return B（对方还临时机）
     Issue A 给同一人
     （或 usp_SwapBack 一笔完成）
```

### 5.3 有换机：不换回

```text
① 同 5.2 ①
② Complete A → Spare（回仓）
③ 不发 A；B 的 Loan 继续
```

---

## 6. 「修好的机要给谁」— 解析规则

```text
功能：ResolveSuggestedRecipient(DeviceId / AssetNo)

1. 若存在 active 换机／Log.Replacement 且替換机仍有未还 Loan
      → 建议对象 = 替換机现持有人（TM）
      → 动作建议 = 「换回」或「仅入库」

2. 否则若有 MaintenanceLog Open/InProgress
      → 建议对象 = Log.TM_No 快照

3. 否则
      → 建议对象 = 该机最后一笔 ReturnedAt 非空的 Loan.TM_No
        （且 ReturnCondition 偏 maintenance 更佳）

4. 仍无
      → 建议对象空白，职员手工 Issue
```

**建议对象可改、可取消**；系统不自动借出，须职员确认 Issue／换回。

---

## 7. SP／API 清单

| SP | 职责 |
|----|------|
| `facprpo.PDA_usp_ReturnDevice` | 归还；非 normal → Device=Maintenance；可选 INSERT Maint Log |
| `facprpo.PDA_usp_IssueDevice` | 分派；INSERT Loan 须含 `Facilities_Asset_No` |
| `facprpo.PDA_usp_CompleteMaintenance` | Log=Completed；Device=Spare |
| `facprpo.PDA_usp_StartMaintenance`（可选） | Log=InProgress |
| `facprpo.PDA_usp_SwapBack`（可选） | 还替換 + 发原机原子完成 |

---

## 8. Access 对象建议

| 对象 | 类型 | 说明 |
|------|------|------|
| `FrmMaintenance` | 表单 | 待修／完成／建议对象／发给他／换回入口 |
| `dbo_PDA_Fact_MaintenanceLog` | 连结表 | 维修台帐 |
| `vw_DevicesUnderMaintenance` | 检视（可选） | Device=Maintenance + 建议 TM + 替換机资讯 |
| `modBiz_Maintenance` | 模块 | ResolveSuggestedRecipient、Complete、LaunchIssue |
| `modData_Maintenance` | 模块 | 查 Log／Exec Complete SP |

主菜单：`分派 | 归还 | 换机 | 遗失 | 维修`。

---

## 9. VBA 职责切分

```text
modBiz_PdaTran
  - Return / Issue / Exchange（现有）
  - Return Maintenance 时不负责「还给谁」

modBiz_Maintenance
  - ListOpen()
  - Complete(maintenanceId / assetNo)
  - GetSuggestedRecipient(assetNo) → TM, Name, Mode(Reissue|SwapBack|StockOnly)
  - IssueToSuggested(assetNo, tm) → 开 Issue 或直接组单笔 Issue SP
  - StartSwapBack(originalAsset, replacementAsset)
```

---

## 10. 画面资讯架构（FrmMaintenance 一行）

| 显示 | 来源 |
|------|------|
| Asset / SN / Model | Device |
| 送修日 / 故障说明 | Log 或末笔 Return Remark |
| 建议 TM／姓名 | Log 快照或解析规则 |
| 换机中？替換机 Asset | Log.Replacement / 未还 Loan |
| 建议动作 | Reissue / SwapBack / StockOnly |
| 按钮 | 开始修 / 完成 / 发给建议对象 / 换回 |

---

## 11. 权限与稽核（简）

| 角色 | 可做 |
|------|------|
| 柜台 | Return Maintenance、Exchange、Issue、看建议对象 |
| 维修／仓管 | Complete Maintenance、改 Log 备注 |
| 全部写操作 | AuditLog／既有 ReturnedBy、IssuedBy、HandledBy |

---

## 12. 落地顺序（功能切片）

1. **P0** Return Maintenance + 可选 Exchange（已有方向）  
2. **P0** Issue SP 正确写入 `Facilities_Asset_No`（借出可用）  
3. **P1** `MaintenanceLog` + Return SP 自动建单 + 待修清单（含建议 TM）  
4. **P1** Complete → Spare  
5. **P2** 「发给建议对象」一键 Issue  
6. **P2** 换回（SwapBack 或 Return+Issue 向导）  

---

## 13. 验收标准（维修相关）

- [ ] Maintenance 归还不换机：Device=`Maintenance`，Loan 已结  
- [ ] Maintenance + Exchange：A 维修中，B 借给同一 TM  
- [ ] 待修清单能显示**建议还给谁**  
- [ ] Complete 后 Device=`Spare`  
- [ ] 无换机：Issue 给建议 TM 成功  
- [ ] 有换机：换回后对方持有 A，B 回 Spare  

---

## 14. 一句话

维修架构 = **Return 收进 Maintenance（可选换机）** + **Log／末笔 Loan 记住给谁** + **Complete 回 Spare** + **Issue 或换回真正把机给对方**。
