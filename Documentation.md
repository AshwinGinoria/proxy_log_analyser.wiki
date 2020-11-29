# Documentation
Following are the doumentation for all functions present in `helpers.py`. For Documentation on UI elements visit [QT for Python](https://doc.qt.io/qtforpython/) documentation.

## ReadLog(filepath)
* **args:**
    * filepath: path to the .log file
* **return_value:**
    * Returns a Pandas dataframe object containing the Processed contents of the given .log file

## GetTopTenClients(dataframe)
* **args:**
    * dataframe: log data as a dataframe
* **return_value:**
    * Returns a dictionary containing 10 clients wih most requests made. dict - {client IP: Number of Requests Made}.
## PlotAcceptDeniedCount
* **args:**
    * dataframe: log data as a dataframe
* **Plot:**
    * Bar plot of All requests and Denied requests in 1 hour time interval 
## CountWebsite(dataframe)
* **args:**
    * dataframe: log data as a dataframe
* **return_value:**
    * Returns a tuple of the form (Most visited website,Least visited website)
* **Plot:**
    * Bar plot of the 20 most visited websites

## GetNumberofUniqueWebsites(dataframe, start_time, end_time)
* **args:**
    * start_time: enter date and time in the beginning of the interval. (For eg-"24/12/12 23:10:22")
    * end_time: enter date and time at the end of interval.
    * dataframe: log data as a dataframe
* **return_value:**
    * Returns a dictionary with key as field names and values as their respective values. The field names include time when the interval begins, when it ends, number of different clients active during the period, number of different websites visited during the interval and number of requests denied in the duration. The last 3 are calculated and returned by the function. 
## PeakHourForEachWebsites(dataframe)
* **args:**
    * dataframe: log data as a dataframe
* **return_value:**
    * Returns a dictionary with key as the domain name, mapped with the tuple [MostActiveHour,Frequency]. The first entry of the tuple is Most active hour for the domain and the last entry is the number of times the domain is searched in that hour.