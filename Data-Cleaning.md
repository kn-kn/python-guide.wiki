**Currently work in progress**

# Data Cleaning

**Table of Contents**

**Transforming Data Types**
* Convert non-numeric to numeric - `to_numeric()`
* Convert anything to anything - `astype()`

**Missing Data**
* Identifying Missing Data (`isnull()`, and `pd.read_csv` parameter `na_values`)
* Replace NULL / NA with values (`fillna()`, `ffill` and `bfill`)
* Removing Missing Data (NULL / NA)

**Deleting / Dropping**
* Dropping columns
* Dropping rows

**Column Manipulations**
* Rename columns
* Dealing with the index

**Working with Strings and Regex**
* Cleaning strings with str()
* Regex



## Transforming Data Types

A great Stack Overflow answer for this topic can be found here: [Link](https://stackoverflow.com/questions/15891038/change-data-type-of-columns-in-pandas)


To view the data types of all the columns in your dataframe, use .dtypes

`df.dtypes`

| Country Name        | object  |
|---------------------|---------|
| Country Code        | object  |
| Birth rate          | float64 |
| Internet users      | float64 |
| Income Group        | object  |
| dtype: object</pre> |         |

---

### Convert non-numeric to numeric

[.to_numeric() Documentation](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.to_numeric.html)

You can safely convert non-numeric types (e.g. strings) to a suitable numeric type.

**Column "Numbers" has mixed strings and numeric values**\
`df`

| Numbers | Names   |
|---------|---------|
| 8     | Canada  |
| 6.0     | USA     |
| 7     | Brazil  |
| 3     | Germany |
| 0.9     | France  |

**Numbers is now a column with all float values**\
`df['Numbers'] = pd.to_numeric(df['Numbers'])`\
`df`

| Numbers | Names   |
|---------|---------|
| 8.0     | Canada  |
| 6.0     | USA     |
| 7.5     | Brazil  |
| 3.0     | Germany |
| 0.9     | France  |

**You can also convert multiple columns as well using the `apply()`.**

`df[['a', 'b']] = df[['a', 'b']].apply(pd.to_numeric)`

---

### Convert Anything to Anything

[astype() Documentation](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.astype.html)

You can convert (almost) any type to (almost) any other type (even if it's not necessarily sensible to do so).

**Convert column "a" to int64 type and "b" to complex type.**
* `df = df.astype({"a": int, "b": complex})`

**Convert column "a" to string.**
* `df['a'] = df['a'].astype(str)`

## Missing Data

### Identifying Missing Data

When you have values in your data that are completely missing, Python will treat them as `NaN`. Example data is shown below:

`df`

| PID         | ST_NUM | ST_NAME    | OWN_OCCUPIED | NUM_BEDROOMS | NUM_BATH | SQ_FT |
|-------------|--------|------------|--------------|--------------|----------|-------|
| 100001000.0 | 104.0  | PUTNAM     | Y            | 3            | 1        | 1000  |
| 100002000.0 | 197.0  | LEXINGTON  | N            | 3            | 1.5      | --    |
| 100003000.0 | NaN    | LEXINGTON  | N            | NaN          | 1        | 850   |
| 100004000.0 | 201.0  | BERKELEY   | 12           | 1            | NaN      | 700   |
| NaN         | 203.0  | BERKELEY   | Y            | 3            | 2        | 1600  |
| 100006000.0 | 207.0  | BERKELEY   | Y            | NaN          | 1        | 800   |
| 100007000.0 | NaN    | WASHINGTON | NaN          | 2            | HURLEY   | 950   |
| 100008000.0 | 213.0  | TREMONT    | Y            | 1            | 1        | NaN   |
| 100009000.0 | 215.0  | TREMONT    | Y            | na           | 2        | 1800  |

The `isnull()` function allows you to see which data points Python identifies as missing data. This function works really well when chained with other functions.

`df.isnull()`

| PID | PID   | ST_NUM | ST_NAME | OWN_OCCUPIED | NUM_BEDROOMS | NUM_BATH | SQ_FT |
|-----|-------|--------|---------|--------------|--------------|----------|-------|
| 0   | False | False  | False   | False        | False        | False    | False |
| 1   | False | False  | False   | False        | False        | False    | _**False**_ |
| 2   | False | True   | False   | False        | True         | False    | False |
| 3   | False | False  | False   | False        | False        | True     | False |
| 4   | True  | False  | False   | False        | False        | False    | False |
| 5   | False | False  | False   | False        | True         | False    | False |
| 6   | False | True   | False   | True         | False        | False    | False |
| 7   | False | False  | False   | False        | False        | False    | True  |
| 8   | False | False  | False   | False        | _**False**_       | False    | False |

However notice that Python doesn't recognize every instance of missing data. It did not recognize:

* "na" in column `NUM_BEDROOMS`
* "---" in column `SQ_FT`

You can create a list of different values that can be intepreted as missing values types and add the parameter `na_values` into `pd.read_csv()`.

`missing_values_list = ["na", "n/a", "---"]`\
`df = pd.read_csv("My_Data.csv", na_values = missing_values_list)`

---

### Replacing NULL / NA with values

**Replace missing values of a specific column with a single value.**

`df['Column_Name'].fillna(125, inplace=True)`

**Replace missing values of a specific column with the average of the same column**

`median = df['Revenue'].median()`\
`df['Revenue'].fillna(median, inplace=True)`

**Replace missing values with the next or previous value in the dataframe (usually the row above or below).**

`df.fillna(method = 'ffill') - using forward fill`\
`df.fillna(method = 'bfill') - using back fill`



### Removing Missing Data (NULL / NA)

