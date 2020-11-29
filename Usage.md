## Installation:
* Clone the repository
```
git clone https://github.com/AshwinGinoria/proxy_log_analyser.git
```

* Install Python
Here's a guide to [Python installation](https://realpython.com/installing-python)

* Install the Requirements
```
	pip install -r requirements.txt
```

* Extract model.tar.gz
```
tar -xf model.tar.xz
```

**References:**

[Python documentation](https://www.python.org/doc) is the official documentation for your python related queries. Refer to [PyQT5 for python](https://doc.qt.io/qtforpython) for a concise tutorial on how to get started with PyQT5.


## Starting the application:
```
python3 app.pyw
```

## Navigation:

**The Choose file Button** allows the user to select the appropriate log file for processing. The label below the button shows the status of the selected file.

**Show Time vs No of websites Button** shows the barplot of the no of accepted and denied requests made in every hour of the day.

**Top 10 clients Button** lists down the private IP of the most frequent users.

**Frequency of Different Website Button** plots the histogram of the 20 most visited websites on the date the file was logged.

