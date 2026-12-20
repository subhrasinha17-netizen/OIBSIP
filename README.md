# Data Cleaning and Preprocessing Using Python
### Oasis Infobyte – Data Analytics Internship | Level 1 | Task 3

## 1. About the Project

Working with raw data is not always as straightforward as it looks. A dataset may contain blank cells, repeated entries, spelling differences, unusual numbers or information stored in the wrong format. If these problems are ignored, they can affect the results of any analysis carried out later. This project is an attempt to understand these problems through practical work rather than just learning about them theoretically. As part of my Oasis Infobyte Data Analytics Internship, I have selected Level 1, Task 3, which focuses on cleaning and preparing data using Python. I am working with a customer dataset that contains several intentionally introduced errors and inconsistencies. My aim is to examine the data, understand what needs to be corrected and apply suitable cleaning methods while keeping track of the changes made. The project also gives me an opportunity to become more comfortable with Pandas, NumPy and the basic workflow followed in a data cleaning assignment.

## 2. What I Aim to Achieve

The main aim is to take a dataset that is not fully organised and make it more consistent and suitable for further analysis. I begin by checking the overall condition of the data, including missing entries, duplicate records, incorrect data types and unusual numerical values. After identifying these issues, I work on each of them separately. Missing values are handled according to the type of information in the column, repeated records are checked, and inconsistent text and date formats are brought into a common format. I also examine unusual numerical observations using the IQR method and correct columns that have been stored in unsuitable data types. Finally, I compare the original and cleaned datasets to see what has changed and save the processed data in a separate CSV file.

## 3. Understanding the Dataset

The dataset used in this project is a small customer information file containing 25 rows and 8 columns. It includes details such as customer identification numbers, names, gender, joining dates, age, city, annual income and customer status. I chose this dataset because it contains different types of data quality problems, allowing me to practise more than one cleaning technique in a single project. Some cells are empty, certain categories have been entered in different ways, and the date column contains mixed formats and invalid entries. There are also unusual numerical values that need to be checked before deciding how to handle them. A few records look similar, so they also need to be examined rather than automatically treated as duplicates. The dataset is synthetic and has been prepared for practice; it does not contain actual customer records.

### Dataset Overview

| Information | Details |
|---|---|
| Dataset | Messy Customer Dataset |
| File format | CSV |
| Number of records | 25 |
| Number of columns | 8 |
| Data category | Customer information |
| Dataset type | Synthetic practice data |

### Columns Included in the Dataset

| Column | What it represents |
|---|---|
| Customer_ID | Unique customer identification |
| Name | Name of the customer |
| Gender | Gender information |
| Join_Date | Customer joining date |
| Age | Age of the customer |
| City | Customer's city |
| Annual_Income | Annual income |
| Status | Customer status |

## 4. Software and Libraries

I have chosen Python for this project because it makes working with tabular data easier through its available libraries. Most of the data inspection and cleaning work is carried out using Pandas. NumPy is used where numerical operations and missing-value handling are required. The code is organised in a notebook environment such as Google Colab or Jupyter Notebook, which allows me to run individual sections, check the output and explain the decisions taken during the process. These are the tools specified for the task in the Oasis Infobyte guidelines.

## 5. How the Cleaning Work Is Planned

### 5.1 Checking the Original Data

Before changing anything, I first want to understand the condition of the original file. I load the CSV into Python and inspect its first few rows, column names, dimensions and data types. I then check how many blank values are present in each column and whether any rows are exact duplicates. Numerical columns are also examined for values that seem unusual in the context of the variable. For instance, an age of zero or 150 and a negative annual income should not be accepted without investigation. The results of these checks form the initial data quality report. Keeping this report is useful because it gives me a starting point against which the cleaned dataset can later be compared.

### 5.2 Working with Missing Information

While examining the dataset, I found that some customer details are missing. These blank cells need to be handled carefully because different columns contain different kinds of information. For numerical variables such as age and annual income, I will consider whether the mean or median is more appropriate. The median can be useful when extreme observations may affect the mean. For categorical information, the most frequently occurring value can be considered through mode imputation. Forward filling or deleting incomplete records may also be appropriate in certain situations, but these methods should not be applied without considering the meaning of the data. I will explain the reason for choosing each method in a Markdown cell in the notebook, as requested in the task guidelines.

### 5.3 Checking Repeated Records

I will next check whether the dataset contains any completely repeated rows. Exact duplicates can make the same information appear more than once and may affect later calculations. Pandas provides a convenient way to identify and remove such records, and I will record how many exact duplicate rows are removed. I will also pay attention to records that look similar but have different Customer IDs. Similar-looking records are not automatically duplicates, since two different customers may share some details. Such observations need to be reviewed before any decision is made. This distinction is important because removing valid records could result in information being lost.

### 5.4 Making Entries Consistent

One thing that stands out in the dataset is that the same information is sometimes written in different ways. For example, the gender column includes entries such as Male, male and M. These entries refer to the same category but may be treated as different values by Python. I will bring such variations into a common format. The same approach will be used for customer status, where differences in capitalisation need to be corrected. Extra spaces in text entries will also be removed. The joining-date column requires particular attention because the dates do not all follow the same format, and some entries are invalid. I will convert valid dates into a proper datetime format and handle invalid entries appropriately.

### 5.5 Finding Unusual Values

