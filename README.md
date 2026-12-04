#Eda_Task_07
🎓 Student Performance Analysis
Exploratory Data Analysis (EDA) with Python
Explore student exam scores, understand the dataset, and prepare clean data using Python.
� � �
📌 About the Project
This project performs Exploratory Data Analysis (EDA) on the StudentsPerformance dataset using Python.
The notebook explores student information and exam scores, summarizes score distributions, checks for missing values, identifies potential outliers, and exports a processed CSV file.
Project goal: Understand the structure and quality of student performance data through a clear, step-by-step EDA workflow.
📊 Dataset Overview
Detail
Description
Dataset
StudentsPerformance - StudentsPerformance.csv
Number of rows
1,000 students
Number of original columns
8
Score columns
Math, reading, and writing
Other fields
Gender, race/ethnicity, parental education, lunch, and test preparation
🧾 Main Features
gender
race/ethnicity
parental level of education
lunch
test preparation course
math score
reading score
writing score
🔍 Analysis Workflow
Step
Task
Description
1
Load
Reads the CSV file into a pandas DataFrame
2
Inspect
Checks rows, columns, data types, and sample records
3
Summarize
Generates descriptive statistics
4
Validate
Checks columns for missing values
5
Standardize
Trims whitespace and converts categorical text to lowercase
6
Analyze
Calculates mean, median, standard deviation, and quartiles
7
Feature engineering
Calculates total marks and percentage
8
Outlier detection
Checks score columns for potential outliers using the IQR rule
9
Export
Saves the processed data as a CSV file
🧮 Calculations
The notebook creates two additional fields from the three subject scores.
Total marks
df["total marks"] = (
    df["math score"]
    + df["reading score"]
    + df["writing score"]
)
Percentage
df["percentage"] = (df["total marks"] / 300) * 100
🧰 Tools & Libraries
Python
pandas
NumPy
Matplotlib
Seaborn
Jupyter Notebook
⚙️ Installation
Install the required libraries:
pip install pandas numpy matplotlib seaborn notebook
▶️ How to Run
Keep the notebook and dataset CSV file in the same folder.
Open a terminal in that folder.
Start Jupyter Notebook:
jupyter notebook
Open EDA_task7 (1).ipynb.
Run the notebook cells from top to bottom.
📂 Dataset File Path
If the notebook uses a Google Colab path:
df = pd.read_csv("/content/StudentsPerformance - StudentsPerformance.csv")
For local execution, use:
df = pd.read_csv("StudentsPerformance - StudentsPerformance.csv")
📁 Project Structure
Student-Performance-EDA/
├── README.md
├── EDA_task7 (1).ipynb
├── StudentsPerformance - StudentsPerformance.csv
└── Student_Performance_Cleaned.csv
📤 Output
After the notebook runs successfully, it exports:
Student_Performance_Cleaned.csv
The processed dataset includes the additional total marks and percentage columns.
⚠️ Notes
The IQR method identifies potential outliers; it does not prove that a score is incorrect.
Missing values are checked, but they are not imputed in the current workflow.
Outlier rows are not removed in the current workflow.
Plotting libraries are imported, but the current notebook does not generate charts.
The exported CSV file is saved in the notebook's current working directory.
Made with Python 🐍 | Student Performance EDA 📊
