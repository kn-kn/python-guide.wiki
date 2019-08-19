# Slicing, Filtering and Merging Data

[See Jupyter Notebook for this section](https://github.com/kn-kn/python-guide/blob/master/Jupyter%20Notebooks/Python%20Guide%20-%20Slicing%2C%20Filtering%2C%20and%20Merging%20Data.ipynb)

**[Slicing Data](https://github.com/kn-kn/python-guide/wiki/Slicing%2C-Filtering%2C-and-Merging#slicing-data)**
* [Selecting columns by label (column name)](https://github.com/kn-kn/python-guide/wiki/Slicing%2C-Filtering%2C-and-Merging#selecting-columns-by-label-column-name)
* [Selecting columns by position - `iloc`](https://github.com/kn-kn/python-guide/wiki/Slicing%2C-Filtering%2C-and-Merging#selecting-columns-by-position)
* [Selecting a customized list of columns](https://github.com/kn-kn/python-guide/wiki/Slicing%2C-Filtering%2C-and-Merging#selecting-a-customized-list-of-columns)
* [Selecting rows by position - `loc`](https://github.com/kn-kn/python-guide/wiki/Slicing%2C-Filtering%2C-and-Merging#selecting-rows-by-position)
* [Selecting rows by boolean conditions](https://github.com/kn-kn/python-guide/wiki/Slicing%2C-Filtering%2C-and-Merging#selecting-rows-by-boolean-conditions)
* [Slicing on Multiple Parameters](https://github.com/kn-kn/python-guide/wiki/Slicing%2C-Filtering%2C-and-Merging#slicing-on-multiple-parameters)

**[Filtering Data](https://github.com/kn-kn/python-guide/wiki/Slicing%2C-Filtering%2C-and-Merging#filtering-data)**
* [Selecting rows whose column values is not NA/ NaN - `notnull()`](https://github.com/kn-kn/python-guide/wiki/Slicing%2C-Filtering%2C-and-Merging#selecting-rows-whose-column-values-is-not-na-nan)
* [Selecting rows where column value is one of the following: "x", "y" or "z" (a list) - `isin()`](https://github.com/kn-kn/python-guide/wiki/Slicing%2C-Filtering%2C-and-Merging#selecting-rows-where-column-value-is-one-of-the-following-x-y-or-z-a-list)

**[Merging Dataframes (Dataframe concatenation and SQL joins)](https://github.com/kn-kn/python-guide/wiki/Slicing%2C-Filtering%2C-and-Merging#merging-dataframes-dataframe-concatenation-and-sql-joins)**
* [Dataframe concatenation - `concat()`](https://github.com/kn-kn/python-guide/wiki/Slicing%2C-Filtering%2C-and-Merging#dataframe-concatenation)
* [Join two dataframes along rows](https://github.com/kn-kn/python-guide/wiki/Slicing%2C-Filtering%2C-and-Merging#join-two-dataframes-along-rows)
* [Join two dataframes along columns](https://github.com/kn-kn/python-guide/wiki/Slicing%2C-Filtering%2C-and-Merging#join-two-dataframes-along-columns)
* [Dataframe Merging (SQL Joins) - `merge()`](https://github.com/kn-kn/python-guide/wiki/Slicing%2C-Filtering%2C-and-Merging#dataframe-merging-sql-joins)
* [Merge with Inner Join](https://github.com/kn-kn/python-guide/wiki/Slicing%2C-Filtering%2C-and-Merging#merge-with-inner-join)
* [Merge with Right Join](https://github.com/kn-kn/python-guide/wiki/Slicing%2C-Filtering%2C-and-Merging#merge-with-right-join)

**The following tables will be used for the majority of the examples below:**

`df.head(5)`

| Country Name         | Country Code | Birth rate | Internet users | Income Group        |
|----------------------|--------------|------------|----------------|---------------------|
| Aruba                | ABW          | 10.244     | 78.9           | High income         |
| Afghanistan          | AFG          | 35.253     | 5.9            | Low income          |
| Angola               | AGO          | 45.985     | 19.1           | Upper middle income |
| Albania              | ALB          | 12.877     | 57.2           | Upper middle income |
| United Arab Emirates | ARE          | 11.044     | 88.0           | High income         |

`df_a`

| subject_id | first_name | last_name | 
|------------|------------|-----------|
| 1          | Alex       | Anderson  |
| 2          | Amy        | Ackerman  |
| 3          | Allen      | Ali       |
| 4          | Alice      | Aoni      |

`df_b`

| subject_id | first_name | last_name |
|------------|------------|-----------|
| 4          | Billy      | Bonder    |
| 5          | Brian      | Black     |
| 6          | Bran       | Balwner   |
| 7          | Bryce      | Brice     |
| 8          | Betty      | Btisan    |


## Slicing Data

### Slicing Columns

#### Selecting columns by label (column name)

`df[['Country Name', 'Internet users', 'Income Group']]`

| Country Name         | Internet users | Income Group        |
|----------------------|----------------|---------------------|
| Aruba                | 78.9           | High income         |
| Afghanistan          | 5.9            | Low income          |
| Angola               | 19.1           | Upper middle income |
| Albania              | 57.2           | Upper middle income |
| United Arab Emirates | 88.0           | High income         |

#### Selecting columns by position
* The `iloc` indexer for Pandas Dataframes is used for integer-location based indexing / selection by position.

`df.iloc[:, 2] # returns as a series`

| Birth Rate |
|------------|
| 35.253     |
| 45.985     |
| 12.877     |
| 11.044     |

#### Selecting a customized list of columns

`df.iloc[:, [0,3,4]]`

| Country Name         | Internet users | Income Group        |
|----------------------|----------------|---------------------|
| Aruba                | 78.9           | High income         |
| Afghanistan          | 5.9            | Low income          |
| Angola               | 19.1           | Upper middle income |
| Albania              | 57.2           | Upper middle income |
| United Arab Emirates | 88.0           | High income         |

### Slicing Rows

The `loc` indexer can be used to either 
* Select rows by label/index 
* Select rows with a boolean / conditional lookup

#### Selecting rows by position

`df.loc[55:57]`

| Country Name | Country Code | Birth rate | Internet users | Income Group        |
|--------------|--------------|------------|----------------|---------------------|
| Ethiopia     | ETH          | 32.925     | 1.9000         | Low income          |
| Finland      | FIN          | 10.700     | 91.5144        | High income         |
| Fiji         | FJI          | 20.463     | 37.1000        | Upper middle income |


#### Selecting rows by boolean conditions

`df.loc[df['Country Name'] == 'Canada']`

| Country Name | Country Code | Birth rate | Internet users |
|--------------|--------------|------------|----------------|
| Canada       | CAN          | 10.9       | 85.8           |

`df.loc[df['Birth rate'] > 45]`

| Country Name | Country Code | Birth rate | Internet users | Income Group        |
|--------------|--------------|------------|----------------|---------------------|
| Angola       | AGO          | 45.985     | 19.1           | Upper middle income |
| Niger        | NER          | 49.661     | 1.7            | Low income          |
| Chad         | TCD          | 45.745     | 2.3            | Low income          |



### Slicing on Multiple Parameters

`df[(df['Birth rate'] > 35) & (df['Internet users'] > 19)]`

| Country Name | Country Code | Birth rate | Internet users | Income Group        |
|--------------|--------------|------------|----------------|---------------------|
| Angola       | AGO          | 45.985     | 19.1           | Upper middle income |
| Kenya        | KEN          | 35.194     | 39.0           | Lower middle income |
| Nigeria      | NGA          | 40.045     | 38.0           | Lower middle income |


`df.loc[15:17, ['Country Name', 'Country Code']] # selects row 14,15,16 and the 2 columns specified`

| Country Name | Country Code |
|--------------|--------------|
| Bangladesh   | BGD          |
| Bulgaria     | BGR          |
| Bahrain      | BHR          |

## Filtering Data

### Selecting rows whose column values is not NA/ NaN

`df[df.notnull()]`

### Selecting rows where column value is one of the following: "x", "y" or "z" (a list)

`country_list = ['Canada', 'Japan', 'South Africa', 'Germany']`\
`df[df['Country Name'].isin(country_list)]`

| Country Name | Country Code | Birth rate | Internet users | Income Group        |
|--------------|--------------|------------|----------------|---------------------|
| Canada       | CAN          | 10.90      | 85.80          | High income         |
| Germany      | DEU          | 8.50       | 84.17          | High income         |
| Japan        | JPN          | 8.20       | 89.71          | High income         |
| South Africa | ZAF          | 20.85      | 46.50          | Upper middle income |


## Merging Dataframes (Dataframe concatenation and SQL joins)

### Dataframe concatenation

#### Join two dataframes along rows

`pd.concat([df_a, df_b])`

| subject_id | first_name | last_name |
|------------|------------|-----------|
| 1          | Alex       | Anderson  |
| 2          | Amy        | Ackerman  |
| 3          | Allen      | Ali       |
| 4          | Alice      | Aoni      |
| 5          | Ayoung     | Atiches   |
| 4          | Billy      | Bonder    |
| 5          | Brian      | Black     |
| 6          | Bran       | Balwner   |
| 7          | Bryce      | Brice     |
| 8          | Betty      | Btisan    |

#### Join two dataframes along columns

`pd.concat([df_a, df_b], axis = 1)`

| subject_id | first_name | last_name | subject_id | first_name | last_name |
|------------|------------|-----------|------------|------------|-----------|
| 1          | Alex       | Anderson  | 4          | Billy      | Bonder    |
| 2          | Amy        | Ackerman  | 5          | Brian      | Black     |
| 3          | Allen      | Ali       | 6          | Bran       | Balwner   |
| 4          | Alice      | Aoni      | 7          | Bryce      | Brice     |
| 5          | Ayoung     | Atiches   | 8          | Betty      | Btisan    |

### Dataframe Merging (SQL Joins)

The Pandas `merge()` function works very similar to SQL joins.

[`merge()` Documentation](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.merge.html)

The function takes the following parameters:
`merge(left_df, right_df, how='method', left_on='column_name', right_on='column_name')`

Where:

* **`left_df`**: Your left dataframe
* **`right_df`**: Your right dataframe
* **`how`**: The type of join you want to do (left, right, outer, inner)
* **`left_on`**: The column on your left dataframe to join on
* **`right_on`**: The column on your right dataframe to join on
* OPTIONAL: If the columns you are joining on have the same name, you can use `on` by itself instead of `left_on` and `right_on`

#### Merge with Inner Join

`pd.merge(df_a, df_b, on='subject_id', how='inner')`

| subject_id | first_name_x | last_name_x | first_name_y | last_name_y |
|------------|--------------|-------------|--------------|-------------|
| 4          | Alice        | Aoni        | Billy        | Bonder      |
| 5          | Ayoung       | Atiches     | Brian        | Black       |

#### Merge with Right Join

`pd.merge(df_a, df_b, on='subject_id', how='right')`

| subject_id | first_name_x | last_name_x | first_name_y | last_name_y |
|------------|--------------|-------------|--------------|-------------|
| 4          | Alice        | Aoni        | Billy        | Bonder      |
| 5          | Ayoung       | Atiches     | Brian        | Black       |
| 6          | NaN          | NaN         | Bran         | Balwner     |
| 7          | NaN          | NaN         | Bryce        | Brice       |
| 8          | NaN          | NaN         | Betty        | Btisan      |