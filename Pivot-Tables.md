# Pivot Tables

[Link to Jupyter Notebook for this section](https://github.com/kn-kn/python-guide/blob/master/Jupyter%20Notebooks/Pivot%20Tables.ipynb)


[**Preface**](https://github.com/kn-kn/python-guide/wiki/Pivot-Tables#preface)
* [Anatomy of the `pivot_table()` command](https://github.com/kn-kn/python-guide/wiki/Pivot-Tables#anatomy-of-the-pivot_table-command)

[**Calculating count, distinct count, sum, and mean with `aggfunc`**](https://github.com/kn-kn/python-guide/wiki/Pivot-Tables#calculating-count-distinct-count-sum-and-mean-with-aggfunc)
* [Single Aggregation]( https://github.com/kn-kn/python-guide/wiki/Pivot-Tables#single-aggregation)
* [Multiple Aggregations]( https://github.com/kn-kn/python-guide/wiki/Pivot-Tables#multiple-aggregations)
* [Adding multiple indices, columns, and values](https://github.com/kn-kn/python-guide/wiki/Pivot-Tables#adding-multiple-indices-columns-and-values)
* [Using `fill_value` to replace `NaN`](https://github.com/kn-kn/python-guide/wiki/Pivot-Tables#using-fill_value-to-replace-nan)
* [Adding totals to your table using `margins`](https://github.com/kn-kn/python-guide/wiki/Pivot-Tables#adding-totals-to-your-table-using-margins)
* [Multiple `aggfunc` variables](https://github.com/kn-kn/python-guide/wiki/Pivot-Tables#multiple-aggfunc-variables)

[**Chaining Commands**](https://github.com/kn-kn/python-guide/wiki/Pivot-Tables#chaining-commands)
* [Changing the index into columns - `reset_index()`](https://github.com/kn-kn/python-guide/wiki/Pivot-Tables#changing-the-index-into-columns---reset_index)
* [Renaming column names - `rename()`](https://github.com/kn-kn/python-guide/wiki/Pivot-Tables#renaming-column-names---rename)


## Preface

The `pivot_table()` function on Pandas is very similar to other pivot tables found on other software like Microsoft Excel. [Practical Business Python](https://pbpython.com) provides a very simple guide to using the command. This section is inspired from their site, so credits to them!

This page uses [this file](https://pbpython.com/extras/sales-funnel.xlsx) found on the Practical Business Python site. A preview is shown below.

`df.head(5)`

| Account | Name                         | Rep           | Manager      | Product     | Quantity | Price | Status    |
|---------|------------------------------|---------------|--------------|-------------|----------|-------|-----------|
| 714466  | Trantow-Barrows              | Craig Booker  | Debra Henley | CPU         | 1        | 30000 | presented |
| 714466  | Trantow-Barrows              | Craig Booker  | Debra Henley | Software    | 1        | 10000 | presented |
| 714466  | Trantow-Barrows              | Craig Booker  | Debra Henley | Maintenance | 2        | 5000  | pending   |
| 737550  | Fritsch, Russel and Anderson | Craig Booker  | Debra Henley | CPU         | 1        | 35000 | declined  |
| 146832  | Kiehn-Spinka                 | Daniel Hilton | Debra Henley | CPU         | 2        | 65000 | won       |

This page loosely follows this [guide](https://pbpython.com/pandas-pivot-table-explained.html).

---

### Anatomy of the `pivot_table()` command

[Documentation for `Pivot_Table()`](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.pivot_table.html)

`pivot_table()` has a lot of optional parameters that can be added but we will be focusing only on a few. The list of parameters below are the more common ones you'll most likely use.

`pd.pivot_table(data, index=[], columns=[], values=[], aggfunc={}, fill_values=0, margins=False, margins_name=False, dropna=False)`

* **data**: the data for the pivot table, most likely a dataframe
* **index**: the index of your dataframe; i.e. the rows
* **columns**: the columns of your dataframe (note this is optional)
* **values**: the columns you want to run aggregate commands like sum or mean
* **aggfunc**: where you specify your aggregate commands
* **fill_values**: what to fill missing values with
* **margins**: if you want totals
* **margins_name**: the name of your totals row/column, if it exists
* **dropna**: ignore columns that are completely NaN

![Anatomy of Pivot Table](https://pbpython.com/images/pivot-table-datasheet.png)

## Calculating count, distinct count, sum, and mean with `aggfunc`

The following are the `aggfunc` commands for each aggregation:

* **Count**: `len`
* **Distinct Count**: `lambda x: len(x.unique())`
* **Sum**: `np.sum`
* **Mean**: `np.mean`

### Single Aggregation

Here is an example of using `np.sum` to find the total price for each firm:

![Sum](https://raw.githubusercontent.com/kn-kn/python-guide/master/Pivot%20Tables%20Guide/Sum.PNG)

Here is an example of using `lambda x: len(x.unique())` to find the number of unique firms who bought each product:

![Distinct Count](https://raw.githubusercontent.com/kn-kn/python-guide/master/Pivot%20Tables%20Guide/Distinct%20Count.PNG)

### Multiple Aggregations

You can add multiple aggregations to calculate more than one metric at a time. Below we have sum, mean, and count:

![Multiple Aggregations](https://raw.githubusercontent.com/kn-kn/python-guide/master/Pivot%20Tables%20Guide/Multiple%20Aggregations.PNG)

### Adding multiple indices, columns, and values

You can add columns using the parameter `columns=` to further split your data:

![Add Column](https://raw.githubusercontent.com/kn-kn/python-guide/master/Pivot%20Tables%20Guide/Adding%20column.PNG)

---

### Using `fill_value` to replace `NaN`

The NaN makes it very hard to read. We can add the `fill_value` parameter to specify what NaN should be replaced with. Lets replace them with blanks:

![Fill Value](https://raw.githubusercontent.com/kn-kn/python-guide/master/Pivot%20Tables%20Guide/Fill%20Value.PNG)

Sometimes you have to move your columns and indices around in order for your table to make sense. If we move our column into the index, it considerably improves comprehensibility of our table:

![Move to Index](https://raw.githubusercontent.com/kn-kn/python-guide/master/Pivot%20Tables%20Guide/Move%20to%20Index.PNG)

---

### Adding totals to your table using `margins`

You can easily sum up the rows or columns of your pivot table by adding the parameter `margins=True`:

![Margins](https://raw.githubusercontent.com/kn-kn/python-guide/master/Pivot%20Tables%20Guide/Margins.PNG)

### Multiple `aggfunc` variables

If you leave `aggfunc` as a list, it'll apply every single aggregation to all your values. If you want to specific which aggregation belongs to which value, use a dictionary {} instead.

Below, we specify to calculate the mean only on price and sum only on quantity.

![Multi Aggfunc](https://raw.githubusercontent.com/kn-kn/python-guide/master/Pivot%20Tables%20Guide/Multiple%20aggfunc.PNG)

## Chaining Commands

You can also chain other panda commands onto your pivot table. This can easily allow you to customize your pivot table all in a single statement.

---

### Changing the index into columns - `reset_index()`

By default, index values remain in the index. You can call `reset_index()` to set them as columns instead. This may result in more legibility depending on your situation.

![Reset Index](https://raw.githubusercontent.com/kn-kn/python-guide/master/Pivot%20Tables%20Guide/Reset%20Index.PNG)

---

### Renaming column names - `rename()`

Rename columns by adding `rename()` to your statement.

![Rename](https://raw.githubusercontent.com/kn-kn/python-guide/master/Pivot%20Tables%20Guide/Rename.PNG)