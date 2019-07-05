Importing Excel and CSV files can be done with the following:

[Pandas Documentation](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_excel.html)

`import pandas as pd`

`df = pd.read_excel("Your_File_Path/Excel_File.xlsx")`\
`df = pd.read_csv("Your_File_Path/CSV_File.csv")`

Additionally, depending on your file, you may want to add extra parameters.

If you want to specify which sheet to read (defaults to the first sheet in the file), add the sheet_name parameter.

`df = pd.read_excel(sheet_name="My_Sheet_Name", "Your_File_Path/Excel_File.xlsx")`


