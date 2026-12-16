# PDA Return + Exchange — Complete VBA (FrmPDAIssueReturn)

Paste-oriented complete version for:

- Scan Input / Exchanged No mutual lock
- `tempCart` field names from your design
- `AwaitingExchangeAsset` (no false lock on normal return lines)
- F2 Confirm / F4 Clear
- Return + optional Issue replacement

Adjust **control names** and **option group values** to match your form.

---

## A. Form module — `FrmPDAIssueReturn`

```vba
Option Compare Database
Option Explicit

'===== Rename these to your real control names =====
' cmbScanInput, cmbExchangedNo, cboReturnCondition, txtRemark
' fraMode (option group), txtSessionIdReturn (hidden)
' ReturnCart (subform), lblReturnCartCount
' chkKeepInput, btnConfirm, btnClear
'===================================================

Private Const OPT_NONE As Long = 0
Private Const OPT_EXCHANGE As Long = 1
Private Const OPT_LEND As Long = 2

'------------------------------------------------------------------------------
Private Sub Form_Load()
  On Error GoTo ErrHandler

  modBiz_Season.StartSession "issue"
  modBiz_Season.StartSession "return"

  Me.txtSessionIdReturn = modBiz_Season.GetSessionId("return")
  BindReturnCart

  modBiz_PdaTran.AwaitingExchangeAsset = ""
  ApplyReturnScanLocks

  On Error Resume Next
  Me.cmbScanInput.SetFocus
  Exit Sub
ErrHandler:
  modUtil_Error.Show Err.Number, Err.Description, "Form_Load"
End Sub

Private Sub BindReturnCart()
  Me.txtSessionIdReturn = modBiz_Season.GetSessionId("return")
  Me.ReturnCart.Form.RecordSource = _
    "SELECT * FROM tempCart WHERE SessionId='" & _
    Replace(Nz(Me.txtSessionIdReturn, ""), "'", "''") & _
    "' AND CartType='return' ORDER BY CartLineID;"
  RefreshReturnCount
End Sub

Private Sub RefreshReturnCount()
  On Error Resume Next
  Me.lblReturnCartCount = modData_Season.CartLineCount( _
    modBiz_Season.GetSessionId("return"), "return")
End Sub

'------------------------------------------------------------------------------
' Option group: IsExchange / IsLend
'------------------------------------------------------------------------------
Private Sub fraMode_AfterUpdate()
  On Error GoTo ErrHandler

  If Not IsExchangeSelected() Then
    modBiz_PdaTran.AwaitingExchangeAsset = ""
  End If

  ApplyReturnScanLocks
  Exit Sub
ErrHandler:
  modUtil_Error.Show Err.Number, Err.Description, "fraMode_AfterUpdate"
End Sub

Private Function IsExchangeSelected() As Boolean
  IsExchangeSelected = (Nz(Me.fraMode, OPT_NONE) = OPT_EXCHANGE)
End Function

Private Function IsLendSelected() As Boolean
  IsLendSelected = (Nz(Me.fraMode, OPT_NONE) = OPT_LEND)
End Function

Private Function KeepInputOn() As Boolean
  On Error Resume Next
  KeepInputOn = Nz(Me.chkKeepInput, True)
End Function

'------------------------------------------------------------------------------
' Lock matrix
'   not exchange     → Scan ON,  Exchanged hidden/off
'   exchange, idle   → Scan ON,  Exchanged off
'   exchange, waiting→ Scan OFF, Exchanged ON
'------------------------------------------------------------------------------
Public Sub ApplyReturnScanLocks()
  On Error Resume Next

  Dim needEx As Boolean
  Dim waitingEx As Boolean

  needEx = IsExchangeSelected()
  waitingEx = needEx And (Len(modBiz_PdaTran.AwaitingExchangeAsset) > 0)

  Me.cmbExchangedNo.Visible = needEx
  Me.cmbExchangedNo.Enabled = waitingEx
  Me.cmbExchangedNo.Locked = Not waitingEx

  Me.cmbScanInput.Enabled = Not waitingEx
  Me.cmbScanInput.Locked = waitingEx

  If waitingEx Then
    If Me.cmbExchangedNo.Enabled Then Me.cmbExchangedNo.SetFocus
  Else
    If Me.cmbScanInput.Enabled Then Me.cmbScanInput.SetFocus
  End If
End Sub

'------------------------------------------------------------------------------
' Scan Input = device being returned
'------------------------------------------------------------------------------
Private Sub cmbScanInput_AfterUpdate()
  On Error GoTo ErrHandler
  Dim code As String

  code = Trim$(Nz(Me.cmbScanInput, ""))
  If Len(code) = 0 Then Exit Sub

  If Not Me.cmbScanInput.Enabled Then
    modUtil_Error.ShowUser "Please scan replacement into Exchanged No."
    Me.cmbScanInput = Null
    ApplyReturnScanLocks
    Exit Sub
  End If

  modBiz_PdaTran.HandleScan code, "return", Me

  Me.cmbScanInput = Null
  Me.ReturnCart.Requery
  RefreshReturnCount
  ApplyReturnScanLocks
  Exit Sub
ErrHandler:
  Me.cmbScanInput = Null
  modUtil_Error.Show Err.Number, Err.Description, "cmbScanInput_AfterUpdate"
  ApplyReturnScanLocks
End Sub

'------------------------------------------------------------------------------
' Exchanged No = replacement only (never CartAddLine)
'------------------------------------------------------------------------------
Private Sub cmbExchangedNo_AfterUpdate()
  On Error GoTo ErrHandler
  Dim code As String

  code = Trim$(Nz(Me.cmbExchangedNo, ""))
  If Len(code) = 0 Then Exit Sub

  If Not IsExchangeSelected() Then
    modUtil_Error.ShowUser "Select IsExchange? first."
    Me.cmbExchangedNo = Null
    Exit Sub
  End If

  If Not Me.cmbExchangedNo.Enabled Then
    modUtil_Error.ShowUser "Scan the returned device in Scan Input first."
    Me.cmbExchangedNo = Null
    ApplyReturnScanLocks
    Exit Sub
  End If

  modBiz_PdaTran.AttachExchange code, Me

  Me.cmbExchangedNo = Null
  Me.ReturnCart.Requery
  RefreshReturnCount
  ApplyReturnScanLocks
  Exit Sub
ErrHandler:
  Me.cmbExchangedNo = Null
  modUtil_Error.Show Err.Number, Err.Description, "cmbExchangedNo_AfterUpdate"
  ApplyReturnScanLocks
End Sub

'------------------------------------------------------------------------------
' F2 Confirm Return
'------------------------------------------------------------------------------
Private Sub btnConfirm_Click()
  On Error GoTo ErrHandler

  If Len(modBiz_PdaTran.AwaitingExchangeAsset) > 0 Then
    modUtil_Error.ShowUser "Finish exchange: scan replacement into Exchanged No."
    ApplyReturnScanLocks
    Exit Sub
  End If

  If Not modBiz_PdaTran.Confirm("return") Then Exit Sub

  modBiz_PdaTran.AwaitingExchangeAsset = ""
  BindReturnCart
  ApplyReturnScanLocks

  If Not KeepInputOn() Then
    Me.cboReturnCondition = "Normal"
    Me.txtRemark = Null
    Me.fraMode = OPT_NONE
    Me.cmbExchangedNo = Null
  End If

  Beep
  ApplyReturnScanLocks
  Exit Sub
ErrHandler:
  modUtil_Error.Show Err.Number, Err.Description, "btnConfirm_Click"
End Sub

'------------------------------------------------------------------------------
' F4 Clear
'------------------------------------------------------------------------------
Private Sub btnClear_Click()
  On Error GoTo ErrHandler
  If Not modUtil_Error.ShowConfirm("Clear return cart?") Then Exit Sub

  modBiz_Season.ResetSession "return"
  modBiz_PdaTran.AwaitingExchangeAsset = ""
  BindReturnCart
  ApplyReturnScanLocks
  Exit Sub
ErrHandler:
  modUtil_Error.Show Err.Number, Err.Description, "btnClear_Click"
End Sub

Private Sub Form_KeyDown(KeyCode As Integer, Shift As Integer)
  Select Case KeyCode
    Case vbKeyF2
      KeyCode = 0
      btnConfirm_Click
    Case vbKeyF4
      KeyCode = 0
      btnClear_Click
  End Select
End Sub
```

