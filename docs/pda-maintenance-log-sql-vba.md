# PDA MaintenanceLog — SQL + VBA

## 1. CREATE TABLE

```sql
USE [DB_Facility];
GO

-- Live schema (SSMS designer). Prefer DEFAULT (SYSDATETIME()) on ReportedAt/CreatedAt/UpdatedAt.
CREATE TABLE dbo.PDA_Fact_MaintenanceLog (
  MaintenanceId                   INT IDENTITY(1,1) NOT NULL
    CONSTRAINT PK_PDA_Fact_MaintenanceLog PRIMARY KEY,

  DeviceId                        INT NOT NULL,
  Facilities_Asset_No             NVARCHAR(50) NOT NULL,

  LoanId                          INT NULL,
  TM_No                           NVARCHAR(100) NULL,
  CrewID                          NVARCHAR(100) NULL,

  ReplacementDeviceId             INT NULL,
  Replacement_Facilities_Asset_No NVARCHAR(50) NULL,
  ReplacementLoanId               INT NULL,

  ReturnCondition                 NVARCHAR(20) NULL,
  FaultDescription                NVARCHAR(500) NULL,

  ReportedAt                      DATETIME2(7) NOT NULL
    CONSTRAINT DF_MaintLog_ReportedAt DEFAULT (SYSDATETIME()),
  ReportedBy                      NVARCHAR(100) NOT NULL,

  MaintenanceStatus               NVARCHAR(20) NOT NULL
    CONSTRAINT DF_MaintLog_Status DEFAULT (N'Open'),

  StartedAt                       DATETIME2(7) NULL,
  CompletedAt                     DATETIME2(7) NULL,
  CancelledAt                     DATETIME2(7) NULL,

  HandledBy                       NVARCHAR(100) NULL,
  ResolutionNotes                 NVARCHAR(500) NULL,
  CancelReason                    NVARCHAR(500) NULL,

  CreatedAt                       DATETIME2(7) NOT NULL
    CONSTRAINT DF_MaintLog_CreatedAt DEFAULT (SYSDATETIME()),
  UpdatedAt                       DATETIME2(7) NOT NULL
    CONSTRAINT DF_MaintLog_UpdatedAt DEFAULT (SYSDATETIME()),

  CONSTRAINT CK_MaintLog_Status CHECK (
    MaintenanceStatus IN (N'Open', N'InProgress', N'Completed', N'Cancelled')
  ),

  CONSTRAINT FK_MaintLog_Device
    FOREIGN KEY (DeviceId) REFERENCES dbo.PDA_Dim_Device_Detail (DeviceId),

  CONSTRAINT FK_MaintLog_Loan
    FOREIGN KEY (LoanId) REFERENCES dbo.PDA_Fact_LoanTransaction (LoanId)
);

CREATE INDEX IX_MaintLog_Device_Status
  ON dbo.PDA_Fact_MaintenanceLog (DeviceId, MaintenanceStatus);

CREATE INDEX IX_MaintLog_Status_Reported
  ON dbo.PDA_Fact_MaintenanceLog (MaintenanceStatus, ReportedAt DESC);

CREATE INDEX IX_MaintLog_Asset
  ON dbo.PDA_Fact_MaintenanceLog (Facilities_Asset_No);

CREATE INDEX IX_MaintLog_TM
  ON dbo.PDA_Fact_MaintenanceLog (TM_No);
GO
```

> If device PK is `DeviceID`, rename FK column to match.

---

## 2. Return + IssueDeviceOne exchange (your current Access flow)

Keep **two** `ExecStoredProc` calls (same as `pda-correct-architecture.md`):

```text
ReturnDeviceOne(A, maintenance, ...)     -- 1st call
  → close Loan A, Device A = Maintenance
  → INSERT MaintenanceLog Open
  → Replacement_* stay NULL

IssueDeviceOne(B, same TM, ...)          -- 2nd call (only if Exchanged_* filled)
  → Issue Spare B to same person

LinkMaintenanceReplacement(A, B)         -- 3rd call (only after Issue OK)
  → UPDATE Log: ReplacementDeviceId / Replacement_Facilities_Asset_No / ReplacementLoanId
```

`Replacement_*` is filled **after** Issue, not inside Return.

### 2.1 Return SP — INSERT Log only (no Issue / no Replacement_*)

