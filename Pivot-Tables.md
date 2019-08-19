**Current work in progress!**

# Pivot Tables

**Preface**
* Anatomy of the `pivot_table()` command
* Calculating count, distinct count, sum, and mean with `aggfunc`
* Adding multiple indices and values
* Multiple `aggfunc` variables

**Chaining Commands**
* Changing the index into columns - `reset_index()`
* Renaming column names - `rename()`


## Preface

The `pivot_table()` function on Pandas is very similar to other pivot tables found on other software like Microsoft Excel. [Practical Business Python](https://pbpython.com) provides a very simple guide to using the command. This section is inspired from their site, so credits to them!

This section uses [this file](https://pbpython.com/extras/sales-funnel.xlsx) found on the Practical Business Python site.

This page loosely follows this [guide](https://pbpython.com/pandas-pivot-table-explained.html).

---

### Anatomy of the `pivot_table()` command

[Documentation for `Pivot_Table()`](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.pivot_table.html)

`pivot_table()` has a lot of optional parameters that can be added but we will be focusing only on a few. The list of parameters are the more common ones you'll most likely use.

`pd.pivot_table(data, index=[], columns=[], values=[], aggfunc={}, fill_values=0, margins=False, margins_name=False, dropna=False)`

* **data**: the data for the pivot table, most likely a dataframe
* **index**: the index of your dataframe; i.e. the rows
* **columns**: the columns of your dataframe (note this is optional)
* **values**: the columns you want to run aggregate commands like sum or mean
* **aggfunc**: where you specify your aggregate commands
* **fill_values**: what to fill missing values with
* **margins**: if you want totals
* **margins_name**: the name of your totals row, if it exists
* **dropna**: ignore columns that are completely NaN

![Anatomy of Pivot Table](https://pbpython.com/images/pivot-table-datasheet.png)

---

### Calculating count, distinct count, sum, and mean with `aggfunc`