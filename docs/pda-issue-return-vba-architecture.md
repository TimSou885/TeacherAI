# PDA Issue / Return — VBA Code Architecture

> Matches real frontend `FrmPDAIssueReturn` + local `tempCart` + SQL Server `DB_Facility`  
> (`facprpo.PDA_usp_ReturnDevice`, linked `dbo_PDA_*` tables).  
> Independent of TeacherAI / EduSpark.

---

## 1. Layer diagram

```text
┌─────────────────────────────────────────────────────────────┐
│  FrmPDAIssueReturn                                          │
│  Tab: Issue | Return                                        │
│  Scan / F2 Confirm / F4 Clear / ActiveCartType()            │
└─────────────┬───────────────────────────────┬───────────────┘
              │                               │
              ▼                               ▼
┌─────────────────────────┐     ┌─────────────────────────────┐
│ IssueCart subform       │     │ ReturnCart subform          │
│ RecordSource = tempCart │     │ RecordSource = tempCart     │
│ CartType='issue'        │     │ CartType='return'           │
└─────────────────────────┘     └─────────────────────────────┘
              │                               │
              └───────────────┬───────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  modBiz_PdaTran     HandleScan / Confirm (merged by type) │
│  modBiz_Season      dual SessionId (issue + return)       │
└─────────────────────────────┬───────────────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  modData_PdaTran    lookups + IssueDeviceOne/ReturnDeviceOne│
│                     + ExecCartBySession (+ exchange)        │
│  modData_Season     tempCart CRUD                           │
│  modData_Sql        OpenConnection / ExecStoredProc         │
└─────────────────────────────┬───────────────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  SQL Server DB_Facility                                     │
│  facprpo.PDA_usp_IssueDevice / PDA_usp_ReturnDevice         │
│  dbo.PDA_Dim_Device_Detail / PDA_Fact_LoanTransaction       │
└─────────────────────────────────────────────────────────────┘

Utilities: modUtil_Config | modUtil_Error | modUtil_Log | modUtil_Security
```

---

## 2. Local table `tempCart` (Access frontend only)

| Column | Type | Issue | Return |
|--------|------|-------|--------|
| CartId | AutoNumber PK | ✓ | ✓ |
| SessionId | Text(40) | ✓ | ✓ |
| CartType | Text(10) | `issue` | `return` |
| LineNo | Long | ✓ | ✓ |
| AssetNo | Text(50) | ✓ | ✓ |
| DeviceId | Long | ✓ | ✓ |
| TM_ID | Text(50) | borrower/TM | from open loan |
| Shop | Text(50) | optional | optional |
| Return_Condition | Text(20) | — | `Normal` / `Maintenance` |
| Remark | Text(255) | issue remark | return remark |
| Exchanged_AssetNo | Text(50) | — | replacement if exchange |
| IsExchange | Yes/No | — | mode flag |
| IsLend | Yes/No | optional | optional |
| IssuedAt | DateTime | — | preview |
| ScannedAt | DateTime | ✓ | ✓ |

Index: `(SessionId, CartType)`, unique `(SessionId, CartType, AssetNo)`.

---

## 3. Form control map (`FrmPDAIssueReturn`)

| Control (suggested name) | Role |
|--------------------------|------|
| `tabMain` | Issue / Return pages |
| `txtScan` | shared scan box |
| `txtSessionIdIssue` / `txtSessionIdReturn` | hidden |
| `IssueCart` / `ReturnCart` | subforms → `tempCart` |
| `cboReturnCondition` | Normal / Maintenance |
| `txtRemark` | remark before add / default line |
| `chkIsExchange` | exchange mode |
| `txtExchangedNo` | replacement asset scan |
| `chkIsLend` | lend flag |
| `chkKeepInput` | keep condition area after F2 |
| `txtReturnDate` | display / optional |
| `lblReturnCartCount` / issue count | line count |
| `btnConfirm` F2 / `btnClear` F4 | |

`ActiveCartType()` lives **on this form module only**.

---

## 4. Module list (what goes where)

| Module | Responsibility |
|--------|----------------|
| `modUtil_Config` | `SqlConnectionString`, `CFG_CART_TABLE="tempCart"` |
| `modUtil_Error` | `ShowUser` / `Show` / `ShowConfirm` |
| `modData_Sql` | ADO `OpenConnection`, `ExecStoredProc` |
| `modData_Season` | `NewSessionId`, cart add/clear/count/exists |
| `modBiz_Season` | current issue/return SessionId |
| `modData_PdaTran` | SQL lookups + SP one-shot + cart execute |
| `modBiz_PdaTran` | scan rules + validate + `Confirm` |
| Form `FrmPDAIssueReturn` | UI events only |

