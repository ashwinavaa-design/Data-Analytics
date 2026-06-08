# first going to import libaries
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt


#load the data set that imported
df = pd.read_csv("dirty_cafe_sales.csv")
df.head()


#basics information 
print(df.shape)
print(df.columns)
df.info()


#the main step data cleaning Remove unwanted column
if "Unnamed: 0" in df.columns:
    df = df.drop(columns=["Unnamed: 0"])

# Replace '?' with NaN
df = df.replace('?', np.nan)

# Drop duplicates
df = df.drop_duplicates()


#data preprocessing
df['Quantity'] = pd.to_numeric(df['Quantity'], errors='coerce')
df['Price Per Unit'] = pd.to_numeric(df['Price Per Unit'], errors='coerce')
df['Total Spent'] = pd.to_numeric(df['Total Spent'], errors='coerce')


#in this coverting date column
df['Transaction Date'] = pd.to_datetime(df['Transaction Date'], errors='coerce')


df = df.dropna()


#total sales distribution
plt.hist(df['Total Spent'])
plt.title("Total Spending Distribution")
plt.show()


#Most Sold Items
df['Item'].value_counts().plot(kind='bar')
plt.title("Most Sold Items")
plt.show()


#Payment Method Usage
df['Payment Method'].value_counts().plot(kind='bar')
plt.title("Payment Methods")
plt.show()


#Location-wise Sales
df.groupby('Location')['Total Spent'].sum().plot(kind='bar')
plt.title("Sales by Location")
plt.show()


#Quantity vs Total Spent
plt.scatter(df['Quantity'], df['Total Spent'])
plt.title("Quantity vs Total Spent")
plt.xlabel("Quantity")
plt.ylabel("Total Spent")
plt.show()


#to save the cleaned data set 
df.to_csv("cleaned_sales_data.csv", index=False)