Declare a global variable

    Public gUserName As String = ""

Hit the appropriate API

    Declare Function GetUserName Lib "advapi32.dll" Alias "GetUserNameA" (ByVal lpBuffer As String, ByRef nSize As Integer) As Integer

Retrieve the name in our public custom function


    Public Function GetUser() As String
        Dim Ret As Integer
        Dim Buffer As String
        Buffer = New String(CChar(" "), 25)
        Ret = GetUserName(Buffer, 25)
        GetUser = UCase(Microsoft.VisualBasic.Left(Buffer, InStr(Buffer, Chr(0)) - 1))
    End Function
