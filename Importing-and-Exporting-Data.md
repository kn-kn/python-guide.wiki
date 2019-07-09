# Importing and Exporting Data


[Documentation for pd.read_excel()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_excel.html)\
[Documentation for pd.read_csv()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html)


**Table of Contents**

* Importing Excel and CSV files into Python
* Specifying Additional Parameters when Importing
* Dates
* Selecting a specific Excel Sheet to Parse
* Skipping the First Row of Data

* Exporting Dataframes out of Python
* Exporting Multiple Dataframes into a single Excel File


## Importing Excel and CSV files into Python

`import pandas as pd`

If your file is in the following folder path: `C:/Desktop/My_File.xlsx`

**Importing an Excel File**
`df = pd.read_excel("C:/Desktop/My_File.xlsx")`

**Importing a CSV File**
`df = pd.read_csv("C:/Desktop/My_File.xlsx")`


### Specifying Additional Parameters when Importing

Additionally, depending on your file, you may want to add extra parameters. You can add multiple parameters within the function if you need to use more than one.


#### Dates

If your data has dates in its columns, then use `parse_dates`.

`df = pd.read_csv("C:/Desktop/My_File.csv", parse_dates=['Column_Name'])`

#### Selecting a specific Excel Sheet to Parse

If you want to specify which sheet to read (defaults to the first sheet in the file), use `sheet_name`.

`df = pd.read_excel("C:/Desktop/My_File.xlsx", sheet_name="My_Sheet_Name")`

#### Skipping the First Row of Data

In the event you want to skip the first 'n' rows of data, use `skiprows`.

`df = pd.read_csv("C:/Desktop/My_File.xlsx", skiprows = 1)`

## Exporting Dataframes out of Python



1. To export a Dataframe, use `pd.ExcelWriter()` and specify the Excel file name you want to call your file. Place this function into a variable. Below, we used `writer` as the variable name.
2. Use the `to_excel()` function with your variable in step 1) as one of the parameters. Optionally, you can specify the sheet name if you wish by adding the parameter `sheet_name`.
3. Once you have completed all the additional parameters and settings, use `save()` to generate the file.

The code for the steps above is the following:

1. `writer = pd.ExcelWriter("My_Excel_File.xlsx")`
2. `df.to_excel(writer, sheet_name= 'Your_Sheet')`
3. `writer.save()`

