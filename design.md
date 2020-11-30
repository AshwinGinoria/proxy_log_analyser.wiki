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
* [Proxy Log Field Details](http://www.cs.ovgu.de/~elkner/proxy/Squid/accesslog.shtml) - 30 November 2020

# Detailed Design

### Code Architecture
The code follows a simplle SDK architecture. The Code must be divided into the following 3 Scripts the details of which are described bellow:
* app.pyw :This script should create the object of the main UI class and run the application. This will be the entry-point of the application (It's standard to keep the Entry-Point to an application in a separate script).
* helpers.py : This script contains the backend workings of all the functionalities provided by are application. This is the SDK part where all the logical work is being done. In this file we've defined a `Helpers` class where there is a function corresponding to each Functionality provided by the app, Each function here has been described in detail in our documentation wiki. Since we are working with large files we can't keep storing information in the RAM therefore there is limited scope for data sharing within the app but the Class Implementation makes Inter-functional data/information sharing easier and secure for future improvements.
* MainWindow.py : This script will have all the UI elements of the Application. It Independently handles how is the user going to see the data sent by helper functions. This is the layer user interacts with directly. It decides when to call a helper function as per the user input but it can not interfere with how the function works. Once the function returns some data it displays it to the user in a display window provided in the UI. The UI can display the data in 2 ways 
    * Plot Graph: Here the user sends the axesSubplot to the helper function where the function plots the respective graph and then the MainWindow displays it.
    * Display Dict: Here the helper function returns the data to be displayed as a python dictionary following the format given below:
```
displayData = {
    'labels': ['a', 'b', 'c'],
    'values': [
        [a1, b1, c1], 
        [a2, b2, c2], 
        [a3, b3, c3], 
        [a4, b4, c4]
    ]
}
```

### Technologies used
The Main Language of the project is python3 as it is the most versatile language currently.

#### Python Libraries Used
* PyQT5 - for building App GUI
* dask.dataframe - for parallel processing of data
* logging - for better log standards
* sklearn - for URI Categorization

### Files
#### model.tar.gz
This is the compressed file of model.pkl which is required by the application to load the model which is being used for URI Categorization. 
It is dumped using joblib library in python. It was trained on data provided by [kaggle](https://www.kaggle.com/shawon10/url-classification-dataset-dmoz) using sklearn.model_selection.RandomSearchCV and sklearn.pipeline.Pipeline. It has an accuracy of 96% on Train Data and 88% on test Data. 

Test Accuracy report

![Test Data Accuracy Report](https://github.com/AshwinGinoria/proxy_log_analyser/blob/main/imgs/TestAccuracyReport.png)

#### Input Log File
The input log files consists of space separated unlabeled data in tabular form where the columns correspond to 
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

### Performance
On a Mid-Range Hardware having 8gb RAM and Intel i5 8th gen processor:
  * Ubuntu
      * logs for 24 hrs (~600mb): Most functionality Within the app took about 1-3 mins to execute
      * logs for 1 hr (~25mb): Each functionality Within the app took about 3-6 seconds to execute. except for Categorization which took 72 seconds to execute.
  * Windows
      * logs for 24 hrs (~600mb): Most functionality Within the app took about 5-8 mins to execute
      * logs for 1 hr (~25mb): Each functionality Within the app took about 10-15 seconds to execute. except for Categorization which took 90 seconds to  

### Coding Standards
1. It is very important for that the code follows a consistent formatting throughout as inconsistency causes confusion among team-mate, hence code must follow the pep8 code formatting. You can Use the [black](https://pypi.org/project/flake8-black/) formatter for easier formatting.
2. The following points must be followed when naming Variables, Classes and functions
   * All naming should be meaningful and should convey the purpose of the Variable/Class/Function.
   * Variable Names should be in camelCase.
   * Classes and functions should be in PascalCase. 
   * All function Names should begin with a verb.
3. Use logging levels properly.
   * level `info` should be used whenever you enter a function
   * level `debug` should be used when checking the progress within a function.
   * level `warn` should be used whenever there may be some potential harmful situations
