### `curves.py`
Besides the variables to control the curves, the `curves.py` file has other **five variables** you can modify to create a `csv` or `xlsx` output file. This file will contain data on the curve produced by the RK4 algorithm, and optionally, on the acceleration and jerk vectors along this curve.

1. `CREATE_OUTPUT_FILE` (True/False bool): indicate whether to create **a new file in your current folder to export the output data to**. If set to `True`, every time you run `curves.py` a new file would be created. Disable this option if you simply want to see the curves and not export data. 

2. `ADD_VECTOR_DATA` (True/False bool): indicate whether to **export vector data besides the curve data**. By default, only data of the curve produced by RK4 is included in the output file, so you may indicate if you also want to export data of the acceleration and jerk vectors (this may take longer than just exporting curve data). If set to `True`, you will export the magnitudes and x-y components of total jerk and acceleration and of their normal and tangential components.
3. `ADD_PROGRESS_BAR`: indicate if you want to **display a progress bar in your terminal** showing you how much data is left to be calculated and exported. It is recommended to set this to `True` if exporting data is taking too long and/or if you are exporting vector data for curves with small step sizes or large horizontal lengths. The progress bar may not be properly displayed in certain terminal windows, so you may disable it by setting this variable to `False`.
4. `OUTPUT_FILENAME` (string): indicate the **name of the file in which to write the data on.** If this file doesn't exist in you folder already, the file will be created automatically. If a file with the same name already exists, the data on it will be overwritten.
5. `OUTPUT_FILE_FORMAT` (string): indicate the **format of the output file**. You must choose `"xlsx"` or `"csv"`.


### Example 1

<img width="236" alt="Screenshot 2024-08-01 at 8 26 14 PM" src="https://github.com/user-attachments/assets/07cf950e-cfb6-477f-af47-1835b8c6bb9c">

*Variable configuration:*
```
CREATE_OUTPUT_FILE = True
ADD_VECTOR_DATA = False
ADD_PROGRESS_BAR = False
OUTPUT_FILENAME = "Example1"
OUTPUT_FILE_FORMAT = "xlsx"
```

### Example 2

<img width="882" alt="Screenshot 2024-08-01 at 8 36 36 PM" src="https://github.com/user-attachments/assets/5750b5ef-8b13-4dee-9ec5-bd713a9a74c2">

*Progress bar in a Visual Studio Code terminal:*

<img width="783" alt="Screenshot 2024-08-01 at 8 39 33 PM" src="https://github.com/user-attachments/assets/d1a05678-f041-4214-824a-a2d57978c428">

*Variable configuration:*
```
CREATE_OUTPUT_FILE = True
ADD_VECTOR_DATA = True
ADD_PROGRESS_BAR = True
OUTPUT_FILENAME = "Example2"
OUTPUT_FILE_FORMAT = "xlsx"
```

### Example 3

<img width="254" alt="Screenshot 2024-08-01 at 8 42 10 PM" src="https://github.com/user-attachments/assets/bb68ed48-d6f6-4cdc-af88-c2c607b04ec6">

*Variable configuration:*
```
CREATE_OUTPUT_FILE = True
ADD_VECTOR_DATA = False
ADD_PROGRESS_BAR = False
OUTPUT_FILENAME = "Example3"
OUTPUT_FILE_FORMAT = "csv"
```

### Example 4

<img width="1177" alt="Screenshot 2024-08-01 at 8 44 48 PM" src="https://github.com/user-attachments/assets/55c3021b-8971-4225-ad90-41c409332bb9">

*Variable configuration:*
```
CREATE_OUTPUT_FILE = True
ADD_VECTOR_DATA = True
ADD_PROGRESS_BAR = True
OUTPUT_FILENAME = "Example4"
OUTPUT_FILE_FORMAT = "csv"
```
