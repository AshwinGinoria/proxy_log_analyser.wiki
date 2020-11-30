# Documentation
Following are the doumentation for all functions present in `helpers.py`. For Documentation on UI elements visit [QT for Python](https://doc.qt.io/qtforpython/) documentation.

## ReadLog(listFiles)
Takes a list of filePaths, reads them one-by-one, and appends them into a single dataframe. Splits Log_Tag and HTTP Code and hierarchy and hostname. Extracts Domain Name from URI as Domain Name for many different URI's can be same so it makes more sense to count aggregate data. drops unnecessary Domains having a huge impact o analysis (with a large number of hit counts).

  * Return value: returns a dictionary with 
```
    * Domain_Name 
    * number of times the Domain was accessed
    * % of times the Domain was accessed
    * What is that use of that domain
```
   for every Domain Being Filtered

## GetTopTenClients()
Needs no input argument as it can get all the data from `self`. It calculates the value_counts for each Client in sorted order and returns the top 50(ones with most hits) among them.
  * Return value: returns a dictionary with 
```
    * Client IP address
    * number of Hits made by that Client
```
   for all top Clients

## GetURICategory()
Needs no input argument as it can get all the data from `self`. It calculates the value_counts for each URI. Catrgorizes each URI then evaluates the total number of hit and unique hits for each category and returns the category-Wise Outcome
  * Return value: returns a dictionary with 
```
    * Category Label
    * Number of unique URI's in the Category
    * Total Number of URI hits in the Category
    * Percentage of the Total number of Category URI Hits.
```
   for all Categories

## PlotAcceptDeniedCount()
The function takes an axes argument on which plot is to be created. Bar plot of All requests(blue bar) and Denied requests(red bar) in 1-hour time interval(time is on the x-axis and in 24 hr format) is created on the axes.
* **return:** returns the axes after creating a bar plot on it.

## CountWebsite()
* **args:**
    * The function takes an axes argument on which plot is to be created.
* **Plot:**
    * It uses the dataframe object of the class to plot a bar graph of the 20 most visited websites.
* **return:** 
    * returns the axes after creating a bar plot on it.


## GetNumberofUniqueWebsites(dataframe, start_time, end_time)
* **args:**
    * start_time: enter date and time at the beginning of the interval. (For eg-"24/12/12 23:10:22")
    * end_time: enter date and time at the end of the interval.
    * dataframe: log data as a dataframe
* **return_value:**
    * Returns a dictionary with key as field names and values as their respective values. The field names include time when the interval begins, when it ends, number of different clients active during the period, number of different websites visited during the interval, and number of requests denied in the duration. The last 3 are calculated and returned by the function. 
## PeakHourForEachWebsites()
This function gets the data from self. Filter the domain names and corresponding timestamps from the self dataframe. Each of the domain names is mapped to the frequencies of visits for each hour. With the help of this map, a new map is created which is returned as output.

* Return value: returns a dictionary with 
```
    * Domain_Name 
    * Most active hour for that domain
    * Number of times the domain was accessed in the most active hour
```
   for every Domain Being Filtered

## PlotHttpCode()
* **args:**
    * The function takes an axes argument on which plot is to be created.
* **Plot:**
    * It uses the dataframe object of the class to plot a bar graph of various HTTP status response.
* **return:** 
    * returns the axes after creating a bar plot on it.