---

## 5. End-to-end flows

### 5.1 Issue

```text
Form_Load → StartSession issue+return → bind subforms
[Issue tab] scan TM/crew (lock borrower) → scan AssetNo (must Spare)
  → tempCart CartType=issue
F2 → Confirm("issue") → loop IssueDeviceOne → ResetSession issue → rebind
```

### 5.2 Return (no exchange)

```text
[Return tab] set Condition/Remark → scan AssetNo (In Operation + open loan)
  → tempCart CartType=return, Exchanged_AssetNo blank
F2 → Confirm("return") → loop ReturnDeviceOne → ResetSession return
```

### 5.3 Return + exchange

```text
chkIsExchange=Yes → scan return AssetNo → scan Exchanged No (Spare)
  → line.Exchanged_AssetNo set
F2 → per line: ReturnDeviceOne then IssueDeviceOne(Exchanged_AssetNo)
```

---

## 6. Complete module code

### 6.1 `modUtil_Config` (excerpt)

```vba
Attribute VB_Name = "modUtil_Config"
Option Explicit

Public Const CFG_APP_TITLE As String = "PDA Management"
Public Const CFG_CART_TABLE As String = "tempCart"
Private Const CFG_LINKED_FOR_CONNECT As String = "dbo_PDA_Fact_LoanTransaction"

' Prefer OLE DB if TestSqlConnection already OK on your PC:
Public Function SqlConnectionString() As String
  SqlConnectionString = _
    "Provider=SQLOLEDB;" & _
    "Data Source=vdpvccprddb01;" & _
    "Initial Catalog=DB_Facility;" & _
    "Trusted_Connection=Yes;"
End Function

' Alternative: clone linked-table ODBC (strip TABLE=)
' Public Function SqlConnectionString() As String
'   SqlConnectionString = OdbcConnectFromLinkedTable(CFG_LINKED_FOR_CONNECT)
' End Function

Public Function CurrentWindowsUser() As String
  CurrentWindowsUser = Environ("USERNAME")
End Function

Public Sub TestSqlConnection()
  Dim cn As Object
  On Error GoTo EH
  Set cn = CreateObject("ADODB.Connection")
  cn.Open SqlConnectionString()
  Debug.Print "SqlConnectionString OK"
  cn.Close
  Exit Sub
EH:
  Debug.Print "SqlConnectionString FAIL: " & Err.Description
  Debug.Print SqlConnectionString()
End Sub
```

### 6.2 `modUtil_Error`

```vba
Attribute VB_Name = "modUtil_Error"
Option Explicit

Public Sub ShowUser(ByVal message As String, Optional ByVal title As String = "")
  If Len(title) = 0 Then title = modUtil_Config.CFG_APP_TITLE
  MsgBox message, vbExclamation, title
End Sub

Public Sub Show(ByVal errNumber As Long, ByVal errDescription As String, _
                Optional ByVal context As String = "")
  Dim msg As String
  msg = "Process cant complete"
  If Len(context) > 0 Then msg = msg & vbCrLf & vbCrLf & "Position" & context
  msg = msg & vbCrLf & vbCrLf & "Error " & errNumber & ":" & errDescription
  Debug.Print Format$(Now, "yyyy-mm-dd hh:nn:ss") & " | " & errNumber & " | " & context & " | " & errDescription
  MsgBox msg, vbCritical, modUtil_Config.CFG_APP_TITLE
End Sub

Public Function ShowConfirm(ByVal message As String) As Boolean
  ShowConfirm = (MsgBox(message, vbQuestion + vbYesNo + vbDefaultButton2, _
    modUtil_Config.CFG_APP_TITLE) = vbYes)
End Function
```

### 6.3 `modData_Sql`

