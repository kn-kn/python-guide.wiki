# Connecting to Google Sheets using Python (pygsheets)

**[See Jupyter Notebook for this section](https://github.com/kn-kn/python-guide/blob/master/Jupyter%20Notebooks/Google%20Sheets%20Test.ipynb)**

**[Resources](https://github.com/kn-kn/python-guide/wiki/Connecting-Google-Sheets-using-Python-%28pygsheets%29/#resources)**

**[Setting Up `pygsheets`](https://github.com/kn-kn/python-guide/wiki/Connecting-Google-Sheets-using-Python-%28pygsheets%29/#setting-up-pygsheets)**

**[Utilizing Pandas with Google Sheets Data](https://github.com/kn-kn/python-guide/wiki/Connecting-Google-Sheets-using-Python-%28pygsheets%29/_edit#utilizing-pandas-with-google-sheets-data)**
* [Importing Google Sheet Data into a Pandas Dataframe in your Python Environment](https://github.com/kn-kn/python-guide/wiki/Connecting-Google-Sheets-using-Python-%28pygsheets%29/_edit#importing-google-sheet-data-into-a-pandas-dataframe-in-your-python-environment)

**[Exporting Local Pandas Data to Google Sheets](https://github.com/kn-kn/python-guide/wiki/Connecting-Google-Sheets-using-Python-%28pygsheets%29/#exporting-local-pandas-data-to-google-sheets)**
* [Overwriting an Existing Sheet](https://github.com/kn-kn/python-guide/wiki/Connecting-Google-Sheets-using-Python-%28pygsheets%29/#overwriting-an-existing-sheet)
* [Create a New Sheet and Place Data into it](https://github.com/kn-kn/python-guide/wiki/Connecting-Google-Sheets-using-Python-%28pygsheets%29/#create-a-new-sheet-and-place-data-into-it)


## Resources

* Guide to Authorizing `pygsheets`: [Link](https://pygsheets.readthedocs.io/en/stable/authorization.html)
* Documentation for `pygsheets`: [Link](https://pygsheets.readthedocs.io/en/stable/index.html)
* Github for `pygsheets`: [Link](https://github.com/nithinmurali/pygsheets)


## Setting Up `pygsheets`

1. **Head to [**Google Developers Console**](https://console.developers.google.com/) and create a new project. You can also select one you already have. If you don't have a project, you will be prompted to automatically create one (skip to step 3).**

---

2. **If you already have a project, the following will lead you to create a new project:**

![Select Project](https://raw.githubusercontent.com/kn-kn/python-guide/master/Google%20Sheets%20Guide/Select_Project.PNG)


![Select Project 2](https://raw.githubusercontent.com/kn-kn/python-guide/master/Google%20Sheets%20Guide/Select_Project2.PNG)

---

3. **Create your project. Give it a name as well as project ID.**

![Create Project Names](https://raw.githubusercontent.com/kn-kn/python-guide/master/Google%20Sheets%20Guide/Create_Project_Names.PNG)

---

4. **Now click on "ENABLE APIS AND SERVICES" and search for the Google Sheets API.**

![Enable API 1](https://raw.githubusercontent.com/kn-kn/python-guide/master/Google%20Sheets%20Guide/Enable_API.PNG)

![Enable API 2](https://raw.githubusercontent.com/kn-kn/python-guide/master/Google%20Sheets%20Guide/Enable_API2.PNG)

---

5. **Now press "Credientials on the left-hand tab and choose "OAuth consent screen". Enter the name of your application that will be using the data (e.g. Jupyter).**

![OAuth Consent](https://raw.githubusercontent.com/kn-kn/python-guide/master/Google%20Sheets%20Guide/OAuth_Consent.PNG)

---

6. **Create an OAuth client ID under the Credentials tab.**

![Credentials OAuth](https://raw.githubusercontent.com/kn-kn/python-guide/master/Google%20Sheets%20Guide/Credentials_OAuth.png)
![Credentials OAuth 2](https://raw.githubusercontent.com/kn-kn/python-guide/master/Google%20Sheets%20Guide/Credentials_OAuth2.png)

---

7. **Once you create a client ID, you have everything set. Download the client ID file for the credentials you just created and place the JSON file into the directory you will be working in. Rename the JSON file to whatever you wish.**

![Download JSON](https://github.com/kn-kn/python-guide/blob/master/Google%20Sheets%20Guide/Download_JSON.PNG?raw=true)

---

8. **Open your Jupyter Notebooks and choose the JSON file you renamed above. I renamed it as `client_secret_python_test.json` in this example. You will need to authorize your connection. This is ONLY REQUIRED for your first connection. Subsequent connections will not require this authorization. Run the code and follow the link to complete the flow to copy the code.**

![Authorize Complete](https://raw.githubusercontent.com/kn-kn/python-guide/master/Google%20Sheets%20Guide/Authorize_Complete.PNG)

![Authorize Complete 2](https://raw.githubusercontent.com/kn-kn/python-guide/master/Google%20Sheets%20Guide/Authorize_Complete2.PNG)

---

9. **After that, you are good to go! There many resources on the `pygsheets` package [above](https://github.com/kn-kn/python-guide/wiki/Connecting-Google-Sheets-using-Python-%28pygsheets%29/#resources) to help you work with Google Sheets data right in your Python environment.**


## Utilizing Pandas with Google Sheets Data

### Importing Google Sheet data into a Pandas Dataframe in your Python Environment

**To connect to an existing Google Sheet on your account, use `open` and pass a parameter that is the name of your Google Sheet. In the example below, I use the [2017 US Legislators Google Sheet](https://docs.google.com/spreadsheets/d/1KK432FFgQ18lP-juSq10ae1ZX1lfa7FTELQFY9bDC38/edit#gid=152787366).**

![To_Pandas 1](https://raw.githubusercontent.com/kn-kn/python-guide/master/Google%20Sheets%20Guide/To_Pandas1.PNG)

**Now that you've connected to the Google Sheet using the variable `sh`, you can select a specific sheet using `worksheet_by_title`. By doing this, `wks` now contains all the data in legislators-current.**

![To_Pandas 2](https://raw.githubusercontent.com/kn-kn/python-guide/master/Google%20Sheets%20Guide/To_Pandas2.PNG)

**Now we can transform this into a Pandas Dataframe using `get_as_df()`.**

![To_Pandas 3](https://raw.githubusercontent.com/kn-kn/python-guide/master/Google%20Sheets%20Guide/To_Pandas3.PNG)

**Lets do some simple manipulations. Change the party to either blue or red depending on their political party.**

![To_Pandas 4](https://raw.githubusercontent.com/kn-kn/python-guide/master/Google%20Sheets%20Guide/To_Pandas4.PNG)

---

### Exporting local Pandas data to Google Sheets

#### Overwriting an Existing Sheet

To overwrite a worksheet with your Pandas Dataframe, use `set_dataframe(dataframe, start, nan)` where the following parameters are:

* `dataframe`: the name of your Pandas Dataframe you are sending to Google Sheets
* `start`: the initial cell the data gets pasted into
* `nan`: If there is missing data, what should they replaced with

In our example above, we used the following:

`wks = sh.worksheet_by_title('legislators-current')`

Therefore we can do the following to have the data start at cell A1 and replace all missing data with blank cells:

`wks.set_dataframe(df, start = "A1", nan = "")`

---

#### Create a New Sheet and Place data into it

First you will need to create a new worksheet using `add_worksheet()` and then select it by using `worksheet_by_title()`. Lets create a new worksheet named `Sheet2`.

`sh.add_worksheet('Sheet2')`\
`second_wks = sh.worksheet_by_title('Sheet2')`

Now you can copy the Dataframe you have into Sheet2 using `set_dataframe`.

`second_wks.set_dataframe(df, start = "A1", nan = "")`



