# EXNO-6-DS-DATA VISUALIZATION USING SEABORN LIBRARY

# Aim:
  To Perform Data Visualization using seaborn python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding and Output:
~~~python
# Step 1: Import necessary libraries
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
# Set visualization style
sns.set(style="whitegrid")
plt.rcParams['figure.figsize'] = (10, 6)
# Step 2: Load the Titanic dataset
df = pd.read_csv("https://raw.githubusercontent.com/mwaskom/seaborn-data/master/titanic.csv")
print("Dataset Loaded Successfully!\n")
print(df.head())
# Step 3: Visualize missing values using a heatmap
plt.figure(figsize=(10, 6))
sns.heatmap(df.isnull(), cbar=False, cmap='viridis', yticklabels=False)
plt.title("Missing Values Heatmap")
plt.show()
# Step 4: Countplot - Number of passengers by gender
sns.countplot(x='sex', data=df, palette='Set2')
plt.title("Count of Passengers by Gender")
plt.xlabel("Sex")
plt.ylabel("Count")
plt.show()
# Step 5: Countplot - Survival status by passenger class
sns.countplot(x='survived', hue='pclass', data=df, palette='Set1')
plt.title("Survival Count by Passenger Class")
plt.xlabel("Survived (0 = No, 1 = Yes)")
plt.ylabel("Count")
plt.legend(title='Pclass')
plt.show()
# Step 6: Histogram - Distribution of passenger ages
sns.histplot(data=df, x='age', kde=True, bins=30, color='skyblue')
plt.title("Age Distribution of Passengers")
plt.xlabel("Age")
plt.ylabel("Frequency")
plt.show()
# Step 7: Boxplot - Age vs Passenger Class
sns.boxplot(x='pclass', y='age', data=df, palette='pastel')
plt.title("Age Distribution Across Passenger Classes")
plt.xlabel("Passenger Class")
plt.ylabel("Age")
plt.show()
# Step 8: Pairplot - Relationships among numerical features
sns.pairplot(df[['age', 'fare', 'pclass', 'survived']], hue='survived', palette='coolwarm')
plt.suptitle("Pairwise Relationships", y=1.02)
plt.show()
# Step 9: Correlation heatmap
corr = df.corr()
sns.heatmap(corr, annot=True, cmap='Blues', linewidths=0.5)
plt.title("Correlation Matrix Heatmap")
plt.show()
~~~

## output:
<img width="812" height="343" alt="Screenshot 2026-12-08 205850" src="https://github.com/user-attachments/assets/0c694d67-6481-471a-b1b9-9d59bdb804ca" />

<img width="413" height="493" alt="Screenshot 2026-12-08 205922" src="https://github.com/user-attachments/assets/ab1e4f43-2178-48ed-a88d-6ed3991f68a0" />

<img width="562" height="701" alt="Screenshot 2026-12-08 210016" src="https://github.com/user-attachments/assets/0b08ad5d-cca3-49df-92c9-edd6fa68b7f9" />

<img width="411" height="567" alt="Screenshot 2026-12-08 210117" src="https://github.com/user-attachments/assets/b925a466-fe08-4e19-9c9f-66d555ac8270" />

<img width="1013" height="597" alt="Screenshot 2026-12-08 210151" src="https://github.com/user-attachments/assets/cb44b316-0581-4eaa-be74-52ff7b97d95b" />


# Result:
Thus the code and output verfied