```vba
Attribute VB_Name = "modData_Sql"
Option Explicit

Public LastSqlError As String

Private Const adCmdStoredProc As Long = 4
Private Const adParamInput As Long = 1
Private Const adVarWChar As Long = 202
Private Const adLongVarWChar As Long = 203
Private Const adStateOpen As Long = 1

Public Function OpenConnection() As Object
  On Error GoTo ErrHandler
  Dim cn As Object
  Set cn = CreateObject("ADODB.Connection")
  cn.Open modUtil_Config.SqlConnectionString()
  Set OpenConnection = cn
  Exit Function
ErrHandler:
  LastSqlError = Err.Description
  Set OpenConnection = Nothing
End Function

Public Function ExecStoredProc(ByVal procName As String, ParamArray Params() As Variant) As Boolean
  On Error GoTo ErrHandler
  Dim cn As Object, cmd As Object, i As Long, pName As String, pVal As Variant
  Dim adType As Long, size As Long

  ExecStoredProc = False
  LastSqlError = vbNullString

  If (UBound(Params) - LBound(Params) + 1) Mod 2 <> 0 Then
    Err.Raise vbObjectError + 900, "modData_Sql", "Params must be name/value pairs."
  End If

  Set cn = OpenConnection()
  If cn Is Nothing Then Exit Function

  Set cmd = CreateObject("ADODB.Command")
  Set cmd.ActiveConnection = cn
  cmd.CommandType = adCmdStoredProc
  cmd.CommandText = procName
  cmd.CommandTimeout = 60

  i = LBound(Params)
  Do While i <= UBound(Params)
    pName = CStr(Params(i))
    pVal = Params(i + 1)
    adType = adVarWChar
    size = 255
    If VarType(pVal) = vbString And Len(CStr(pVal)) > 4000 Then
      adType = adLongVarWChar
      size = -1
    End If
    cmd.Parameters.Append cmd.CreateParameter(pName, adType, adParamInput, size, pVal)
    i = i + 2
  Loop

  cmd.Execute
  cn.Close
  ExecStoredProc = True
  Exit Function

ErrHandler:
  LastSqlError = Err.Description
  On Error Resume Next
  If Not cn Is Nothing Then If cn.State = adStateOpen Then cn.Close
  ExecStoredProc = False
End Function
```

### 6.4 `modData_Season`

```vba
Attribute VB_Name = "modData_Season"
Option Explicit

Private Const TBL As String = "tempCart"   ' keep in sync with CFG_CART_TABLE

Public Function NewSessionId() As String
  Randomize
  NewSessionId = "S" & Format(Now, "yyyymmddhhnnss") & Format(Timer * 1000, "0000")
End Function

Public Function NextLineNo(ByVal sessionId As String, ByVal cartType As String) As Long
  NextLineNo = Nz(DMax("LineNo", TBL, _
    "SessionId='" & SqlQ(sessionId) & "' AND CartType='" & SqlQ(cartType) & "'"), 0) + 1
End Function

Public Function CartLineExists(ByVal sessionId As String, ByVal cartType As String, _
                               ByVal assetNo As String) As Boolean
  CartLineExists = (DCount("*", TBL, _
    "SessionId='" & SqlQ(sessionId) & "' AND CartType='" & SqlQ(cartType) & "' " & _
    "AND AssetNo='" & SqlQ(assetNo) & "'") > 0)
End Function

Public Function CartLineCount(ByVal sessionId As String, ByVal cartType As String) As Long
  CartLineCount = Nz(DCount("*", TBL, _
    "SessionId='" & SqlQ(sessionId) & "' AND CartType='" & SqlQ(cartType) & "'"), 0)
End Function

Public Sub CartAddLine(ByVal sessionId As String, ByVal cartType As String, _
                       ByVal assetNo As String, Optional ByVal deviceId As Variant, _
                       Optional ByVal tmId As String = "", Optional ByVal shop As String = "", _
                       Optional ByVal returnCondition As String = "", _
                       Optional ByVal remark As String = "", _
                       Optional ByVal exchangedAssetNo As String = "", _
                       Optional ByVal isExchange As Boolean = False, _
                       Optional ByVal issuedAt As Variant)
  Dim db As DAO.Database
  Dim rs As DAO.Recordset
  Set db = CurrentDb()
  Set rs = db.OpenRecordset(TBL, dbOpenDynaset, dbAppendOnly)
  rs.AddNew
  rs!SessionId = sessionId
  rs!CartType = cartType
  rs!LineNo = NextLineNo(sessionId, cartType)
  rs!AssetNo = assetNo
  If Not IsMissing(deviceId) Then rs!DeviceId = deviceId
  rs!TM_ID = tmId
  rs!Shop = shop
  rs!Return_Condition = returnCondition
  rs!Remark = remark
  rs!Exchanged_AssetNo = exchangedAssetNo
  rs!IsExchange = isExchange
  If Not IsMissing(issuedAt) Then rs!IssuedAt = issuedAt
  rs!ScannedAt = Now
  rs.Update
  rs.Close
End Sub

Public Sub CartSetExchange(ByVal sessionId As String, ByVal assetNo As String, _
                           ByVal exchangedAssetNo As String)
  Dim db As DAO.Database
  Set db = CurrentDb()
  db.Execute "UPDATE " & TBL & " SET Exchanged_AssetNo='" & SqlQ(exchangedAssetNo) & "', " & _
    "IsExchange=True WHERE SessionId='" & SqlQ(sessionId) & "' AND CartType='return' " & _
    "AND AssetNo='" & SqlQ(assetNo) & "';", dbFailOnError
End Sub

Public Sub CartClearSession(ByVal sessionId As String, Optional ByVal cartType As Variant)
  Dim sql As String
  sql = "DELETE FROM " & TBL & " WHERE SessionId='" & SqlQ(sessionId) & "'"
  If Not IsMissing(cartType) Then sql = sql & " AND CartType='" & SqlQ(CStr(cartType)) & "'"
  CurrentDb.Execute sql, dbFailOnError
End Sub

Public Function SqlQ(ByVal s As String) As String
  SqlQ = Replace(Nz(s, ""), "'", "''")
End Function
```

