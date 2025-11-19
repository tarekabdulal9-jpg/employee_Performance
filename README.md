import pandas as pd
import numpy as np
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import LabelEncoder
Department_nu = LabelEncoder()
data['Department_nu'] = encoder.fit_transform(data['Department'])
import os
import matplotlib.pyplot as plt
data=pd.read_excel("Employee_Performance_Data.xlsx")
data.head()
data.info()
data.describe()
data.shape
data.columns
data.isna().sum()
data.duplicated().sum()
data.tail()
data["Name"].count()
data["Age"].max()
data["Department"].value_counts()
depart_name=data.groupby(["Name","Department"])["Training_Hours"].sum()
print(depart_name)
max_mouth=data.groupby(["Name","Department"])["Monthly_Performance"].max()
print(max_mouth)
plt.scatter(data["Training_Hours"],data["Monthly_Performance"])
plt.title("the diffrent between Training_Hours and Monthly_Performance ")
plt.xlabel("Training_Hours")
plt.ylabel("Monthly_Performance")
plt.scatter(data["Attendance_Days"],data["Monthly_Performance"])
plt.title("the diffrent between Attendance_Days and Monthly_Performance ")
plt.xlabel("Attendance_Days")
plt.ylabel("Monthly_Performance")
plt.bar(data["Name"],data["Monthly_Performance"])
plt.title("diffrents")
plt.xlabel("Name")
plt.ylabel("Monthly_Performance")
x=data[["Training_Hours","Attendance_Days","Department_nu"]]
y=data["Monthly_Performance"]
x_train,x_test,y_train,y_test=train_test_split(x,y,test_size=0.2,random_state=42)
model=LinearRegression()
model.fit(x,y)
coef=model.coef_
intercept=model.intercept_
print("coef",coef)
print("intercept",intercept)
new_employer = pd.DataFrame({'Training_Hours': [6], 'Attendance_Days': [22],'Department_nu':[4]})
y_pred = model.predict(new_employer)
print("y_pred:",y_pred)
