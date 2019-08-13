# Connecting to Google Sheets using Python (pygsheets)

This guide is to assist in the setup of connecting to Google Sheets using Python. Preliminary setup is the main focus. Additional data manipulations using the `pygsheets` package is beyond the scope of this guide.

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

9. **After that, you are good to go! There many resources on the `pygsheets` package.**