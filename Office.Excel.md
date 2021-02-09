This section contains all nodes and sub-category that are within the **Office.Excel** category

# Excel

## Excel.WriteExcel
<p align="left">
  <img img src="https://github.com/AectechSG/Aectech-Dynamo-Package/blob/main/.resources/Office.Excel.WriteExcel.PNG?raw=true">
</p>

#### Input
**FilePath** - The file path for the excel to be opened

**WorksheetName** - The worksheet name to be written to, can be a new worksheet name

**Data** - The data to be written to the excel file

**StartRow** - The start row for the data to be written on

**StartColumn** - The start column for the data to be written on

**ClearWorksheet** - To clear the worksheet before writing in new data

**OpenExcel** - To open excel after data are being written

#### Output
**bool** - If the data had been successfully written

#### Additional Function
- NIL

## Excel.ReadExcel
<p align="left">
  <img img src="https://github.com/AectechSG/Aectech-Dynamo-Package/blob/main/.resources/Office.Excel.ReadExcel.PNG?raw=true">
</p>

#### Input
**FilePath** - The file path for the excel to be opened

**WorksheetName** - The worksheet name to be read, can be empty to open all sheet

**ReadAsString** - To read the data as string

#### Output
**ExcelData** - The data read from the excel file

#### Additional Function
- NIL

## Excel.WorksheetAddress
<p align="left">
  <img img src="https://github.com/AectechSG/Aectech-Dynamo-Package/blob/main/.resources/Office.Excel.WorksheetAddress.PNG?raw=true">
</p>

#### Input
**FilePath** - The file path for the excel to be opened

**WorksheetName** - The worksheet name to be read, can be empty to open all sheet

#### Output
**StartRow** - The row that the data starts

**StartColumn** - The column that the data starts

**EndRow** - The row that the data ends

**EndColumn** - The column that the data ends

#### Additional Function
- NIL

## Excel.WorksheetNames
<p align="left">
  <img img src="https://github.com/AectechSG/Aectech-Dynamo-Package/blob/main/.resources/Office.Excel.WorksheetNames.PNG?raw=true">
</p>

#### Input
**FilePath** - The file path for the excel to be opened

#### Output
**WorksheetNames** - All the worksheets' name in the excel workbook

#### Additional Function
- NIL