### 6.5 `modBiz_Season`

```vba
Attribute VB_Name = "modBiz_Season"
Option Explicit

Private m_SessionIssue As String
Private m_SessionReturn As String

Public Sub StartSession(ByVal cartType As String)
  Select Case LCase$(cartType)
    Case "issue":  m_SessionIssue = modData_Season.NewSessionId()
    Case "return": m_SessionReturn = modData_Season.NewSessionId()
    Case Else: Err.Raise vbObjectError + 1, , "Unknown cartType"
  End Select
End Sub

Public Function GetSessionId(ByVal cartType As String) As String
  Select Case LCase$(cartType)
    Case "issue"
      If Len(m_SessionIssue) = 0 Then StartSession "issue"
      GetSessionId = m_SessionIssue
    Case "return"
      If Len(m_SessionReturn) = 0 Then StartSession "return"
      GetSessionId = m_SessionReturn
  End Select
End Function

Public Sub ResetSession(ByVal cartType As String)
  Dim sid As String
  sid = GetSessionId(cartType)
  modData_Season.CartClearSession sid, cartType
  StartSession cartType
End Sub
```

### 6.6 `modData_PdaTran`

```vba
Attribute VB_Name = "modData_PdaTran"
Option Explicit

' Confirm real Issue SP name/params in SSMS
Private Const PROC_ISSUE As String = "facprpo.PDA_usp_IssueDevice"
Private Const PROC_RETURN As String = "facprpo.PDA_usp_ReturnDevice"

Public Function GetAvailableDevice(ByVal assetNo As String) As DAO.Recordset
  Dim sql As String
  sql = "SELECT DeviceId, Facilities_Asset_No AS AssetNo, Status " & _
        "FROM dbo_PDA_Dim_Device_Detail " & _
        "WHERE Facilities_Asset_No='" & modData_Season.SqlQ(assetNo) & "' " & _
        "AND Status='Spare';"
  Set GetAvailableDevice = CurrentDb.OpenRecordset(sql, dbOpenSnapshot)
End Function

Public Function GetOpenLoan(ByVal assetNo As String) As DAO.Recordset
  Dim sql As String
  ' Adjust join columns to your linked schema
  sql = "SELECT d.DeviceId, d.Facilities_Asset_No AS AssetNo, " & _
        "lt.LoanId, lt.IssuedAt, lt.TM_No " & _
        "FROM dbo_PDA_Dim_Device_Detail AS d " & _
        "INNER JOIN dbo_PDA_Fact_LoanTransaction AS lt ON lt.DeviceId=d.DeviceId " & _
        "WHERE d.Facilities_Asset_No='" & modData_Season.SqlQ(assetNo) & "' " & _
        "AND d.Status='In Operation' AND lt.ReturnedAt Is Null;"
  Set GetOpenLoan = CurrentDb.OpenRecordset(sql, dbOpenSnapshot)
End Function

Public Function IssueDeviceOne(ByVal assetNo As String, ByVal tmNo As String, _
                               ByVal issueRemark As String, ByVal issuedBy As String) As Boolean
  ' TODO: rename @params to match facprpo.PDA_usp_IssueDevice exactly
  IssueDeviceOne = modData_Sql.ExecStoredProc( _
    PROC_ISSUE, _
    "@AssetTag", assetNo, _
    "@TM_No", tmNo, _
    "@IssueRemark", Nz(issueRemark, ""), _
    "@IssuedBy", issuedBy)
  If Not IssueDeviceOne Then LastFail
End Function

Public Function ReturnDeviceOne(ByVal assetNo As String, ByVal returnCondition As String, _
                                ByVal returnRemark As String, ByVal returnedBy As String) As Boolean
  ReturnDeviceOne = modData_Sql.ExecStoredProc( _
    PROC_RETURN, _
    "@AssetTag", assetNo, _
    "@ReturnCondition", MapCondition(returnCondition), _
    "@ReturnRemark", Nz(returnRemark, ""), _
    "@ReturnedBy", returnedBy)
  If Not ReturnDeviceOne Then LastFail
End Function

Public Function MapCondition(ByVal uiValue As String) As String
  Select Case LCase$(Trim$(Nz(uiValue, "normal")))
    Case "normal": MapCondition = "normal"
    Case "maintenance": MapCondition = "maintenance"
    Case Else: MapCondition = LCase$(Trim$(uiValue))
  End Select
End Function

Public Function ExecCartBySession(ByVal sessionId As String, ByVal cartType As String, _
                                  ByVal operatorName As String) As Boolean
  On Error GoTo ErrHandler
  Dim rs As DAO.Recordset
  Dim ok As Boolean

  ExecCartBySession = False
  Set rs = CurrentDb.OpenRecordset( _
    "SELECT * FROM " & modUtil_Config.CFG_CART_TABLE & " " & _
    "WHERE SessionId='" & modData_Season.SqlQ(sessionId) & "' " & _
    "AND CartType='" & modData_Season.SqlQ(cartType) & "' ORDER BY LineNo;", _
    dbOpenSnapshot)

  If rs.EOF Then
    rs.Close
    Exit Function
  End If

  Do While Not rs.EOF
    Select Case LCase$(cartType)
      Case "issue"
        ok = IssueDeviceOne(Nz(rs!AssetNo, ""), Nz(rs!TM_ID, ""), Nz(rs!Remark, ""), operatorName)
      Case "return"
        ok = ReturnDeviceOne(Nz(rs!AssetNo, ""), Nz(rs!Return_Condition, "Normal"), _
                             Nz(rs!Remark, ""), operatorName)
        If ok And Len(Nz(rs!Exchanged_AssetNo, "")) > 0 Then
          ok = IssueDeviceOne(Nz(rs!Exchanged_AssetNo, ""), Nz(rs!TM_ID, ""), _
                              "Exchange for " & Nz(rs!AssetNo, ""), operatorName)
        End If
      Case Else
        Err.Raise vbObjectError + 1, , "Unknown cartType"
    End Select

    If Not ok Then
      modUtil_Error.Show 0, modData_Sql.LastSqlError, _
        "ExecCart:" & cartType & ":" & Nz(rs!AssetNo, "?")
      rs.Close
      Exit Function
    End If
    rs.MoveNext
  Loop
  rs.Close
  ExecCartBySession = True
  Exit Function
ErrHandler:
  modUtil_Error.Show Err.Number, Err.Description, "ExecCartBySession"
End Function

Private Sub LastFail()
  ' LastSqlError already set by modData_Sql
End Sub
```

