# data-analysis-file-imports
This repository provides a clear and structured approach to reading CSV and Excel (.xlsx) files in Python using Pandas within VS Code. It includes installation steps, path handling techniques, example scripts, error handling guidance, and recommended project folder organization, making it ideal for beginners and data analysis learners.


# Repository Topics / Tags
python
pandas
csv
excel
data-analysis
data-science
vs-code
file-handling
beginner-friendly
data-import


# Required Libraries
pip install pandas openpyxl


# Recommended Project Structure
project-folder/
│
├── data.csv
├── data.xlsx
├── analysis.py
└── README.md


# Importing CSV File
import pandas as pd

df = pd.read_csv("data.csv")
print(df.head())


# Importing Excel File

#Load Default Sheet
import pandas as pd

df = pd.read_excel("data.xlsx")
print(df.head())

# Load Specific Sheet
df = pd.read_excel("data.xlsx", sheet_name="Sheet1")


#Handling File Paths
Same Folder as Python File

df = pd.read_csv("data.csv")



#Different Folder (Absolute Path)

df = pd.read_csv(r"C:\Users\Avinash\Desktop\data.csv")


# Data Validation After Import
Check Shape (Rows × Columns)
print(df.shape)

#View Column Names
print(df.columns)

# Statistical Summary
print(df.describe())








