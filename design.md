# Introduction
The Application takes proxy log files as input and makes sense of the data present in it. It helps analyze the data for useful information and present them to the users in easily understandable formats.

### Design Overview
This application is based on pythons ability to read data and manage effeciently. It has an easy-to-use interface for all users and can be run on any platform that supports python3.8

### Intended Audience
This page documents the design for better understanding of the working of the application. This document is intented for software managers, coders and testers.

### References
* [Dask Documentation](https://docs.dask.org/en/latest/dataframe.html) - 30 November 2020
* [PyQT5 Documentation](https://doc.qt.io/qtforpython/) - 30 November 2020
* [URL Catergorization](https://www.kaggle.com/shawon10/url-classification-dataset-dmoz) - 30 November 2020
* [Usage Guide](https://github.com/AshwinGinoria/proxy_log_analyser/wiki/Usage) - 30 November 2020
* [Function Documentations](https://github.com/AshwinGinoria/proxy_log_analyser/wiki/documentation) - 30 November 2020
* [Proxy Log Details](http://www.cs.ovgu.de/~elkner/proxy/Squid/accesslog.shtml) - 30 November 2020

# Detailed Design

### Code Architecture
The Code must be divided into the following 3 Scripts:
* app.pyw : This script should create the object of the main UI class and run the application. This will be the entry-point of the application (It's standard to keep the Entry-Point to an application in a separate script.
* helpers.py : This script should have the backend workings of all the functionalities provided by are application.
* MainWindow.py : This script will have all the UI elements of the Application.

### Technologies used
The Language of the project must be python3.

#### Python Libraries Used
* PyQT5 - for building App GUI
* pandas - to store log file data and operate on it.

### Input Format
The input files consists of space separated unlabeled data in tabular form where the columns correspond to 
1. Timestamp: The time when the request is completed (socket closed). The format is "Unix time" (seconds since Jan 1, 1970) with millisecond resolution.
2. Elapsed Time (ms): The elapsed time of the request, in milliseconds. This is the time between the accept() and close() of the client socket.
3. Client: The IP address of the connecting client
4. Log Tag & HTTP Code: how the request was treated locally (denied, miss, etc.). The HTTP reply code taken from the first line of the HTTP reply header.
5. Size (byte): For TCP requests, the amount of data written to the client. For UDP requests, the size of the request
6. Method : The HTTP request method (GET, POST, etc), or ICP_QUERY for ICP requests.
7. URL: The requested URL.
8. User-ID: -
9. Hierarchy & hostname: A description of how and where the requested object was fetched. Hostname of the machine where we got the object.
10. Content type: Content-type of the Object (from the HTTP reply header).

in the specified order.

### Coding Standards
1. It is very important for that the code follows a consistent formatting throughout as inconsistency causes confusion among team-mate, hence code must follow the pep8 code formatting. You can Use the [black](https://pypi.org/project/flake8-black/) formatter for easier formatting.
2. The following points must be followed when naming Variables, Classes and functions
 * All naming should be meaningful and should convey the purpose of the Variable/Class/Function.
 * Variable Names should be in camelCase.
 * Classes and functions should be in PascalCase. 
 * All function Names should begin with a verb.
3. Whenever Printing on the console use tags like info, log, error, warning, etc. for eg. when printing data loaded successfully use 
`print("[LOG] Data Loaded Successfully in Dataframe")`. This makes debugging much easier.