I will use the Interquartile Range method to identify possible outliers in the numerical columns. This method is based on the spread of the middle 50 per cent of observations. The IQR is calculated by subtracting the first quartile from the third quartile. The lower and upper limits are then calculated as Q1 − 1.5 × IQR and Q3 + 1.5 × IQR. Any observation outside these limits will be flagged for examination. However, I do not consider every outlier to be an error. Some unusual values may be genuine observations, while others may have resulted from incorrect data entry. Depending on what the values represent, I will decide whether to retain, cap or remove them and explain the reason for the decision in the notebook.

### 5.6 Putting the Columns in the Correct Format

After dealing with the missing values and inconsistencies, I will check the data type of every column. This matters because Python handles numbers, dates and text differently. Customer_ID should be stored as text because it is used to identify a customer, not to perform mathematical calculations. Join_Date should be in datetime format, Age should be numerical, and Annual_Income should be stored as a suitable numerical type. Columns such as Name, Gender, City and Status should contain text or categorical information. Correcting these formats will make the dataset easier to work with in future analytical tasks.

### 5.7 Checking What Has Changed

Once the cleaning operations have been carried out, I will compare the original dataset with the final version. This comparison will cover the number of missing values, duplicate records, total rows and correctness of data types. It will help me understand whether the cleaning steps have actually improved the quality of the data. I will use the Python outputs to fill in the comparison table rather than assuming the results in advance.

| Data quality measure | Before cleaning | After cleaning |
|---|---|---|
| Missing values | To be calculated | To be calculated |
| Exact duplicate rows | To be calculated | To be calculated |
| Total number of rows | 25 | To be calculated |
| Total number of columns | 8 | 8 |
| Data type accuracy | To be checked | To be checked |

The final figures will be added after the notebook has been executed and the results have been checked.

### 5.8 Saving the Cleaned File

After completing and checking the cleaning process, I will save the updated dataset as a new CSV file named `Cleaned_Dataset.csv`. I will keep the original file unchanged so that it remains available for reference. Maintaining both versions will also make it easier to review the work and understand which changes were made during preprocessing.

## 6. Python Functions Used in the Project

I will use different Pandas and NumPy functions depending on the problem being handled. `pd.read_csv()` is used to bring the CSV file into Python, while `head()`, `shape` and `info()` help me examine its structure. To check missing information, I use `isnull().sum()`, and `duplicated()` helps identify exact duplicate rows. If duplicate rows are found, `drop_duplicates()` can be used to remove them. The `fillna()` function is useful for handling missing values, while `replace()` and `str.strip()` help correct inconsistent text entries and unnecessary spaces. For date conversion, I use `pd.to_datetime()`. I can also use `select_dtypes()` to work with columns of particular data types. The IQR calculations are used to flag potential outliers, and `to_csv()` allows me to save the final dataset. Each function has a specific purpose, and I will use it according to the issue identified during inspection.

## 7. Expected Project Files

The project will contain the original customer dataset, the notebook in which the cleaning work is carried out, the cleaned CSV file and this README document. I will also keep relevant screenshots or other supporting material in the project folder where necessary. Together, these files will allow someone visiting the repository to understand the dataset, follow the cleaning process and check the final output.

## 8. Folder Organisation

```text
DataAnalytics-L1-DataCleaning/
│
├── Data_Cleaning_Analysis.ipynb
├── OIBSIP_Messy_Customer_Dataset.csv
├── Cleaned_Dataset.csv
├── README.md
└── Screenshots/
```

The original CSV is kept separately from the cleaned version, while the notebook contains the code and explanations. This arrangement makes the project easier to follow and keeps the input and output files clearly separated.

## 9. What I Learned

This project has helped me understand that preparing data is an important part of the analytical process. Before starting any analysis, it is necessary to check whether the information is complete, consistent and stored correctly. Through this work, I am getting practical experience with missing-value treatment, duplicate checking, text standardisation, date conversion, outlier identification and data type correction. I am also learning to use Pandas more confidently and to explain why a particular cleaning method is suitable instead of applying functions without understanding their purpose. The comparison between the original and cleaned datasets will help me see the actual effect of the work.

## 10. Limitations of the Project

The dataset contains only 25 records and 8 columns, so it is mainly suitable for demonstrating the basic steps of data cleaning. It is synthetic and should not be treated as a source of information about actual customers. The small number of observations also means that statistical methods such as IQR need to be interpreted carefully. The decisions taken for missing values and unusual observations are based on the information available in this practice dataset and may differ when working with larger or real-world datasets.

## 11. Final Note

For me, this task is an opportunity to understand what happens before a dataset becomes ready for analysis. Rather than focusing only on the final CSV file, I want to understand the problems in the original data and the reasons behind each correction. The project follows the requirements of Oasis Infobyte Level 1, Task 3, beginning with a data quality report and covering missing values, duplicates, standardisation, outlier detection, data type correction, before-and-after comparison and the final export. By completing these steps and documenting the results, I aim to build a stronger foundation in practical data handling with Python.

---

## Internship Information

**Organisation:** Oasis Infobyte  
**Internship Domain:** Data Analytics  
**Task Level:** Level 1  
**Task Number:** Task 3 – Cleaning Data  
**Language:** Python  
**Libraries:** Pandas and NumPy  
**Working Environment:** Google Colab / Jupyter Notebook

## Author

Subhrajit Sinha
