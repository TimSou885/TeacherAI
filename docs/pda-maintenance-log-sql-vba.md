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

## 2. Full Return SP (MaintenanceLog + optional same-txn replace)

Paste as `CREATE OR ALTER`.

Flow:

1. Find Device (In Operation) + open Loan  
2. Close Loan + set returned Device → Spare / Maintenance  
3. If not `normal` → INSERT MaintenanceLog (`Open`)  
4. If `@ReplacementAssetTag` provided → Issue Spare replacement to same TM/Crew, fill `Replacement_*` on the log  
5. COMMIT  

> Access: when exchange, pass `@ReplacementAssetTag` into **Return** and do **not** call `IssueDeviceOne` again for that line.  
> If your live PK is `DeviceID` or status column is `Device_Status`, rename below to match.  
> Align `@CrewID` / Issue INSERT columns with your real `PDA_usp_IssueDevice` / Loan table.

```sql
USE [DB_Facility];
GO

CREATE OR ALTER PROCEDURE facprpo.PDA_usp_ReturnDevice
  @AssetTag              NVARCHAR(50),
  @ReturnCondition       NVARCHAR(20),          -- 'normal' | 'maintenance'
  @ReturnRemark          NVARCHAR(500) = NULL,
  @ReturnedBy            NVARCHAR(100),
  @ReplacementAssetTag   NVARCHAR(50) = NULL    -- optional: direct replace on return
AS
BEGIN
  SET NOCOUNT ON;
  SET XACT_ABORT ON;

  DECLARE @DeviceId              INT;
  DECLARE @LoanId                INT;
  DECLARE @TM                    NVARCHAR(100);
  DECLARE @CrewID                NVARCHAR(100);
  DECLARE @NewStatus             NVARCHAR(20);
  DECLARE @Cond                  NVARCHAR(20);
  DECLARE @MaintenanceId         INT;
  DECLARE @Now                   DATETIME2(7);

  DECLARE @ReplDeviceId          INT;
  DECLARE @ReplLoanId            INT;
  DECLARE @ReplTag               NVARCHAR(50);

  -- Normalize condition (Access may send Normal / Maintenance)
  SET @Cond = LOWER(LTRIM(RTRIM(@ReturnCondition)));
  SET @NewStatus = CASE
                     WHEN @Cond = N'normal' THEN N'Spare'
                     ELSE N'Maintenance'
                   END;
  SET @Now = SYSDATETIME();
  SET @ReplTag = NULLIF(LTRIM(RTRIM(@ReplacementAssetTag)), N'');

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
      @CrewID = NULL   -- set lt.CrewID here if LoanTransaction has that column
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
    -- 4) Update returned device: normal → Spare; else → Maintenance
    --------------------------------------------------
    UPDATE dbo.PDA_Dim_Device_Detail
    SET
      Status    = @NewStatus,
      UpdatedAt = @Now   -- remove if column does not exist
    WHERE DeviceId = @DeviceId;

    --------------------------------------------------
    -- 5) Non-normal → INSERT MaintenanceLog (Open)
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

    --------------------------------------------------
    -- 6) Optional direct replace: Issue Spare to same TM/Crew
    --------------------------------------------------
    IF @ReplTag IS NOT NULL
    BEGIN
      IF @ReplTag = @AssetTag
        THROW 50004, N'Replacement asset cannot equal returned asset.', 1;

      SELECT @ReplDeviceId = d.DeviceId
      FROM dbo.PDA_Dim_Device_Detail AS d WITH (UPDLOCK, ROWLOCK)
      WHERE d.Facilities_Asset_No = @ReplTag
        AND d.Status = N'Spare';

      IF @ReplDeviceId IS NULL
        THROW 50005, N'Replacement device not found or not Spare.', 1;

      -- Insert new loan for replacement (align columns with your Issue SP)
      INSERT INTO dbo.PDA_Fact_LoanTransaction
      (
        DeviceId,
        Facilities_Asset_No,   -- remove if Loan table has no this column
        TM_No,
        CrewID,                -- remove if Loan table has no this column
        IssuedAt,
        IssueRemark,
        IssuedBy
      )
      VALUES
      (
        @ReplDeviceId,
        @ReplTag,
        @TM,
        @CrewID,
        @Now,
        N'Exchange for ' + @AssetTag,
        @ReturnedBy
      );

      SET @ReplLoanId = SCOPE_IDENTITY();

      UPDATE dbo.PDA_Dim_Device_Detail
      SET
        Status    = N'In Operation',
        UpdatedAt = @Now
      WHERE DeviceId = @ReplDeviceId;

      -- Snapshot replacement onto the maintenance log (if created)
      IF @MaintenanceId IS NOT NULL
      BEGIN
        UPDATE dbo.PDA_Fact_MaintenanceLog
        SET
          ReplacementDeviceId             = @ReplDeviceId,
          Replacement_Facilities_Asset_No = @ReplTag,
          ReplacementLoanId               = @ReplLoanId,
          UpdatedAt                       = @Now
        WHERE MaintenanceId = @MaintenanceId;
      END
    END

    COMMIT;

    -- Optional result set for Access (safe to ignore)
    SELECT
      @DeviceId      AS DeviceId,
      @LoanId        AS LoanId,
      @NewStatus     AS NewStatus,
      @MaintenanceId AS MaintenanceId,
      @ReplDeviceId  AS ReplacementDeviceId,
      @ReplLoanId    AS ReplacementLoanId;
  END TRY
  BEGIN CATCH
    IF @@TRANCOUNT > 0 ROLLBACK;
    THROW;
  END CATCH
END
GO
```

