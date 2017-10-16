`
Sub Resultados()
'
' Resultados Macro
' Macro grabada el 06/07/2016 por oem
'

'
Dim hojas, i, fila As Integer

hojas = Sheets.Count
fila = 1
Sheets(1).Select
Sheets("Sheet1").Select
    Sheets.Add
    ActiveSheet.Name = "Resultados"


For i = 1 To hojas

    Sheets(i + 1).Select
    Range("B6").Select
    Selection.Copy
    Sheets("Resultados").Select
    Cells(fila, 1).Select
    Selection.PasteSpecial Paste:=xlPasteValues, Operation:=xlNone, SkipBlanks _
        :=False, Transpose:=False
        
    Sheets(i + 1).Select
    Range("B1").Select
    Sheets(i + 1).Select
    Range("D7:I7").Select
    If Selection.End(xlDown).Row > 60000 Then
        Range("D7:I7").Select
    Else
        Range("D7:I7").Select
        Range(Selection, Selection.End(xlDown)).Select
    End If
    
    Application.CutCopyMode = False
    Selection.Copy
    Sheets("Resultados").Select
    Cells(fila, 2).Select
    ActiveSheet.Paste
    Cells(fila, 1).Select
    Selection.Copy
    Cells(fila, 2).Select
    If Selection.End(xlDown).Row > 60000 Then
        Cells(fila + 1, 1).Select
    Else
        Selection.End(xlDown).Select
        ActiveCell.Offset(0, -1).Select
        Range(Selection, Selection.End(xlUp)).Select
        ActiveSheet.Paste
        Selection.End(xlDown).Select
        ActiveCell.Offset(1, 0).Select
    End If
    
    
    fila = ActiveCell.Row
    

Next


End Sub


`