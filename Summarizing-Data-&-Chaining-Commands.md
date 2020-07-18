# Summarizing Data & Chaining Commands

[**Jupyter Notebook Link**](https://github.com/kn-kn/python-guide/blob/master/Jupyter%20Notebooks/Summarizing%20Data.ipynb)

[**Basic Summary Commands**](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#basic-summary-commands)
* [Count rows, count non-NA values - `len()` and `count()`](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#count-rows-count-non-na-values)
* [Maximum, mean, median, and sum of a column - `max()`, `mean()`, `median()`, and `sum()`](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#maximum-mean-median-and-sum-of-a-column)
* [Summary Statistics - `describe()`](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#summary-statistics)


[**Grouping Columns - `groupby()`**](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#grouping-columns---groupby)
* [Count number of occurrences of each item in a column - `value_counts()`](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#count-number-of-occurrences-of-each-item-in-a-column---value_counts)
* [Grouping 2 columns and count number of occurrences of each group](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#grouping-2-columns-and-count-number-of-occurrences-of-each-group)
* [Grouping 2 columns and finding the mean of another column](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#grouping-2-columns-and-finding-the-mean-of-another-column)
* [Returning results as a dataframe rather than a series](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#returning-results-as-a-dataframe-rather-than-a-series)
* [Returning the index as columns instead of an index](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#returning-the-index-as-columns-instead-of-an-index)

[**Aggregating Columns - `agg()`**](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#aggregating-columns---agg)
* [Grouping 2 columns and using `agg` to count number of occurrences of each group](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#grouping-2-columns-and-using-agg-to-count-number-of-occurrences-of-each-group)
* [Grouping 2 columns and counting the number of **distinct** occurrences in each group](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#grouping-2-columns-and-counting-the-number-of-distinct-occurrences-in-each-group)
* [Group 2 columns, count distinct number of items, and rename a column](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#group-2-columns-count-distinct-number-of-items-and-rename-a-column)
* [Group 2 columns, calculate mean of another based on a single distinct customer](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#group-2-columns-calculate-mean-of-another-based-on-a-single-distinct-customer)

[**Using Multiple `agg()` Variables**](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#using-multiple-agg-variables)
* [Group 2 columns, then count distinct and calculate mean of different columns](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#group-2-columns-then-count-distinct-and-calculate-mean-of-different-columns)
* [Calculate multiple aggregations on a single column](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#calculate-multiple-aggregations-on-a-single-column)

[**Chaining Commands - Putting it All Together**](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#method-chaining---putting-it-all-together)
* [Preface](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#preface)
* [All-in-One: Group 2 columns, index as a column, calculate mean, rename a column for a single distinct user](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#all-in-one-group-2-columns-index-as-a-column-calculate-mean-rename-a-column-for-a-single-distinct-user)
* [All-in-One: Slicing for a group of specific users](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#all-in-one-slicing-for-a-group-of-specific-users)

[**Swapping Columns and Rows**](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#swapping-columns-and-rows)
* [Turning index values into column names - `unstack()`](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#turning-index-values-into-column-names---unstack)
* [Turning columns names into index names - `stack()`](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#turning-columns-names-into-index-names---stack)
* [Transpose](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#transpose)

[**Grouping by Time - `resample()`**](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-&-Chaining-Commands#grouping-by-time---resample)

[**Create Groups using `pd.cut()`**](https://github.com/kn-kn/python-guide/wiki/Summarizing-Data-%26-Chaining-Commands/#create-groups-using-pdcut)

This section uses the [Phone Data File](https://github.com/kn-kn/python-guide/blob/master/phone_data.csv).

`df.head(5)`

| user_id | date                | duration | item | month   | network  | network_type | total_cost |
|---------|---------------------|----------|------|---------|----------|--------------|------------|
| 7       | 2014-10-15 06:58:00 | 34.429   | data | 2014-11 | data     | data         | 2.09       |
| 11      | 2014-10-15 06:58:00 | 13.000   | call | 2014-11 | Vodafone | mobile       | 1.93       |
| 28      | 2014-10-15 14:46:00 | 23.000   | call | 2014-11 | Meteor   | mobile       | 0.14       |
| 23      | 2014-10-15 14:48:00 | 4.000    | call | 2014-11 | Tesco    | mobile       | 1.43       |
| 6       | 2014-10-15 17:27:00 | 4.000    | call | 2014-11 | Tesco    | mobile       | 1.34       |

The columns are as described:

* **user_id**: the customer ID
* **date**: date of the communication made by the customer
* **duration**: how long the communication was for
* **item**: high-level category of communication
* **month**: year-month of communication
* **network**: associated telecommunications company
* **network_type**: in-depth category of communication
* **total_cost**: total cost for customer

# Basic Summary Commands

## Count rows, count non-NA values

**Count rows**

`len(df)`

**Count non-NA values**

`df['your_column'].count()`

## Maximum, Mean, Median, and Sum of a Column

`df['your_column'].max()`

`df['your_column'].mean()`

`df['your_column'].median()`

`df['your_column'].sum()`

## Summary Statistics

You can get the summary statistics of all numerical columns in your Dataframe using `describe()`. Information provided includes standard deviation, min, max, and quartiles.

`df.describe()`

|       | user_id    | duration     | total_cost |
|-------|------------|--------------|------------|
| count | 830.000000 | 830.000000   | 830.000000 |
| mean  | 17.759036  | 117.804036   | 4.090699   |
| std   | 10.041759  | 444.129560   | 3.386263   |
| min   | 1.000000   | 1.000000     | 0.000000   |
| 25%   | 9.000000   | 1.000000     | 1.302500   |
| 50%   | 18.000000  | 24.500000    | 3.170000   |
| 75%   | 26.000000  | 55.000000    | 6.160000   |
| max   | 35.000000  | 10528.000000 | 14.890000  |

# **Grouping Columns - `groupby()`**

## Count number of occurrences of each item in a column - `value_counts()`

`df['your_column'].value_counts()`

## Grouping 2 columns and count number of occurrences of each group

![2 columns and count](https://raw.githubusercontent.com/kn-kn/python-guide/master/Summarizing%20Data%20Guide/2%20Groups%20and%20count.PNG)

## Grouping 2 columns and finding the mean of another column

![2 columns and mean](https://raw.githubusercontent.com/kn-kn/python-guide/master/Summarizing%20Data%20Guide/2%20Groups%20and%20mean.PNG)

## Returning results as a dataframe rather than a series

Double-bracket the column you are applying the aggregation function (e.g. count, mean, median) on.

![Series as Dataframe](https://raw.githubusercontent.com/kn-kn/python-guide/master/Summarizing%20Data%20Guide/Return%20as%20Dataframe.PNG)

## Returning the index as columns instead of an index

Add the parameter `as_index=False` to your `groupby()`

![Index as Columns](https://raw.githubusercontent.com/kn-kn/python-guide/master/Summarizing%20Data%20Guide/Index%20as%20Column.PNG)

# Aggregating Columns - `agg()`

## Grouping 2 columns and using `agg` to count number of occurrences of each group

![Agg - Counting](https://raw.githubusercontent.com/kn-kn/python-guide/master/Summarizing%20Data%20Guide/Agg%20-%20Count.PNG)

## Grouping 2 columns and counting the number of **distinct** occurrences in each group

![Agg - Distinct Count](https://raw.githubusercontent.com/kn-kn/python-guide/master/Summarizing%20Data%20Guide/Agg%20-%20Distinct%20Count.PNG)

## Group 2 columns, count distinct number of items, and rename a column

![Agg - Rename](https://raw.githubusercontent.com/kn-kn/python-guide/master/Summarizing%20Data%20Guide/Agg%20-%20Rename.PNG)

## Group 2 columns, calculate mean of another based on a single distinct customer

Combine everything above but add a boolean slice as a filter. If we want to see the average duration for customer with an ID of 15 for every item, network pair, then:

![Agg - Single Customer](https://raw.githubusercontent.com/kn-kn/python-guide/master/Summarizing%20Data%20Guide/Agg%20-%20Single%20Customer.PNG)

## Using Multiple `agg()` Variables

The instructions for multiple aggregation functions are in the form of a dictionary {}. You can add numerous aggregation instructions to your liking.

## Group 2 columns, then count distinct and calculate mean of different columns

Lets calculate the number of unique users as well as their average cost.

![Multiple Aggregations - Mean](https://raw.githubusercontent.com/kn-kn/python-guide/master/Summarizing%20Data%20Guide/Multiple%20Agg%201.PNG)

## Calculate multiple aggregations on a single column

We can calculate multiple different aggregations on a single column; you simply need to nest another dictionary. You can repeat this process as much as you want, adding nested dictionaries in your `agg()` function to calculate as much metrics as you need.

![Multiple Aggregations on a single column](https://raw.githubusercontent.com/kn-kn/python-guide/master/Summarizing%20Data%20Guide/Multiple%20Agg%202.PNG)

# Method Chaining - Putting it All Together

## Preface
Lets say you were tasked to do the following:

**For customer ID 15, find the following:**
1) Find the mean time communication for each item, network pair
2) Rename the duration column to "time_in_seconds"
3) Ensure your results are in a Dataframe

You could easily complete this by doing each method at a time, and assigning it to a new variable:

![Method Chaining - Manual Process](https://raw.githubusercontent.com/kn-kn/python-guide/master/Summarizing%20Data%20Guide/Chaining%20-%20Manual.PNG)


This however would create too much variables and cause confusion. Method chaining in Pandas allows you to put everything into a single line of code. There are however pros and cons to this. 

**Pros to method chaining:**
* Less variable creation and overall confusion
* Less cluttered dataframes in your environment
* Better code readability

**Cons to method chaining:**
* Extremely difficult to debug, especially if its code handed down to you from another user

## All-in-One: Group 2 columns, index as a column, calculate mean, rename a column for a single distinct user

![Method Chaining - Single User](https://raw.githubusercontent.com/kn-kn/python-guide/master/Summarizing%20Data%20Guide/Chaining%201.PNG)

## All-in-One: Slicing for a group of specific users

If you have a specific subset of users you want to analyze on, then create a list of those users and slice your dataframe using `isin()`.

![Method Chaining - List of Users](https://raw.githubusercontent.com/kn-kn/python-guide/master/Summarizing%20Data%20Guide/Chaining%202.PNG)

# Swapping Columns and Rows 

`stack()` turns column names into index names, and the `unstack()` method turns index values into column names. Depending on your situation, one or the other may be helpful in displaying your data in a logical manner.

## Turning index values into column names - `unstack()`

![Unstack](https://raw.githubusercontent.com/kn-kn/python-guide/master/Summarizing%20Data%20Guide/Unstack.PNG)

## Turning columns names into index names - `stack()`

`df.groupby(['item', 'network']).agg({'user_id':pd.Series.nunique, 'total_cost': 'mean'}).stack()`

## Transpose

You can easily transpose a Dataframe by adding `.T` to the end of your statement.

![Transpose](https://raw.githubusercontent.com/kn-kn/python-guide/master/Summarizing%20Data%20Guide/Tranpose.PNG)

## Grouping by Time - `resample()`

[Documentation for `resample()`](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.resample.html)

`resample()` groups dates in the index. In the example below, we'll set the date as the index and find the mean of all numerical columns. The parameter you add to `resample()` is how you wish to group the dates. `W` is for week and `M` is for month.

![Resample](https://raw.githubusercontent.com/kn-kn/python-guide/master/Summarizing%20Data%20Guide/Resample.PNG)

## Create Groups Using `pd.cut()`

If you want to create a column that categorizes your rows into groups, rather than using `np.where()`, you can utilize `pd.cut()`.

Heres an example if you have a column that has ages and you want to group them into Age buckets:

`bins = [0, 18, 26, 34, 42, 50, 58, 66, 74, 500]`\
`labels = ['18 or under', '19-26', '27-34', '35-42', '43-50', '51-58', '59-66', '67-74', '75+']`\
`df['Age_Group'] = pd.cut(df['Age'], bins=bins, labels=labels)`
        