### Access (`ReturnDeviceOne`) when cart has exchange

```vba
Public Function ReturnDeviceOne(ByVal assetNo As String, _
                                ByVal returnCondition As String, _
                                ByVal returnRemark As String, _
                                ByVal returnedBy As String, _
                                Optional ByVal replacementAssetNo As Variant) As Boolean
  Dim repl As Variant
  If IsMissing(replacementAssetNo) Or Len(Trim$(Nz(replacementAssetNo, ""))) = 0 Then
    repl = Null
  Else
    repl = CStr(replacementAssetNo)
  End If

  ReturnDeviceOne = modData_Sql.ExecStoredProc( _
    "facprpo.PDA_usp_ReturnDevice", _
    "@AssetTag", assetNo, _
    "@ReturnCondition", LCase$(Nz(returnCondition, "normal")), _
    "@ReturnRemark", EmptyToNull(returnRemark), _
    "@ReturnedBy", returnedBy, _
    "@ReplacementAssetTag", repl)
End Function
```

In `ExecCartBySession` for `"return"`:

```vba
' ONE call only — do NOT IssueDeviceOne again for exchange
ok = ReturnDeviceOne( _
  Nz(rs!Facilities_Asset_No, ""), _
  Nz(rs!ReturnCondition, "normal"), _
  Nz(rs!Remark, ""), _
  operatorName, _
  Nz(rs!Exchanged_Facilities_Asset_No, Null))
```

Smoke test (SSMS):

```sql
-- Maintenance + direct replace
EXEC facprpo.PDA_usp_ReturnDevice
  @AssetTag = N'SSA23-003',
  @ReturnCondition = N'maintenance',
  @ReturnRemark = N'screen cracked',
  @ReturnedBy = N'test',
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

## 4. View: open maintenance + suggested recipient

```sql
CREATE OR ALTER VIEW dbo.vw_PDA_OpenMaintenance AS
SELECT
  m.MaintenanceId,
  m.DeviceId,
  m.Facilities_Asset_No,
  m.TM_No,
  m.CrewID,
  m.FaultDescription,
  m.ReturnCondition,
  m.ReportedAt,
  m.ReportedBy,
  m.MaintenanceStatus,
  m.Replacement_Facilities_Asset_No,
  m.StartedAt,
  d.Status AS DeviceStatus
FROM dbo.PDA_Fact_MaintenanceLog m
JOIN dbo.PDA_Dim_Device_Detail d ON d.DeviceId = m.DeviceId
WHERE m.MaintenanceStatus IN (N'Open', N'InProgress');
GO
```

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

## 7. Form sketch — `FrmMaintenance` buttons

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