```sql
USE [DB_Facility];
GO

CREATE OR ALTER PROCEDURE facprpo.PDA_usp_ReturnDevice
  @AssetTag          NVARCHAR(50),
  @ReturnCondition   NVARCHAR(20),          -- 'normal' | 'maintenance'
  @ReturnRemark      NVARCHAR(500) = NULL,
  @ReturnedBy        NVARCHAR(100)
AS
BEGIN
  SET NOCOUNT ON;
  SET XACT_ABORT ON;

  DECLARE @DeviceId       INT;
  DECLARE @LoanId         INT;
  DECLARE @TM             NVARCHAR(100);
  DECLARE @CrewID         NVARCHAR(100);
  DECLARE @NewStatus      NVARCHAR(20);
  DECLARE @Cond           NVARCHAR(20);
  DECLARE @MaintenanceId  INT;
  DECLARE @Now            DATETIME2(7);

  -- Normalize condition (Access may send Normal / Maintenance)
  SET @Cond = LOWER(LTRIM(RTRIM(@ReturnCondition)));
  SET @NewStatus = CASE
                     WHEN @Cond = N'normal' THEN N'Spare'
                     ELSE N'Maintenance'
                   END;
  SET @Now = SYSDATETIME();

  BEGIN TRY
    BEGIN TRAN;

    --------------------------------------------------
    -- 1) Locate device currently In Operation
    --------------------------------------------------
    SELECT @DeviceId = d.DeviceId
    FROM dbo.PDA_Dim_Device_Detail AS d WITH (UPDLOCK, ROWLOCK)
    WHERE d.Facilities_Asset_No = @AssetTag
      AND d.Status = N'In Operation';

    IF @DeviceId IS NULL
      THROW 50002, N'Device not found or not In Operation.', 1;

    --------------------------------------------------
    -- 2) Locate open loan (required)
    --------------------------------------------------
    SELECT
      @LoanId = lt.LoanId,
      @TM     = lt.TM_No,
      @CrewID = NULL   -- set lt.CrewID if LoanTransaction has that column
    FROM dbo.PDA_Fact_LoanTransaction AS lt WITH (UPDLOCK, ROWLOCK)
    WHERE lt.DeviceId = @DeviceId
      AND lt.ReturnedAt IS NULL;

    IF @LoanId IS NULL
      THROW 50003, N'Open loan not found for device.', 1;

    --------------------------------------------------
    -- 3) Close the loan
    --------------------------------------------------
    UPDATE dbo.PDA_Fact_LoanTransaction
    SET
      ReturnedAt      = @Now,
      ReturnCondition = @Cond,
      ReturnRemark    = @ReturnRemark,
      ReturnedBy      = @ReturnedBy
    WHERE LoanId = @LoanId;

    --------------------------------------------------
    -- 4) Update device: normal → Spare; else → Maintenance
    --------------------------------------------------
    UPDATE dbo.PDA_Dim_Device_Detail
    SET
      Status    = @NewStatus,
      UpdatedAt = @Now   -- remove if column does not exist
    WHERE DeviceId = @DeviceId;

    --------------------------------------------------
    -- 5) Non-normal → INSERT MaintenanceLog (Replacement_* left NULL)
    --------------------------------------------------
    IF @Cond <> N'normal'
    BEGIN
      INSERT INTO dbo.PDA_Fact_MaintenanceLog
      (
        DeviceId,
        Facilities_Asset_No,
        LoanId,
        TM_No,
        CrewID,
        ReturnCondition,
        FaultDescription,
        ReportedAt,
        ReportedBy,
        MaintenanceStatus,
        CreatedAt,
        UpdatedAt
      )
      VALUES
      (
        @DeviceId,
        @AssetTag,
        @LoanId,
        @TM,
        @CrewID,
        @Cond,
        @ReturnRemark,
        @Now,
        @ReturnedBy,
        N'Open',
        @Now,
        @Now
      );

      SET @MaintenanceId = SCOPE_IDENTITY();
    END

    COMMIT;

    SELECT
      @DeviceId      AS DeviceId,
      @LoanId        AS LoanId,
      @NewStatus     AS NewStatus,
      @MaintenanceId AS MaintenanceId;
  END TRY
  BEGIN CATCH
    IF @@TRANCOUNT > 0 ROLLBACK;
    THROW;
  END CATCH
END
GO
```

### 2.2 Link SP — fill Replacement_* after IssueDeviceOne

Looks up the open Log for returned asset A, and the new open Loan for replacement B.