### 6.7 `modBiz_PdaTran`

```vba
Attribute VB_Name = "modBiz_PdaTran"
Option Explicit

Public Sub HandleScan(ByVal raw As String, ByVal cartType As String, _
                      Optional ByVal frm As Form = Nothing)
  On Error GoTo ErrHandler
  Dim code As String
  code = Trim$(Nz(raw, ""))
  If Len(code) = 0 Then Exit Sub

  Select Case LCase$(cartType)
    Case "issue":  ScanIssue code, frm
    Case "return": ScanReturn code, frm
    Case Else: modUtil_Error.ShowUser "Unknown cart type."
  End Select
  Exit Sub
ErrHandler:
  modUtil_Error.Show Err.Number, Err.Description, "HandleScan"
End Sub

Private Sub ScanIssue(ByVal assetNo As String, ByVal frm As Form)
  Dim sid As String, rs As DAO.Recordset, tmId As String, remark As String
  sid = modBiz_Season.GetSessionId("issue")

  If modData_Season.CartLineExists(sid, "issue", assetNo) Then
    modUtil_Error.ShowUser "Already in issue cart."
    Exit Sub
  End If

  Set rs = modData_PdaTran.GetAvailableDevice(assetNo)
  If rs.EOF Then
    modUtil_Error.ShowUser "Device not available (need Status=Spare)."
    rs.Close
    Exit Sub
  End If

  tmId = vbNullString
  remark = vbNullString
  If Not frm Is Nothing Then
    tmId = Nz(frm!txtTM_ID, "")           ' adjust control names
    remark = Nz(frm!txtRemark, "")
  End If

  modData_Season.CartAddLine sid, "issue", assetNo, rs!DeviceId, tmId, , , remark
  rs.Close
  RefreshUI frm, "issue"
  Beep
End Sub

Private Sub ScanReturn(ByVal assetNo As String, ByVal frm As Form)
  Dim sid As String, rs As DAO.Recordset
  Dim cond As String, remark As String, wantEx As Boolean

  sid = modBiz_Season.GetSessionId("return")
  cond = "Normal"
  remark = vbNullString
  wantEx = False

  If Not frm Is Nothing Then
    cond = Nz(frm!cboReturnCondition, "Normal")
    remark = Nz(frm!txtRemark, "")
    wantEx = Nz(frm!chkIsExchange, False)
  End If

  ' If exchange mode and last line waiting for replacement → fill Exchanged_AssetNo
  If wantEx And PendingExchangeLine(sid) Then
    Call AttachExchange(sid, assetNo, frm)
    Exit Sub
  End If

  If modData_Season.CartLineExists(sid, "return", assetNo) Then
    modUtil_Error.ShowUser "Already in return cart."
    Exit Sub
  End If

  Set rs = modData_PdaTran.GetOpenLoan(assetNo)
  If rs.EOF Then
    modUtil_Error.ShowUser "Device not on loan / not In Operation."
    rs.Close
    Exit Sub
  End If

  modData_Season.CartAddLine sid, "return", assetNo, rs!DeviceId, _
    Nz(rs!TM_No, ""), , cond, remark, , wantEx, rs!IssuedAt
  rs.Close

  If Not frm Is Nothing Then
    frm!txtExchangedNo = vbNullString
    If wantEx Then frm!txtExchangedNo.SetFocus
  End If

  RefreshUI frm, "return"
  Beep
End Sub

Private Function PendingExchangeLine(ByVal sessionId As String) As Boolean
  PendingExchangeLine = (DCount("*", modUtil_Config.CFG_CART_TABLE, _
    "SessionId='" & modData_Season.SqlQ(sessionId) & "' AND CartType='return' " & _
    "AND IsExchange<>0 AND Len(Nz(Exchanged_AssetNo,''))=0") > 0)
End Function

Private Sub AttachExchange(ByVal sessionId As String, ByVal exchangedNo As String, ByVal frm As Form)
  Dim rsDev As DAO.Recordset
  Dim rsLine As DAO.Recordset

  Set rsDev = modData_PdaTran.GetAvailableDevice(exchangedNo)
  If rsDev.EOF Then
    modUtil_Error.ShowUser "Replacement must be Spare."
    rsDev.Close
    Exit Sub
  End If
  rsDev.Close

  Set rsLine = CurrentDb.OpenRecordset( _
    "SELECT TOP 1 AssetNo FROM " & modUtil_Config.CFG_CART_TABLE & " " & _
    "WHERE SessionId='" & modData_Season.SqlQ(sessionId) & "' AND CartType='return' " & _
    "AND IsExchange<>0 AND Len(Nz(Exchanged_AssetNo,''))=0 ORDER BY LineNo DESC;", _
    dbOpenSnapshot)
  If rsLine.EOF Then
    rsLine.Close
    Exit Sub
  End If
  If StrComp(Nz(rsLine!AssetNo, ""), exchangedNo, vbTextCompare) = 0 Then
    modUtil_Error.ShowUser "Replacement cannot equal returned asset."
    rsLine.Close
    Exit Sub
  End If

  modData_Season.CartSetExchange sessionId, rsLine!AssetNo, exchangedNo
  rsLine.Close
  If Not frm Is Nothing Then frm!txtExchangedNo = exchangedNo
  RefreshUI frm, "return"
  Beep
End Sub

Public Function Confirm(ByVal cartType As String) As Boolean
  On Error GoTo ErrHandler
  Dim sid As String, who As String
  Confirm = False
  cartType = LCase$(cartType)
  sid = modBiz_Season.GetSessionId(cartType)

  If modData_Season.CartLineCount(sid, cartType) = 0 Then
    modUtil_Error.ShowUser IIf(cartType = "issue", "Issue cart is empty.", "Return cart is empty.")
    Exit Function
  End If

  If cartType = "return" Then
    If Not ValidateReturnCart(sid) Then Exit Function
  End If

  who = modUtil_Config.CurrentWindowsUser()
  If Not modData_PdaTran.ExecCartBySession(sid, cartType, who) Then Exit Function

  modBiz_Season.ResetSession cartType
  Confirm = True
  Exit Function
ErrHandler:
  modUtil_Error.Show Err.Number, Err.Description, "Confirm/" & cartType
End Function

Private Function ValidateReturnCart(ByVal sessionId As String) As Boolean
  Dim rs As DAO.Recordset
  ValidateReturnCart = False
  Set rs = CurrentDb.OpenRecordset( _
    "SELECT AssetNo, Return_Condition, IsExchange, Exchanged_AssetNo FROM " & _
    modUtil_Config.CFG_CART_TABLE & " WHERE SessionId='" & modData_Season.SqlQ(sessionId) & "' " & _
    "AND CartType='return';", dbOpenSnapshot)
  Do While Not rs.EOF
    If Len(Nz(rs!Return_Condition, "")) = 0 Then
      modUtil_Error.ShowUser "Return Condition required: " & rs!AssetNo
      rs.Close
      Exit Function
    End If
    If Nz(rs!IsExchange, False) And Len(Nz(rs!Exchanged_AssetNo, "")) = 0 Then
      modUtil_Error.ShowUser "Exchange checked but Exchanged No missing: " & rs!AssetNo
      rs.Close
      Exit Function
    End If
    rs.MoveNext
  Loop
  rs.Close
  ValidateReturnCart = True
End Function

Private Sub RefreshUI(ByVal frm As Form, ByVal cartType As String)
  On Error Resume Next
  If frm Is Nothing Then Exit Sub
  If cartType = "issue" Then
    frm!IssueCart.Requery
  Else
    frm!ReturnCart.Requery
  End If
  frm!lblReturnCartCount = modData_Season.CartLineCount( _
    modBiz_Season.GetSessionId(cartType), cartType)
End Sub
```