**Subform `ReturnCart` properties**

- `AllowAdditions = False`
- Lock: `Facilities_Asset_No`, `DeviceSN`, `Exchanged_Facilities_Asset_No`, `Exchanged_DeviceID`
- Editable: `ReturnCondition`, `Remark`

---

## B. `modBiz_Season`

```vba
Attribute VB_Name = "modBiz_Season"
Option Explicit

Private m_SessionIssue As String
Private m_SessionReturn As String

Public Sub StartSession(ByVal cartType As String)
  Select Case LCase$(cartType)
    Case "issue"
      m_SessionIssue = modData_Season.NewSessionId()
    Case "return"
      m_SessionReturn = modData_Season.NewSessionId()
    Case Else
      Err.Raise vbObjectError + 1, "modBiz_Season", "Unknown cartType"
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
    Case Else
      Err.Raise vbObjectError + 1, "modBiz_Season", "Unknown cartType"
  End Select
End Function

Public Sub ResetSession(ByVal cartType As String)
  Dim sid As String
  sid = GetSessionId(cartType)
  modData_Season.CartClearSession sid, cartType
  StartSession cartType
End Sub
```

---

## C. `modData_Season` (tempCart)

```vba
Attribute VB_Name = "modData_Season"
Option Explicit

Private Const TBL As String = "tempCart"

Public Function NewSessionId() As String
  Randomize
  NewSessionId = "S" & Format(Now, "yyyymmddhhnnss") & Format(Timer * 1000, "0000")
End Function

Public Function SqlQ(ByVal s As String) As String
  SqlQ = Replace(Nz(s, ""), "'", "''")
End Function

Public Function ToAccessDate(ByVal v As Variant) As Variant
  Dim s As String
  Dim p As Long
  ToAccessDate = Null
  If IsMissing(v) Then Exit Function
  If IsNull(v) Then Exit Function
  If VarType(v) <> vbString And IsDate(v) Then
    ToAccessDate = CDate(v)
    Exit Function
  End If
  s = Trim$(CStr(v))
  If Len(s) = 0 Then Exit Function
  p = InStr(s, ".")
  If p > 0 Then s = Left$(s, p - 1)
  If IsDate(s) Then ToAccessDate = CDate(s)
End Function

Public Function CartLineExists(ByVal sessionId As String, ByVal cartType As String, _
                               ByVal facilitiesAssetNo As String) As Boolean
  CartLineExists = (DCount("*", TBL, _
    "SessionId='" & SqlQ(sessionId) & "' AND CartType='" & SqlQ(cartType) & "' " & _
    "AND Facilities_Asset_No='" & SqlQ(facilitiesAssetNo) & "'") > 0)
End Function

Public Function CartLineCount(ByVal sessionId As String, ByVal cartType As String) As Long
  CartLineCount = Nz(DCount("*", TBL, _
    "SessionId='" & SqlQ(sessionId) & "' AND CartType='" & SqlQ(cartType) & "'"), 0)
End Function

Public Sub CartClearSession(ByVal sessionId As String, Optional ByVal cartType As Variant)
  Dim sql As String
  sql = "DELETE FROM " & TBL & " WHERE SessionId='" & SqlQ(sessionId) & "'"
  If Not IsMissing(cartType) Then
    sql = sql & " AND CartType='" & SqlQ(CStr(cartType)) & "'"
  End If
  CurrentDb.Execute sql, dbFailOnError
End Sub

Public Sub CartAddLine( _
    ByVal sessionId As String, _
    ByVal cartType As String, _
    ByVal facilitiesAssetNo As String, _
    Optional ByVal deviceId As Variant, _
    Optional ByVal deviceSN As String = "", _
    Optional ByVal tm As String = "", _
    Optional ByVal shop As String = "", _
    Optional ByVal siteId As String = "", _
    Optional ByVal dueDate As Variant, _
    Optional ByVal returnCondition As String = "", _
    Optional ByVal remark As String = "", _
    Optional ByVal addedBy As String = "", _
    Optional ByVal issuedAt As Variant, _
    Optional ByVal exchangedFacilitiesAssetNo As String = "", _
    Optional ByVal exchangedDeviceId As Variant)

  Dim db As DAO.Database
  Dim rs As DAO.Recordset
  Dim d As Variant

  Set db = CurrentDb()
  Set rs = db.OpenRecordset(TBL, dbOpenDynaset, dbAppendOnly)

  rs.AddNew
  rs!SessionId = sessionId
  rs!CartType = LCase$(cartType)
  rs!Facilities_Asset_No = facilitiesAssetNo
  rs!DeviceSN = deviceSN
  rs!TM = tm
  rs!Shop = shop
  rs!SiteID = siteId
  rs!ReturnCondition = returnCondition
  rs!Remark = remark
  rs!ScannedAt = Now
  rs!AddedBy = IIf(Len(addedBy) > 0, addedBy, Environ("USERNAME"))
  rs!Exchanged_Facilities_Asset_No = exchangedFacilitiesAssetNo

  If Not IsMissing(deviceId) Then
    If Not IsNull(deviceId) And Len(Nz(deviceId, "")) > 0 Then
      rs!DeviceID = CLng(deviceId)
    End If
  End If

  If Not IsMissing(exchangedDeviceId) Then
    If Not IsNull(exchangedDeviceId) And Len(Nz(exchangedDeviceId, "")) > 0 Then
      rs!Exchanged_DeviceID = CLng(exchangedDeviceId)
    End If
  End If

  d = ToAccessDate(dueDate)
  If Not IsNull(d) Then rs!DueDate = d

  d = ToAccessDate(issuedAt)
  If Not IsNull(d) Then rs!issuedAt = d

  rs.Update
  rs.Close
End Sub

Public Sub CartSetExchange(ByVal sessionId As String, _
                           ByVal returnedAssetNo As String, _
                           ByVal exchangedAssetNo As String, _
                           Optional ByVal exchangedDeviceId As Variant)
  Dim sql As String
  sql = "UPDATE " & TBL & " SET " & _
        "Exchanged_Facilities_Asset_No='" & SqlQ(exchangedAssetNo) & "'"
  If Not IsMissing(exchangedDeviceId) Then
    If Not IsNull(exchangedDeviceId) And Len(Nz(exchangedDeviceId, "")) > 0 Then
      sql = sql & ", Exchanged_DeviceID=" & CLng(exchangedDeviceId)
    End If
  End If
  sql = sql & " WHERE SessionId='" & SqlQ(sessionId) & "'" & _
        " AND CartType='return'" & _
        " AND Facilities_Asset_No='" & SqlQ(returnedAssetNo) & "';"
  CurrentDb.Execute sql, dbFailOnError
End Sub
```