```sql
CREATE OR ALTER PROCEDURE facprpo.PDA_usp_LinkMaintenanceReplacement
  @ReturnedAssetTag      NVARCHAR(50),
  @ReplacementAssetTag   NVARCHAR(50)
AS
BEGIN
  SET NOCOUNT ON;
  SET XACT_ABORT ON;

  DECLARE @MaintenanceId  INT;
  DECLARE @ReplDeviceId   INT;
  DECLARE @ReplLoanId     INT;
  DECLARE @Now            DATETIME2(7) = SYSDATETIME();

  BEGIN TRY
    BEGIN TRAN;

    -- Open / InProgress log for the returned (faulty) device
    SELECT TOP (1) @MaintenanceId = m.MaintenanceId
    FROM dbo.PDA_Fact_MaintenanceLog AS m WITH (UPDLOCK, ROWLOCK)
    WHERE m.Facilities_Asset_No = @ReturnedAssetTag
      AND m.MaintenanceStatus IN (N'Open', N'InProgress')
    ORDER BY m.MaintenanceId DESC;

    IF @MaintenanceId IS NULL
      THROW 50006, N'Open maintenance log not found for returned asset.', 1;

    -- Replacement device + its open loan (just issued)
    SELECT @ReplDeviceId = d.DeviceId
    FROM dbo.PDA_Dim_Device_Detail AS d
    WHERE d.Facilities_Asset_No = @ReplacementAssetTag
      AND d.Status = N'In Operation';

    IF @ReplDeviceId IS NULL
      THROW 50007, N'Replacement device not In Operation.', 1;

    SELECT TOP (1) @ReplLoanId = lt.LoanId
    FROM dbo.PDA_Fact_LoanTransaction AS lt
    WHERE lt.DeviceId = @ReplDeviceId
      AND lt.ReturnedAt IS NULL
    ORDER BY lt.LoanId DESC;

    IF @ReplLoanId IS NULL
      THROW 50008, N'Open loan not found for replacement device.', 1;

    UPDATE dbo.PDA_Fact_MaintenanceLog
    SET
      ReplacementDeviceId             = @ReplDeviceId,
      Replacement_Facilities_Asset_No = @ReplacementAssetTag,
      ReplacementLoanId               = @ReplLoanId,
      UpdatedAt                       = @Now
    WHERE MaintenanceId = @MaintenanceId;

    COMMIT;
  END TRY
  BEGIN CATCH
    IF @@TRANCOUNT > 0 ROLLBACK;
    THROW;
  END CATCH
END
GO
```

### 2.3 Access — ExecCart return + exchange

```vba
' return cart line
ok = ReturnDeviceOne( _
  Nz(rs!Facilities_Asset_No, ""), _
  Nz(rs!ReturnCondition, "normal"), _
  Nz(rs!Remark, ""), _
  operatorName)

If ok And Len(Nz(rs!Exchanged_Facilities_Asset_No, "")) > 0 Then
  ' existing Issue path — unchanged
  ok = IssueDeviceOne( _
    Nz(rs!Exchanged_Facilities_Asset_No, ""), _
    Nz(rs!TM, ""), _
    Nz(rs!CrewID, ""), _                 ' if you already pass CrewID
    "Exchange for " & Nz(rs!Facilities_Asset_No, ""), _
    operatorName)

  ' then link Replacement_* onto the maintenance log
  If ok And LCase$(Nz(rs!ReturnCondition, "normal")) <> "normal" Then
    ok = modData_Sql.ExecStoredProc( _
      "facprpo.PDA_usp_LinkMaintenanceReplacement", _
      "@ReturnedAssetTag", Nz(rs!Facilities_Asset_No, ""), _
      "@ReplacementAssetTag", Nz(rs!Exchanged_Facilities_Asset_No, ""))
  End If
End If
```

Smoke test:

```sql
-- 1) Return maintenance (Log Open, Replacement_* NULL)
EXEC facprpo.PDA_usp_ReturnDevice
  @AssetTag = N'SSA23-003', @ReturnCondition = N'maintenance',
  @ReturnRemark = N'screen cracked', @ReturnedBy = N'test';

-- 2) Issue replacement via your existing Issue SP / Access IssueDeviceOne
-- EXEC facprpo.PDA_usp_IssueDevice ...

-- 3) Link
EXEC facprpo.PDA_usp_LinkMaintenanceReplacement
  @ReturnedAssetTag = N'SSA23-003',
  @ReplacementAssetTag = N'SSA23-010';

SELECT TOP 5
  MaintenanceId, Facilities_Asset_No, MaintenanceStatus,
  TM_No, Replacement_Facilities_Asset_No, ReplacementLoanId
FROM dbo.PDA_Fact_MaintenanceLog
ORDER BY MaintenanceId DESC;
```

