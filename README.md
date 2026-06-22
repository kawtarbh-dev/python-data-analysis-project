# Python Data Analysis Project
This project analyzes a dataset using Python.

## Features:
-data analysis with pandas
-visualization with matplotlib
-gender and age analysis 

## Tools:
-Python
-pandas
-matplotlib

# This is my project :

import pandas as pd
import matplotlib.pyplot as plt

# Create dataset
data = {
    "Name": ["Ali", "Sara", "Yassine", "Lina", "Omar"],
    "Age": [20, 22, 19, 21, 23],
    "Gender": ["M", "F", "M", "F", "M"]
}

# Create DataFrame
df = pd.DataFrame(data)

# Display data
print(df)

# Basic statistics
print("Average age:", df["Age"].mean())
print("Max age:", df["Age"].max())
print("Min age:", df["Age"].min())

# Gender count
print(df["Gender"].value_counts())

# -------- Gender Chart --------
plt.figure()

gender_counts = df["Gender"].value_counts()
gender_counts.plot(kind='bar')

plt.title("Gender Distribution")
plt.xlabel("Gender")
plt.ylabel("Count")

plt.savefig("gender_chart.png")

# -------- Age Chart --------
plt.figure()

df["Age"].plot(kind='hist')

plt.title("Age Distribution")
plt.xlabel("Age")

plt.savefig("age_chart.png")

# -------- Save data --------
df.to_csv("data_output.csv", index=False)

print("Project completed successfully!")
