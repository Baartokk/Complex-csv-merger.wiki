Welcome to the Complex-csv-merger wiki!

# Info:
* python version: Python 3.6.x
* external libs: csv, os, time
* is using encoding 1250 for import and export

# What it does:
Creates csv file filled with data from multiple csv files in given directory. Input csv files need to have a header for this code to work correctly, but these headers can differ - in that case they will be **merged**.

# Example:
**file-01.csv**

| orderID | item | amount | price |
| ------- | ---- | ------ | ----- |
| 111 | paper | 100 | 5.90 |
| 123 | pen | 12 | 8.20 |

**file-02.csv**

| item | orderID | price | rating |
| ------- | ---- | ------ | ----- |
| mask | 332 | 11.90 | 5 |
| printer | 256 | 579.90 | 4 |

**output.csv**

| orderID | item | amount | price | rating |
| ------- | ---- | ------ | ----- | ------ |
| 111 | paper | 100 | 5.90 |  |
| 123 | pen |12 | 8.20 |  |
| 332 | mask |  | 11.90 | 5 |
| 256 | printer |  | 579.90 | 4 |


