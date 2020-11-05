# Design Documentation

## Objective
The Application must take proxy log files as input and must make sense of the data present in it. It must analyze the data for useful information and present them to the users in easily understandable formats.

## Input Format
The input file consists of space separated unlabeled data in tabular form where the columns correspond to 
1. Timestamp:
2. Hierarchy Elapsed Time (ms):
3. Client Address:
4. Log Tag & HTTP Code:
5. Size (byte): 
6. Method Requested:
7. URL:
8. User-ID:
9. data and hostname:
10. Content type:

in the given order.

## Coding Standards
1. It is very important for that the code follows a consistent formatting throughout as inconsistency causes confusion among team-mate, hence code must follow the pep8 code formatting. You can Use the [black](https://pypi.org/project/flake8-black/) formatter for easier formatting.
2. The following points must be followed when naming Variables, Classes and functions
 * All naming should be meaningful and should convey the purpose of the Variable/Class/Function.
 * Variable Names should be in camelCase.
 * Classes and functions should be in PascalCase. 
 * All function Names should begin with a verb.

## Technologies to be used

## Code Architecture to be followed