> If your exchange column name is truncated differently in table design, rename `Exchanged_Facilities_Asset_No` everywhere to the exact name.

---

## D. `modBiz_PdaTran`

```vba
Attribute VB_Name = "modBiz_PdaTran"
Option Explicit

Private m_AwaitingExchangeAsset As String
Private Const OPT_EXCHANGE As Long = 1
Private Const OPT_LEND As Long = 2

Public Property Get AwaitingExchangeAsset() As String
  AwaitingExchangeAsset = m_AwaitingExchangeAsset
End Property

Public Property Let AwaitingExchangeAsset(ByVal v As String)
  m_AwaitingExchangeAsset = Trim$(Nz(v, ""))
End Property

Public Sub HandleScan(ByVal raw As String, ByVal cartType As String, _
                      Optional ByVal frm As Access.Form = Nothing)
  On Error GoTo ErrHandler
  Dim code As String
  code = Trim$(Nz(raw, ""))
  If Len(code) = 0 Then Exit Sub

  Select Case LCase$(cartType)
    Case "return"
      ScanReturn code, frm
    Case "issue"
      ScanIssue code, frm
    Case Else
      modUtil_Error.ShowUser "Unknown cart type."
  End Select
  Exit Sub
ErrHandler:
  modUtil_Error.Show Err.Number, Err.Description, "HandleScan"
End Sub

Private Sub ScanReturn(ByVal assetNo As String, ByVal frm As Access.Form)
  Dim sid As String
  Dim rsLoan As DAO.Recordset
  Dim rsDev As DAO.Recordset
  Dim cond As String
  Dim remark As String
  Dim wantEx As Boolean

  sid = modBiz_Season.GetSessionId("return")

  If Len(m_AwaitingExchangeAsset) > 0 Then
    modUtil_Error.ShowUser "Scan replacement into Exchanged No."
    Exit Sub
  End If

  If modData_Season.CartLineExists(sid, "return", assetNo) Then
    modUtil_Error.ShowUser "Already in return cart."
    Exit Sub
  End If

  cond = "Normal"
  remark = vbNullString
  wantEx = False
  If Not frm Is Nothing Then
    cond = Nz(frm!cboReturnCondition, "Normal")
    remark = Nz(frm!txtRemark, "")
    wantEx = (Nz(frm!fraMode, 0) = OPT_EXCHANGE)
    If Nz(frm!fraMode, 0) = OPT_LEND Then
      If Len(remark) > 0 Then remark = remark & " | "
      remark = remark & "IsLend"
    End If
  End If

  Set rsLoan = modData_PdaTran.GetOpenLoan(assetNo)
  If rsLoan.EOF Then
    modUtil_Error.ShowUser "Device not on loan / not In Operation."
    rsLoan.Close
    Exit Sub
  End If

  Set rsDev = modData_PdaTran.GetDeviceDetail(assetNo)
  If rsDev.EOF Then
    modData_Season.CartAddLine sid, "return", assetNo, rsLoan!DeviceId, _
      "", Nz(rsLoan!TM_No, ""), "", "", , cond, remark, Environ("USERNAME"), rsLoan!IssuedAt
  Else
    modData_Season.CartAddLine sid, "return", _
      Nz(rsDev!Facilities_Asset_No, assetNo), _
      FieldLng(rsDev, "DeviceID"), _
      FieldStr(rsDev, "DeviceSN", "SN_No"), _
      Nz(rsLoan!TM_No, ""), _
      FieldStr(rsDev, "Shop"), _
      FieldStr(rsDev, "SiteID"), _
      , cond, remark, Environ("USERNAME"), rsLoan!IssuedAt
    FillDevicePreview frm, rsDev
    rsDev.Close
  End If
  rsLoan.Close

  If wantEx Then
    m_AwaitingExchangeAsset = assetNo
  Else
    m_AwaitingExchangeAsset = ""
  End If
  Beep
End Sub

Public Sub AttachExchange(ByVal exchangedAssetNo As String, ByVal frm As Access.Form)
  On Error GoTo ErrHandler
  Dim sid As String
  Dim returnedAsset As String
  Dim rsSpare As DAO.Recordset

  sid = modBiz_Season.GetSessionId("return")
  exchangedAssetNo = Trim$(Nz(exchangedAssetNo, ""))
  If Len(exchangedAssetNo) = 0 Then Exit Sub

  returnedAsset = m_AwaitingExchangeAsset
  If Len(returnedAsset) = 0 Then
    modUtil_Error.ShowUser "Scan the returned device in Scan Input first."
    Exit Sub
  End If

  If StrComp(returnedAsset, exchangedAssetNo, vbTextCompare) = 0 Then
    modUtil_Error.ShowUser "Replacement cannot be the same device."
    Exit Sub
  End If

  Set rsSpare = modData_PdaTran.GetAvailableDevice(exchangedAssetNo)
  If rsSpare.EOF Then
    modUtil_Error.ShowUser "Replacement must be Spare."
    rsSpare.Close
    Exit Sub
  End If

  modData_Season.CartSetExchange sid, returnedAsset, _
    Nz(FieldStr(rsSpare, "Facilities_Asset_No"), exchangedAssetNo), _
    FieldLng(rsSpare, "DeviceID")

  rsSpare.Close
  m_AwaitingExchangeAsset = ""
  Beep
  Exit Sub
ErrHandler:
  modUtil_Error.Show Err.Number, Err.Description, "AttachExchange"
End Sub

Public Function Confirm(ByVal cartType As String) As Boolean
  On Error GoTo ErrHandler
  Dim sid As String
  Dim who As String

  Confirm = False
  cartType = LCase$(cartType)

  If cartType = "return" And Len(m_AwaitingExchangeAsset) > 0 Then
    modUtil_Error.ShowUser "Finish exchange: scan replacement into Exchanged No."
    Exit Function
  End If

  sid = modBiz_Season.GetSessionId(cartType)
  If modData_Season.CartLineCount(sid, cartType) = 0 Then
    modUtil_Error.ShowUser "Cart is empty."
    Exit Function
  End If

  If cartType = "return" Then
    If Not ValidateReturnCart(sid) Then Exit Function
  End If

  who = modUtil_Config.CurrentWindowsUser()
  If Not modData_PdaTran.ExecCartBySession(sid, cartType, who) Then Exit Function

  modBiz_Season.ResetSession cartType
  m_AwaitingExchangeAsset = ""
  Confirm = True
  Exit Function
ErrHandler:
  modUtil_Error.Show Err.Number, Err.Description, "Confirm/" & cartType
End Function

Private Function ValidateReturnCart(ByVal sessionId As String) As Boolean
  Dim rs As DAO.Recordset
  ValidateReturnCart = False
  Set rs = CurrentDb.OpenRecordset( _
    "SELECT Facilities_Asset_No, ReturnCondition FROM tempCart " & _
    "WHERE SessionId='" & modData_Season.SqlQ(sessionId) & "' AND CartType='return';", _
    dbOpenSnapshot)
  Do While Not rs.EOF
    If Len(Nz(rs!ReturnCondition, "")) = 0 Then
      modUtil_Error.ShowUser "Return Condition required: " & rs!Facilities_Asset_No
      rs.Close
      Exit Function
    End If
    rs.MoveNext
  Loop
  rs.Close
  ValidateReturnCart = True
End Function

Private Sub FillDevicePreview(ByVal frm As Access.Form, ByVal rsDev As DAO.Recordset)
  On Error Resume Next
  If frm Is Nothing Then Exit Sub
  frm!txtAssetNo = FieldStr(rsDev, "Facilities_Asset_No")
  frm!txtSN = FieldStr(rsDev, "DeviceSN", "SN_No")
  frm!txtModel = FieldStr(rsDev, "Model")
  frm!txtSite = FieldStr(rsDev, "SiteID", "Site")
  frm!txtTmId = FieldStr(rsDev, "TM_ID", "TM")
  frm!txtPdaStatus = FieldStr(rsDev, "Status", "PDA_Status")
  ' Add remaining preview controls as needed
End Sub

Private Function FieldStr(ByVal rs As DAO.Recordset, ParamArray names() As Variant) As String
  Dim i As Long
  On Error Resume Next
  For i = LBound(names) To UBound(names)
    FieldStr = Nz(rs.Fields(CStr(names(i))).Value, "")
    If Err.Number = 0 And Len(FieldStr) > 0 Then Exit Function
    Err.Clear
  Next i
  FieldStr = ""
End Function

Private Function FieldLng(ByVal rs As DAO.Recordset, ByVal name As String) As Variant
  On Error Resume Next
  FieldLng = rs.Fields(name).Value
  If Err.Number <> 0 Then FieldLng = Null
End Function

' Keep your real issue implementation here
Private Sub ScanIssue(ByVal assetNo As String, ByVal frm As Access.Form)
  modUtil_Error.ShowUser "ScanIssue not implemented in this paste — keep your existing code."
End Sub
```

