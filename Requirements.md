# Introduction
## Need and Purpose
Proxy log analyser will function as its name suggests - get useful insights from proxy logs. The proxy logs contain a lot of data that gives information about usage of internet in a system. It can provide us patterns and also help us detect anomalies. This can help us in improving the system and detecting problems in the network. This will help in devicing efficient strategies for developing the system further.

## Intended Audience
This can be used by software engineers and designers to design computer networks. This can also be used for getting general insights about internet usage to be used in other research.

# Descriptions
## Features and Functions
### Features
This proxy log analyzer can be used for analyzing multiple files at a time. One can check the overview report of the log files and can get the detailed report. The UI is designed such that, it does not require any technical knowledge in order to run the app.
### Functions
* Can take multiple log files as input
* Filter out college iitmandi login portal and similar websites:
* Plots bar graph to represent the accepted and denied search requests.
* Displays the domain names with maximum and minimum traffics both.
* Displays the IP addresses of few topmost and few lowermost active users. 
* Shows the most active time for each of the domains.
* Categorize Domains into 15 different categories and show caategory wise sum.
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
# Specific Requirements
* The input log files will be a text file in a tabular format (space separated ordered columns).