---

## 3. SP: Start / Complete / Cancel

```sql
CREATE OR ALTER PROCEDURE facprpo.PDA_usp_StartMaintenance
  @MaintenanceId INT,
  @HandledBy     NVARCHAR(100)
AS
BEGIN
  SET NOCOUNT ON;
  UPDATE dbo.PDA_Fact_MaintenanceLog
  SET MaintenanceStatus = N'InProgress',
      StartedAt = SYSDATETIME(),
      HandledBy = @HandledBy,
      UpdatedAt = SYSDATETIME()
  WHERE MaintenanceId = @MaintenanceId
    AND MaintenanceStatus = N'Open';

  IF @@ROWCOUNT = 0
    THROW 50051, N'Maintenance log not Open.', 1;
END;
GO

CREATE OR ALTER PROCEDURE facprpo.PDA_usp_CompleteMaintenance
  @MaintenanceId    INT,
  @HandledBy        NVARCHAR(100),
  @ResolutionNotes  NVARCHAR(500) = NULL
AS
BEGIN
  SET NOCOUNT ON;
  SET XACT_ABORT ON;

  BEGIN TRY
    BEGIN TRAN;

    DECLARE @DeviceId INT;

    SELECT @DeviceId = DeviceId
    FROM dbo.PDA_Fact_MaintenanceLog
    WHERE MaintenanceId = @MaintenanceId
      AND MaintenanceStatus IN (N'Open', N'InProgress');

    IF @DeviceId IS NULL
      THROW 50052, N'Maintenance log not open/in progress.', 1;

    UPDATE dbo.PDA_Fact_MaintenanceLog
    SET MaintenanceStatus = N'Completed',
        CompletedAt = SYSDATETIME(),
        HandledBy = @HandledBy,
        ResolutionNotes = @ResolutionNotes,
        UpdatedAt = SYSDATETIME()
    WHERE MaintenanceId = @MaintenanceId;

    UPDATE dbo.PDA_Dim_Device_Detail
    SET Status = N'Spare',
        UpdatedAt = SYSDATETIME()
    WHERE DeviceId = @DeviceId;

    COMMIT;
  END TRY
  BEGIN CATCH
    IF @@TRANCOUNT > 0 ROLLBACK;
    THROW;
  END CATCH
END;
GO

CREATE OR ALTER PROCEDURE facprpo.PDA_usp_CancelMaintenance
  @MaintenanceId INT,
  @HandledBy     NVARCHAR(100),
  @CancelReason  NVARCHAR(500) = NULL,
  @SetDeviceSpare BIT = 1
AS
BEGIN
  SET NOCOUNT ON;
  SET XACT_ABORT ON;

  BEGIN TRY
    BEGIN TRAN;

    DECLARE @DeviceId INT;

    SELECT @DeviceId = DeviceId
    FROM dbo.PDA_Fact_MaintenanceLog
    WHERE MaintenanceId = @MaintenanceId
      AND MaintenanceStatus IN (N'Open', N'InProgress');

    IF @DeviceId IS NULL
      THROW 50053, N'Maintenance log not cancellable.', 1;

    UPDATE dbo.PDA_Fact_MaintenanceLog
    SET MaintenanceStatus = N'Cancelled',
        CancelledAt = SYSDATETIME(),
        HandledBy = @HandledBy,
        CancelReason = @CancelReason,
        UpdatedAt = SYSDATETIME()
    WHERE MaintenanceId = @MaintenanceId;

    IF @SetDeviceSpare = 1
      UPDATE dbo.PDA_Dim_Device_Detail
      SET Status = N'Spare', UpdatedAt = SYSDATETIME()
      WHERE DeviceId = @DeviceId;

    COMMIT;
  END TRY
  BEGIN CATCH
    IF @@TRANCOUNT > 0 ROLLBACK;
    THROW;
  END CATCH
END;
GO
```

---

## 4. View: `vw_PDA_OpenMaintenance`（對齊 FrmMaintenance UI）

只回 Open / InProgress。欄位順序＝表單常用順序。  
Access 連結後名稱通常是 `dbo_vw_PDA_OpenMaintenance`。