---

## E. `modData_PdaTran` (lookups + exec)

```vba
Attribute VB_Name = "modData_PdaTran"
Option Explicit

Private Const PROC_RETURN As String = "facprpo.PDA_usp_ReturnDevice"
Private Const PROC_ISSUE As String = "facprpo.PDA_usp_IssueDevice"  ' verify in SSMS

Public Function GetOpenLoan(ByVal assetNo As String) As DAO.Recordset
  Dim sql As String
  ' Adjust join/column names to your linked tables
  sql = "SELECT d.DeviceID, d.Facilities_Asset_No, lt.LoanId, lt.IssuedAt, lt.TM_No " & _
        "FROM dbo_PDA_Dim_Device_Detail AS d " & _
        "INNER JOIN dbo_PDA_Fact_LoanTransaction AS lt ON lt.DeviceId = d.DeviceID " & _
        "WHERE d.Facilities_Asset_No='" & modData_Season.SqlQ(assetNo) & "' " & _
        "AND d.Status='In Operation' AND lt.ReturnedAt Is Null;"
  Set GetOpenLoan = CurrentDb.OpenRecordset(sql, dbOpenSnapshot)
End Function

Public Function GetAvailableDevice(ByVal assetNo As String) As DAO.Recordset
  Dim sql As String
  sql = "SELECT DeviceID, Facilities_Asset_No, DeviceSN, Status " & _
        "FROM dbo_PDA_Dim_Device_Detail " & _
        "WHERE Facilities_Asset_No='" & modData_Season.SqlQ(assetNo) & "' " & _
        "AND Status='Spare';"
  Set GetAvailableDevice = CurrentDb.OpenRecordset(sql, dbOpenSnapshot)
End Function

Public Function GetDeviceDetail(ByVal assetNo As String) As DAO.Recordset
  Dim sql As String
  sql = "SELECT * FROM dbo_PDA_Dim_Device_Detail " & _
        "WHERE Facilities_Asset_No='" & modData_Season.SqlQ(assetNo) & "';"
  Set GetDeviceDetail = CurrentDb.OpenRecordset(sql, dbOpenSnapshot)
End Function

Public Function MapCondition(ByVal uiValue As String) As String
  Select Case LCase$(Trim$(Nz(uiValue, "normal")))
    Case "normal": MapCondition = "normal"
    Case "maintenance": MapCondition = "maintenance"
    Case Else: MapCondition = LCase$(Trim$(uiValue))
  End Select
End Function

Public Function ReturnDeviceOne(ByVal assetNo As String, ByVal returnCondition As String, _
                                ByVal returnRemark As String, ByVal returnedBy As String) As Boolean
  ReturnDeviceOne = modData_Sql.ExecStoredProc( _
    PROC_RETURN, _
    "@AssetTag", assetNo, _
    "@ReturnCondition", MapCondition(returnCondition), _
    "@ReturnRemark", Nz(returnRemark, ""), _
    "@ReturnedBy", returnedBy)
End Function

Public Function IssueDeviceOne(ByVal assetNo As String, ByVal tmNo As String, _
                               ByVal issueRemark As String, ByVal issuedBy As String) As Boolean
  ' TODO: align @params with real Issue SP
  IssueDeviceOne = modData_Sql.ExecStoredProc( _
    PROC_ISSUE, _
    "@AssetTag", assetNo, _
    "@TM_No", tmNo, _
    "@IssueRemark", Nz(issueRemark, ""), _
    "@IssuedBy", issuedBy)
End Function

Public Function ExecCartBySession(ByVal sessionId As String, ByVal cartType As String, _
                                  ByVal operatorName As String) As Boolean
  On Error GoTo ErrHandler
  Dim rs As DAO.Recordset
  Dim ok As Boolean

  ExecCartBySession = False
  Set rs = CurrentDb.OpenRecordset( _
    "SELECT * FROM tempCart WHERE SessionId='" & modData_Season.SqlQ(sessionId) & "' " & _
    "AND CartType='" & modData_Season.SqlQ(cartType) & "' ORDER BY CartLineID;", _
    dbOpenSnapshot)

  If rs.EOF Then
    rs.Close
    Exit Function
  End If

  Do While Not rs.EOF
    Select Case LCase$(cartType)
      Case "issue"
        ok = IssueDeviceOne(Nz(rs!Facilities_Asset_No, ""), Nz(rs!TM, ""), _
                            Nz(rs!Remark, ""), operatorName)
      Case "return"
        ok = ReturnDeviceOne(Nz(rs!Facilities_Asset_No, ""), _
                             Nz(rs!ReturnCondition, "Normal"), _
                             Nz(rs!Remark, ""), operatorName)
        If ok And Len(Nz(rs!Exchanged_Facilities_Asset_No, "")) > 0 Then
          ok = IssueDeviceOne(Nz(rs!Exchanged_Facilities_Asset_No, ""), _
                              Nz(rs!TM, ""), _
                              "Exchange for " & Nz(rs!Facilities_Asset_No, ""), _
                              operatorName)
        End If
      Case Else
        Err.Raise vbObjectError + 1, , "Unknown cartType"
    End Select

    If Not ok Then
      modUtil_Error.Show 0, modData_Sql.LastSqlError, _
        "ExecCart:" & cartType & ":" & Nz(rs!Facilities_Asset_No, "?")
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
```

---

## F. Flow checklist

1. No Exchange → scan return device(s) → F2  
2. IsExchange → scan returned → Scan locked / Exchanged open → scan Spare → row shows Exchanged_* → F2 (Return then Issue)  
3. Waiting for Exchanged → F2 blocked  
4. F4 clears cart + `AwaitingExchangeAsset`  
5. Subform: no additions; edit Condition/Remark only  

---

## G. Rename checklist before compile

- [ ] `cmbScanInput`, `cmbExchangedNo`, `fraMode` values  
- [ ] `Exchanged_Facilities_Asset_No` exact column name  
- [ ] `GetOpenLoan` / Device Detail column names  
- [ ] `PROC_ISSUE` parameter list from SSMS  
- [ ] Preview control names in `FillDevicePreview`  