### 6.8 Form `FrmPDAIssueReturn` (core events)

```vba
Option Explicit

Private Sub Form_Load()
  modBiz_Season.StartSession "issue"
  modBiz_Season.StartSession "return"
  Me.txtSessionIdIssue = modBiz_Season.GetSessionId("issue")
  Me.txtSessionIdReturn = modBiz_Season.GetSessionId("return")
  BindCarts
  Me.txtScan.SetFocus
End Sub

Private Sub BindCarts()
  Me.IssueCart.Form.RecordSource = CartSQL(Me.txtSessionIdIssue, "issue")
  Me.ReturnCart.Form.RecordSource = CartSQL(Me.txtSessionIdReturn, "return")
End Sub

Private Function CartSQL(ByVal sid As String, ByVal cartType As String) As String
  CartSQL = "SELECT * FROM tempCart WHERE SessionId='" & Replace(sid, "'", "''") & _
            "' AND CartType='" & cartType & "' ORDER BY LineNo;"
End Function

Public Function ActiveCartType() As String
  ' Adjust page names to your tab control
  If Me.tabMain.Value = Me.tabMain.Pages("pageIssue").Index Then
    ActiveCartType = "issue"
  Else
    ActiveCartType = "return"
  End If
End Function

Private Sub tabMain_Change()
  Me.txtScan.SetFocus
End Sub

Private Sub txtScan_KeyDown(KeyCode As Integer, Shift As Integer)
  If KeyCode = vbKeyReturn Then
    KeyCode = 0
    modBiz_PdaTran.HandleScan Trim$(Nz(Me.txtScan, "")), ActiveCartType(), Me
    Me.txtScan = vbNullString
  End If
End Sub

Private Sub txtExchangedNo_KeyDown(KeyCode As Integer, Shift As Integer)
  If KeyCode = vbKeyReturn Then
    KeyCode = 0
    ' Same handler: exchange attach uses pending line when chkIsExchange=True
    modBiz_PdaTran.HandleScan Trim$(Nz(Me.txtExchangedNo, "")), "return", Me
  End If
End Sub

Private Sub chkIsExchange_AfterUpdate()
  Me.txtExchangedNo.Enabled = Me.chkIsExchange
  Me.txtExchangedNo.Visible = True
End Sub

Private Sub btnConfirm_Click()
  Dim ct As String
  ct = ActiveCartType()
  If Not modBiz_PdaTran.Confirm(ct) Then Exit Sub

  If ct = "issue" Then
    Me.txtSessionIdIssue = modBiz_Season.GetSessionId("issue")
  Else
    Me.txtSessionIdReturn = modBiz_Season.GetSessionId("return")
  End If
  BindCarts

  If Not Nz(Me.chkKeepInput, True) Then
    Me.cboReturnCondition = "Normal"
    Me.txtRemark = vbNullString
    Me.chkIsExchange = False
    Me.txtExchangedNo = vbNullString
    Me.chkIsLend = False
  End If

  Beep
  Me.txtScan.SetFocus
End Sub

Private Sub btnClear_Click()
  Dim ct As String
  ct = ActiveCartType()
  If Not modUtil_Error.ShowConfirm("Clear current cart?") Then Exit Sub
  modBiz_Season.ResetSession ct
  If ct = "issue" Then
    Me.txtSessionIdIssue = modBiz_Season.GetSessionId("issue")
  Else
    Me.txtSessionIdReturn = modBiz_Season.GetSessionId("return")
  End If
  BindCarts
  Me.txtScan.SetFocus
End Sub

Private Sub Form_KeyDown(KeyCode As Integer, Shift As Integer)
  Select Case KeyCode
    Case vbKeyF2: KeyCode = 0: btnConfirm_Click
    Case vbKeyF4: KeyCode = 0: btnClear_Click
    Case vbKeyEscape: KeyCode = 0: DoCmd.Close acForm, Me.Name
  End Select
End Sub
```