| UI 區 | 欄位 |
|-------|------|
| Datasheet（上） | `Facilities_Asset_No`, `MaintenanceStatus`, `TM_No`, `CrewID`, `ReportedAt`, `Replacement_Facilities_Asset_No` |
| Form 明細（下） | 同上 + `DeviceStatus`, `FaultDescription`, `ReportedBy`, `StartedAt`, `HasReplacement`, `SuggestedAction` |
| 隱藏／程式用 | `MaintenanceId`, `DeviceId`, `LoanId`, `ReplacementDeviceId`, `ReplacementLoanId` |
| 不進 view（表單 unbound） | Resolution notes、Cancel reason（Complete／Cancel 時才寫入 Log） |

```sql
CREATE OR ALTER VIEW dbo.vw_PDA_OpenMaintenance AS
SELECT
  -- keys (ColumnHidden = True on form)
  m.MaintenanceId,
  m.DeviceId,
  m.LoanId,

  -- datasheet + detail
  m.Facilities_Asset_No,
  m.MaintenanceStatus,
  m.TM_No,                          -- Suggested TM
  m.CrewID,
  m.ReportedAt,
  m.Replacement_Facilities_Asset_No,

  -- detail only (hide from datasheet via ColumnHidden)
  d.Status AS DeviceStatus,
  m.FaultDescription,
  m.ReportedBy,
  m.StartedAt,
  m.ReturnCondition,

  -- exchange helpers
  m.ReplacementDeviceId,
  m.ReplacementLoanId,
  CAST(CASE
         WHEN NULLIF(LTRIM(RTRIM(m.Replacement_Facilities_Asset_No)), N'') IS NULL
         THEN 0 ELSE 1
       END AS bit) AS HasReplacement,
  CAST(CASE
         WHEN NULLIF(LTRIM(RTRIM(m.Replacement_Facilities_Asset_No)), N'') IS NULL
         THEN N'Reissue'      -- Complete → Issue to TM_No
         ELSE N'SwapBack'     -- Complete → return Repl → Issue original
       END AS nvarchar(20)) AS SuggestedAction
FROM dbo.PDA_Fact_MaintenanceLog AS m
INNER JOIN dbo.PDA_Dim_Device_Detail AS d
  ON d.DeviceId = m.DeviceId
WHERE m.MaintenanceStatus IN (N'Open', N'InProgress');
GO
```

> 若 Device 表有 `DeviceSN`／型號欄且畫面要顯示，再加 `d.DeviceSN` 等；沒有就不要加。

---

## 5. VBA — `modData_Maintenance`

```vba
Attribute VB_Name = "modData_Maintenance"
Option Explicit

Private Const PROC_START As String = "facprpo.PDA_usp_StartMaintenance"
Private Const PROC_COMPLETE As String = "facprpo.PDA_usp_CompleteMaintenance"
Private Const PROC_CANCEL As String = "facprpo.PDA_usp_CancelMaintenance"

Public Function StartMaintenance(ByVal maintenanceId As Long, ByVal handledBy As String) As Boolean
  StartMaintenance = modData_Sql.ExecStoredProc( _
    PROC_START, _
    "@MaintenanceId", maintenanceId, _
    "@HandledBy", handledBy)
End Function

Public Function CompleteMaintenance(ByVal maintenanceId As Long, _
                                    ByVal handledBy As String, _
                                    Optional ByVal resolutionNotes As String = "") As Boolean
  CompleteMaintenance = modData_Sql.ExecStoredProc( _
    PROC_COMPLETE, _
    "@MaintenanceId", maintenanceId, _
    "@HandledBy", handledBy, _
    "@ResolutionNotes", Nz(resolutionNotes, ""))
End Function

Public Function CancelMaintenance(ByVal maintenanceId As Long, _
                                  ByVal handledBy As String, _
                                  Optional ByVal cancelReason As String = "", _
                                  Optional ByVal setDeviceSpare As Boolean = True) As Boolean
  CancelMaintenance = modData_Sql.ExecStoredProc( _
    PROC_CANCEL, _
    "@MaintenanceId", maintenanceId, _
    "@HandledBy", handledBy, _
    "@CancelReason", Nz(cancelReason, ""), _
    "@SetDeviceSpare", IIf(setDeviceSpare, 1, 0))
End Function

' Open list from linked view/table
Public Function OpenMaintenanceRs() As DAO.Recordset
  Set OpenMaintenanceRs = CurrentDb.OpenRecordset( _
    "SELECT * FROM dbo_vw_PDA_OpenMaintenance ORDER BY ReportedAt;", _
    dbOpenSnapshot)
End Function

Public Function GetOpenLogByAsset(ByVal assetNo As String) As DAO.Recordset
  Dim sql As String
  sql = "SELECT TOP 1 * FROM dbo_PDA_Fact_MaintenanceLog " & _
        "WHERE Facilities_Asset_No='" & modData_Season.SqlQ(assetNo) & "' " & _
        "AND MaintenanceStatus IN ('Open','InProgress') " & _
        "ORDER BY ReportedAt DESC;"
  Set GetOpenLogByAsset = CurrentDb.OpenRecordset(sql, dbOpenSnapshot)
End Function
```

