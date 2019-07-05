# Slicing, Filtering and Merging Data

Slicing Data\
Filtering Data\
Merging Data

`import pandas as pd`

**The following table will be used for the examples:**

`df.head(5)`

| Country Name         | Country Code | Birth rate | Internet users | Income Group        |
|----------------------|--------------|------------|----------------|---------------------|
| Aruba                | ABW          | 10.244     | 78.9           | High income         |
| Afghanistan          | AFG          | 35.253     | 5.9            | Low income          |
| Angola               | AGO          | 45.985     | 19.1           | Upper middle income |
| Albania              | ALB          | 12.877     | 57.2           | Upper middle income |
| United Arab Emirates | ARE          | 11.044     | 88.0           | High income         |



## Slicing Data

### Slicing Columns

#### Selecting columns by label (column name):

`df[['Country Name', 'Internet users', 'Income Group']]`

| Country Name         | Internet users | Income Group        |
|----------------------|----------------|---------------------|
| Aruba                | 78.9           | High income         |
| Afghanistan          | 5.9            | Low income          |
| Angola               | 19.1           | Upper middle income |
| Albania              | 57.2           | Upper middle income |
| United Arab Emirates | 88.0           | High income         |

#### Selecting columns by position:
* The iloc indexer for Pandas Dataframes is used for integer-location based indexing / selection by position.

`df.iloc[:, 2] # returns as a series`

| Birth Rate |
|------------|
| 35.253     |
| 45.985     |
| 12.877     |
| 11.044     |

#### Selecting a customized list of columns:

`df.iloc[:, [0,3,4]]`

| Country Name         | Internet users | Income Group        |
|----------------------|----------------|---------------------|
| Aruba                | 78.9           | High income         |
| Afghanistan          | 5.9            | Low income          |
| Angola               | 19.1           | Upper middle income |
| Albania              | 57.2           | Upper middle income |
| United Arab Emirates | 88.0           | High income         |

### Slicing Rows

The loc indexer can be used to either 
* Select rows by label/index 
* Select rows with a boolean / conditional lookup

#### Selecting rows by position:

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

