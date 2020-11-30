# Introduction
## Need and Purpose
Proxy log analyser will function as its name suggests - get useful insights from proxy logs. The proxy logs contain a lot of data that gives information about the usage of the internet in a system. It can provide us patterns and also help us detect anomalies. This can help us in improving the system and detecting problems in the network. This will help in devising efficient strategies for developing the system further.

## Intended Audience
This can be used by software engineers and designers to design computer networks. This can also be used for getting general insights about internet usage to be used in other research.

## References

* ["Optimized ways to Read Large CSVs in Python", Medium](https://medium.com/analytics-vidhya/optimized-ways-to-read-large-csvs-in-python-ab2b36a7914e)

* ["Industrial Classification of Websites by Machine Learning", Towards Data Science](https://towardsdatascience.com/industrial-classification-of-websites-by-machine-learning-with-hands-on-python-3761b1b530f1)

 
# Descriptions
## Features and Functions
### Features
This proxy log analyzer can be used for analyzing multiple files at a time. One can check the overview report of the log files and can get the detailed report. The UI is designed such that, it does not require any technical knowledge in order to run the app.

### Functions

* Can take multiple log files as input.
* Filter out college IIT mandi login portal and similar websites.
* Plots bar graph to represent the accepted and denied search requests.
* Creates a bar plot depicting the frequency of the 20 most visited websites.
* Displays the IP addresses of the 50 most active users. 
* Analyses a given time interval and shows the number of clients, websites, and denied requests in that period.
* Categorize Domains into 15 different categories and show category wise sum.
* Plots a bar graph for the frequency of various HTTP status codes.

## Users
1. College Administration
2. Data providers
3. Ad agencies (to place suitable articles on particular platforms)
4. Any enthusiast, who has access to the logs.
## Operating Environment
### Hardware
* A single PC (8 GigaBytes RAM) can compute the analysis report for logs of about 3 days (~1.8 gb).
* For larger files, one needs to scale up the environment.
### Software
* PyQT5 installed.
* Python 3.6 or above.
* Both Linux and windows are suitable.