---

## 6. VBA — `modBiz_Maintenance`

```vba
Attribute VB_Name = "modBiz_Maintenance"
Option Explicit

Public Function Start(ByVal maintenanceId As Long) As Boolean
  Start = modData_Maintenance.StartMaintenance( _
    maintenanceId, modUtil_Config.CurrentWindowsUser())
End Function

Public Function Complete(ByVal maintenanceId As Long, _
                         Optional ByVal notes As String = "") As Boolean
  Complete = modData_Maintenance.CompleteMaintenance( _
    maintenanceId, modUtil_Config.CurrentWindowsUser(), notes)
End Function

Public Function Cancel(ByVal maintenanceId As Long, _
                       Optional ByVal reason As String = "") As Boolean
  If Not modUtil_Error.ShowConfirm("Cancel this maintenance log?") Then Exit Function
  Cancel = modData_Maintenance.CancelMaintenance( _
    maintenanceId, modUtil_Config.CurrentWindowsUser(), reason, True)
End Function

' Suggested recipient for UI
Public Function GetSuggestedTM(ByVal assetNo As String) As String
  Dim rs As DAO.Recordset
  GetSuggestedTM = ""
  Set rs = modData_Maintenance.GetOpenLogByAsset(assetNo)
  If Not rs.EOF Then
    GetSuggestedTM = Nz(rs!TM_No, "")
  End If
  rs.Close
End Function
```

---

## 7. Form UI — `FrmMaintenance`

Access form: **Split Form**（上 Continuous 清單、下單筆明細）或主表單 + 子表單。  
RecordSource：`dbo_vw_PDA_OpenMaintenance`（只 Open / InProgress）。

### Wireframe

```text
┌─ FrmMaintenance ─ Maintenance Desk ──────────────────────────────┐
│  Filter: [All ▼] [Open] [InProgress]     Scan Asset: [________] 🔍│
│                                                                   │
│  ┌─ Open list (continuous / datasheet) ─────────────────────────┐ │
│  │ Asset      Status      TM_No    CrewID   Reported   Repl?    │ │
│  │ SSA23-003  InProgress  TM102    C-88     12/15 09:12  SSA23-010│ │
│  │ SSA23-017  Open        TM055    —        12/15 10:40  —       │ │
│  │ …                                                             │ │
│  └───────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  ┌─ Selected row detail ────────────────────────────────────────┐ │
│  │ Asset No     [SSA23-003      ]   Device Status [Maintenance] │ │
│  │ Maint Status [InProgress     ]   Reported At   [12/15 09:12] │ │
│  │ Suggested TM [TM102          ]   CrewID        [C-88       ] │ │
│  │ Replacement  [SSA23-010      ]   (blank = no exchange)       │ │
│  │ Fault        [screen cracked_______________________________] │ │
│  │ Resolution   [_____________________________________________] │ │
│  │ Cancel reason[_____________________________________________] │ │
│  │                                                              │ │
│  │ [Start]  [Complete → Spare]  [Cancel]                        │ │
│  │ [Issue to suggested TM]      [Swap back (return Repl + Issue)]│ │
│  │                                              [Refresh] [Close]│ │
│  └──────────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────────┘
```

### Control map（對齊 view）