---

## 7. SQL Server SP contract (Return — confirmed)

```text
facprpo.PDA_usp_ReturnDevice
  @AssetTag NVARCHAR(50)
  @ReturnCondition NVARCHAR(20)     -- pass 'normal' | 'maintenance'
  @ReturnRemark NVARCHAR(500) = NULL
  @ReturnedBy NVARCHAR(100)

Device: Status 'In Operation' → 'Spare' (normal) or 'Maintenance' (else)
Loan:   set ReturnedAt, ReturnCondition, ReturnRemark, ReturnedBy
```

Issue SP: set `PROC_ISSUE` + `IssueDeviceOne` params after SSMS `sp_helptext`.

---

## 8. Call sequence (F2 Return with exchange)

```text
btnConfirm_Click
  → modBiz_PdaTran.Confirm("return")
      → ValidateReturnCart
      → modData_PdaTran.ExecCartBySession
          → ReturnDeviceOne(AssetNo, ...)
          → if Exchanged_AssetNo <> "" → IssueDeviceOne(Exchanged_AssetNo, ...)
      → modBiz_Season.ResetSession("return")
  → BindCarts / optional clear inputs
```

---

## 9. Checklist before UAT

- [ ] `modUtil_Config.TestSqlConnection` → OK  
- [ ] `tempCart` columns match subform  
- [ ] Linked tables open (`dbo_PDA_Dim_Device_Detail`, `dbo_PDA_Fact_LoanTransaction`)  
- [ ] `ReturnDeviceOne` single asset OK in Immediate window  
- [ ] Issue SP name/params filled in  
- [ ] Exchange: Spare replacement only  
- [ ] Condition mapped with `MapCondition`  
- [ ] F2 success clears cart and new SessionId  

---

## 10. Immediate window smoke tests

```vba
modUtil_Config.TestSqlConnection
? modData_PdaTran.ReturnDeviceOne("SSA23-002","normal","",Environ("USERNAME"))
? modBiz_PdaTran.Confirm("return")   ' after lines exist in cart
```
