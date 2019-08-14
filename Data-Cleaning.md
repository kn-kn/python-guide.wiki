# Data Cleaning

**[See Jupyter Notebook for this section](https://github.com/kn-kn/python-guide/blob/master/Jupyter%20Notebooks/Data%20Cleaning.ipynb)**

**[Transforming Data Types](https://github.com/kn-kn/python-guide/wiki/Data-Cleaning#transforming-data-types)**
* [Convert non-numeric to numeric - `to_numeric()`](https://github.com/kn-kn/python-guide/wiki/Data-Cleaning#convert-non-numeric-to-numeric)
* [Convert anything to anything - `astype()`](https://github.com/kn-kn/python-guide/wiki/Data-Cleaning#convert-anything-to-anything)

**[Missing Data](https://github.com/kn-kn/python-guide/wiki/Data-Cleaning#missing-data)**
* [Identifying Missing Data - `isnull()`, and `read_csv()` parameter `na_values`](https://github.com/kn-kn/python-guide/wiki/Data-Cleaning#identifying-missing-data)
* [Replace Missing Data with values - `fillna()`, `ffill` and `bfill`](https://github.com/kn-kn/python-guide/wiki/Data-Cleaning#replacing-null--na-with-values)
* [Removing Missing Data - `dropna()`](https://github.com/kn-kn/python-guide/wiki/Data-Cleaning#removing-missing-data-null--na)

**[Deleting / Dropping - `drop()`](https://github.com/kn-kn/python-guide/wiki/Data-Cleaning#deleting--dropping-columns-and-rows)**
* [Dropping columns - `del`, `drop()`](https://github.com/kn-kn/python-guide/wiki/Data-Cleaning#dropping-columns)
* [Dropping rows - `drop()`](https://github.com/kn-kn/python-guide/wiki/Data-Cleaning#dropping-rows)

**[Column Manipulations](https://github.com/kn-kn/python-guide/wiki/Data-Cleaning#column-manipulations)**
* [Rename columns - `rename()`](https://github.com/kn-kn/python-guide/wiki/Data-Cleaning#rename-columns)
* [Dealing with the index - `reset_index()`](https://github.com/kn-kn/python-guide/wiki/Data-Cleaning#dealing-with-the-index)

**[Working with Strings](https://github.com/kn-kn/python-guide/wiki/Data-Cleaning#working-with-strings)**
* [Remove trailing whitespace at the beginning, end, or both sides of your text - `lstrip()`, `rstrip()`, or `strip()`](https://github.com/kn-kn/python-guide/wiki/Data-Cleaning#remove-trailing-whitespace-at-the-beginning-end-or-both-sides-of-your-text-with-lstrip-rstrip-or-strip)
* [Change all letters to lowercase, `lower()`, or uppercase, `upper()`](https://github.com/kn-kn/python-guide/wiki/Data-Cleaning#change-all-letters-to-lowercase-lower-or-uppercase-upper)
* [Check whether elements contains a pattern using `contains()`](https://github.com/kn-kn/python-guide/wiki/Data-Cleaning#check-whether-elements-contains-a-pattern-using-contains)
* [Check whether elements matches a pattern exactly using `match()`](https://github.com/kn-kn/python-guide/wiki/Data-Cleaning#check-whether-elements-matches-a-pattern-exactly-using-match)


Unless specified, the default DataFrame is the following:

`df`

| Country Name | Country Code | Birth rate | Internet users | Income Group        |
|--------------|--------------|------------|----------------|---------------------|
| Aruba        | ABW          | 10.244     | 78.9           | High income         |
| Afghanistan  | AFG          | 35.253     | 5.9            | Low income          |
| Angola       | AGO          | 45.985     | 19.1           | Upper middle income |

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

[`to_numeric()` Documentation](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.to_numeric.html)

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

[`astype()` Documentation](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.astype.html)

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

`mean = df['Revenue'].mean()`\
`df['Revenue'].fillna(mean, inplace=True)`

**Replace missing values with the next or previous value in the dataframe (usually the row above or below).**

`df.fillna(method = 'ffill') - using forward fill`\
`df.fillna(method = 'bfill') - using back fill`

---

### Removing Missing Data (NULL / NA)

**Drop rows that contains at least one missing data in any of its columns**

`df = df.dropna()`

**Drop rows if all cells in the row is missing data**

`df = df.dropna(how='all')`

**Drop a column if they only contain missing values**

`df.dropna(axis=1, how='all')`

## Deleting / Dropping Columns and Rows

### Dropping columns

**Use `del` to drop a single column**

`del df['Country Code']`\
`df`

| Country Name | Birth rate | Internet users | Income Group        |
|--------------|------------|----------------|---------------------|
| Aruba        | 10.244     | 78.9           | High income         |
| Afghanistan  | 35.253     | 5.9            | Low income          |
| Angola       | 45.985     | 19.1           | Upper middle income |

**Use `drop()` to drop one or more columns at once**

`columns_list=['Birth rate', 'Internet users']`\
`df.drop(columns=columns_list, inplace=True)`

| Country Name | Country Code | Income Group        |
|--------------|--------------|---------------------|
| Aruba        | ABW          | High income         |
| Afghanistan  | AFG          | Low income          |
| Angola       | AGO          | Upper middle income |

---

### Dropping rows

**Specify exact row numbers to drop**

`df.drop([0, 2], inplace=True)`\
`df`

| Country Name | Country Code | Birth rate | Internet users | Income Group |
|--------------|--------------|------------|----------------|--------------|
| Afghanistan  | AFG          | 35.253     | 5.9            | Low income   |

**Drop rows containing a specific value or specified condition**

**1. Assigning the result to a variable**\
`df = df.drop(df[df['Internet users'] > 50].index)`

**2. Or dropping in place**\
`df.drop(df[df['Internet users'] > 50].index, inplace=True)`

| Country Name | Country Code | Birth rate | Internet users | Income Group        |
|--------------|--------------|------------|----------------|---------------------|
| Afghanistan  | AFG          | 35.253     | 5.9            | Low income          |
| Angola       | AGO          | 45.985     | 19.1           | Upper middle income |

**Drop all rows that contain a certain strings**

`country_list = ['Aruba', 'Afghanistan']`\
`df = df[~df['Country Name'].isin(country_list)]`

| Country Name | Country Code | Birth rate | Internet users | Income Group        |
|--------------|--------------|------------|----------------|---------------------|
| Angola       | AGO          | 45.985     | 19.1           | Upper middle income |


## Column Manipulations

### Rename columns

Use dictionary key-value pairs to rename your columns. You can either add them to a dictionary or just specify them within `rename()`.

Specify within `rename()`:\
`df = df.rename(columns={'Country Name': 'ABCD', 'Country Code': '_~2~_', 'Birth rate': 'HELLO'})`

OR

Add to dictionary:\
`new_names = {'Country Name': 'ABCD', 'Country Code': '+2~_', 'Birth rate': 'HELLO'}`\
`df.rename(columns=new_names, inplace=True)`

| ABCD        | +2~_ | HELLO  | Internet users | Income Group        |
|-------------|-------|--------|----------------|---------------------|
| Aruba       | ABW   | 10.244 | 78.9           | High income         |
| Afghanistan | AFG   | 35.253 | 5.9            | Low income          |
| Angola      | AGO   | 45.985 | 19.1           | Upper middle income |

---

### Dealing with the index

**Rename values in the index**

`df.rename(index={0: 'wow', 1:'omg', 2: 'unbelievable'}, inplace=True)`\
`df`

|              | Country Name | Country Code | Birth rate | Internet users | Income Group        |
|--------------|--------------|--------------|------------|----------------|---------------------|
| wow          | Aruba        | ABW          | 10.244     | 78.9           | High income         |
| omg          | Afghanistan  | AFG          | 35.253     | 5.9            | Low income          |
| unbelievable | Angola       | AGO          | 45.985     | 19.1           | Upper middle income |

**Reset the index to default**

[`reset_index()` Documentation](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.reset_index.html)

`df.reset_index(drop=True, inplace=True)`

**Move the index into a column and rename it simultaneously**

`df.reset_index().rename(columns={'index':'H3LLO_W0RLD!!'})`

|   | H3LLO_W0RLD!! | Country Name | Country Code | Birth rate | Internet users | Income Group        |
|---|---------------|--------------|--------------|------------|----------------|---------------------|
| 0 | wow           | Aruba        | ABW          | 10.244     | 78.9           | High income         |
| 1 | omg           | Afghanistan  | AFG          | 35.253     | 5.9            | Low income          |
| 2 | unbelievable  | Angola       | AGO          | 45.985     | 19.1           | Upper middle income |

By default, using `reset_index()` will reset the index and the old index will become a new column in your dataframe. If you do not want the old index as a column, then add the `drop=True` parameter to `reset_index()`.

## Working with Strings

[Documentation on working with text data](https://pandas.pydata.org/pandas-docs/stable/user_guide/text.html)

These are just a few of the many ways to work with strings. A quick Google search can aid you in you in your specific situation.

#### Remove trailing whitespace at the beginning, end, or both sides of your text with `lstrip()`, `rstrip()`, or `strip()`

`df['Your_columns'].str.strip()`\
`df['Your_columns'].str.lstrip()`\
`df['Your_columns'].str.rstrip()`

#### Change all letters to lowercase, `lower()`, or uppercase, `upper()`

`df['Your_columns'].str.lower()`\
`df['Your_columns'].str.upper()`

#### Check whether elements contains a pattern using `contains()`

This checks whether the Country Name has a word starts with a "C" in its text:\
`pattern = r'[C][a-z]'`\
`df[df['Country Name'].str.contains(pattern)]`

| Country Name         | Country Code | Birth rate | Internet users | Income Group |
|----------------------|--------------|------------|----------------|--------------|
| Hong Kong SAR, China | HKG          | 7.900      | 74.2000        | High income  |
| Croatia              | HRV          | 9.400      | 66.7476        | High income  |
| Cambodia             | KHM          | 24.462     | 6.8000         | Low income   |
| Macao SAR, China     | MAC          | 11.256     | 65.8000        | High income  |

#### Check whether elements matches a pattern exactly using `match()`

Unlike above, this checks whether the Country Name matches the exact pattern; the beginning of the Country Name **must** start with "C" in its text:\
`pattern = r'[C][a-z]'`\
`df[df['Country Name'].str.match(pattern)]`

| Country Name | Country Code | Birth rate | Internet users | Income Group |
|--------------|--------------|------------|----------------|--------------|
| Croatia      | HRV          | 9.400      | 66.7476        | High income  |
| Cambodia     | KHM          | 24.462     | 6.8000         | Low income   |