| Control | Bound to | Datasheet | Form |
|---------|----------|-----------|------|
| `txtAsset` | `Facilities_Asset_No` | show | show |
| `txtMaintStatus` | `MaintenanceStatus` | show | show |
| `txtSuggestedTM` | `TM_No` | show | show |
| `txtCrewID` | `CrewID` | show | show |
| `txtReportedAt` | `ReportedAt` | show | show |
| `txtReplacement` | `Replacement_Facilities_Asset_No` | show | show |
| `txtDeviceStatus` | `DeviceStatus` | hide | show |
| `txtFault` | `FaultDescription` | hide | show |
| `txtReportedBy` | `ReportedBy` | hide | show（可選） |
| `txtStartedAt` | `StartedAt` | hide | show（可選） |
| `txtSuggestedAction` | `SuggestedAction` | hide | show（Reissue / SwapBack） |
| `chkHasReplacement` | `HasReplacement` | hide | 用來啟用 Swap back |
| `txtResolutionNotes` | unbound | — | Complete 輸入 |
| `txtCancelReason` | unbound | — | Cancel 輸入 |
| `MaintenanceId` 等 | keys | hide | hide／程式用 |
| `btnStart` / `btnComplete` / `btnCancel` | | | |
| `btnIssueSuggested` | | | `SuggestedAction=Reissue` 時 |
| `btnSwapBack` | | | `HasReplacement=1` 時 |

### Form_Load — Datasheet 只留清單欄

```vba
Private Sub Form_Load()
  ' Datasheet columns (top)
  Me.Facilities_Asset_No.ColumnHidden = False
  Me.MaintenanceStatus.ColumnHidden = False
  Me.TM_No.ColumnHidden = False
  Me.CrewID.ColumnHidden = False
  Me.ReportedAt.ColumnHidden = False
  Me.Replacement_Facilities_Asset_No.ColumnHidden = False

  ' Hide from datasheet (still on form detail / for code)
  Me.MaintenanceId.ColumnHidden = True
  Me.DeviceId.ColumnHidden = True
  Me.LoanId.ColumnHidden = True
  Me.DeviceStatus.ColumnHidden = True
  Me.FaultDescription.ColumnHidden = True
  Me.ReportedBy.ColumnHidden = True
  Me.StartedAt.ColumnHidden = True
  Me.ReturnCondition.ColumnHidden = True
  Me.ReplacementDeviceId.ColumnHidden = True
  Me.ReplacementLoanId.ColumnHidden = True
  Me.HasReplacement.ColumnHidden = True
  Me.SuggestedAction.ColumnHidden = True
End Sub
```

### Button enable rules

| Status | Start | Complete | Cancel | Issue suggested | Swap back |
|--------|-------|----------|--------|-----------------|-----------|
| Open | ✓ | ✓ | ✓ | after Complete | if Repl filled + after Complete |
| InProgress | — | ✓ | ✓ | after Complete | if Repl filled + after Complete |
| (row gone after Complete) | — | — | — | from prompt / Issue form | from prompt |

### Button code sketch

```vba
Private Sub btnStart_Click()
  Dim id As Long
  id = Nz(Me!MaintenanceId, 0)
  If id = 0 Then Exit Sub
  If modBiz_Maintenance.Start(id) Then
    Me.Requery
    Beep
  Else
    modUtil_Error.Show 0, modData_Sql.LastSqlError, "StartMaintenance"
  End If
End Sub

Private Sub btnComplete_Click()
  Dim id As Long
  id = Nz(Me!MaintenanceId, 0)
  If id = 0 Then Exit Sub
  If modBiz_Maintenance.Complete(id, Nz(Me!txtResolutionNotes, "")) Then
    Me.Requery
    Beep
    ' Optional: prompt Issue to suggested TM
    ' MsgBox "Suggested TM: " & Nz(Me!TM_No, "")
  Else
    modUtil_Error.Show 0, modData_Sql.LastSqlError, "CompleteMaintenance"
  End If
End Sub

Private Sub btnCancel_Click()
  Dim id As Long
  id = Nz(Me!MaintenanceId, 0)
  If id = 0 Then Exit Sub
  If modBiz_Maintenance.Cancel(id, Nz(Me!txtCancelReason, "")) Then
    Me.Requery
  End If
End Sub
```

RecordSource example:

```sql
SELECT * FROM dbo_vw_PDA_OpenMaintenance ORDER BY ReportedAt;
```

---

## 8. Flow reminder

```text
Return Maintenance → SP inserts Log Open (+ Device Maintenance)
Start → InProgress
Complete → Completed + Device Spare
Then Issue to TM_No (suggested) or SwapBack if Replacement_* filled
```

Log insert is **SQL-side in Return SP**; Access Confirm does not need a separate Insert if Return SP already does it.
