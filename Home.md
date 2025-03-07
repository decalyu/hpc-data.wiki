# 🚀✨ **Workshop 2: 📊 Visualizing AI Data on CSUSB HPC!** ✨🚀

## 🎯 **Goal**

📊 Learn how to **access CSUSB HPC, clean, analyze, and visualize** real-world datasets using Python tools like Pandas and Seaborn. No prior experience needed—just bring your **curiosity and creativity**! 🚀

---

## 📌 **Step 1: Access CSUSB HPC and Launch JupyterLab**

1️⃣ Open your browser and go to **[CSUSB HPC Portal](https://csusb-hpc.nrp-nautilus.io/)**.  
2️⃣ Log in with your **CSUSB HPC credentials**.  
3️⃣ Click on **JupyterLab** to launch the interactive environment.  
4️⃣ In JupyterLab, open a new notebook:  
   - Click **File** → **New Notebook**.  
   - Select **Python 3 (ipykernel)** as the kernel. ✅  

---

## 📚 **Step 2: Download and Load the Dataset**

### **Download Bike Sharing Dataset**

1️⃣ Open the **HPC Terminal** in JupyterLab.  
2️⃣ Run the following command to download the dataset:
```bash
mkdir -p ~/bike_sharing && cd ~/bike_sharing
wget https://archive.ics.uci.edu/ml/machine-learning-databases/00275/Bike-Sharing-Dataset.zip
unzip Bike-Sharing-Dataset.zip
```

### **Load the Dataset in Jupyter Notebook**

Copy and paste the following code into a new code cell in your Jupyter Notebook:
```python
import pandas as pd  # Pandas helps us work with structured data like tables

# Load the dataset
file_path = "~/bike_sharing/day.csv"
df = pd.read_csv(file_path)

# Display the first few rows
df.head()
```

✅ This should display the first few rows of the dataset!

---

## 🧹 **Step 3: Cleaning the Data**

1️⃣ **Check for missing values:**  
```python
print(df.isnull().sum())  # Shows count of missing values in each column
```

2️⃣ **Convert date column:**  
```python
df["dteday"] = pd.to_datetime(df["dteday"])  # Convert to datetime format
```

3️⃣ **Drop unnecessary columns:**  
```python
df.drop(["instant"], axis=1, inplace=True)  # Remove column that isn't needed
```

✅ Now your data is clean and ready for analysis!

---

## 📊 **Step 4: Data Visualization**

### **1. Histogram: Rental Count Distribution**
```python
import matplotlib.pyplot as plt
import seaborn as sns

sns.histplot(df["cnt"], bins=30, kde=True)
plt.title("Distribution of Bike Rentals")
plt.show()
```
✅ This will show how rental counts are distributed across the dataset.

### **2. Scatter Plot: Temperature vs. Rentals**
```python
sns.scatterplot(x=df["temp"], y=df["cnt"])
plt.xlabel("Temperature")
plt.ylabel("Bike Rentals")
plt.title("Bike Rentals vs Temperature")
plt.show()
```
✅ This will help us see if temperature affects bike rentals.

### **3. Box Plot: Rentals on Different Weekdays**
```python
sns.boxplot(x=df["weekday"], y=df["cnt"])
plt.xlabel("Weekday (0=Sunday, 6=Saturday)")
plt.ylabel("Bike Rentals")
plt.title("Bike Rentals by Weekday")
plt.show()
```
✅ This helps identify usage trends across the week.

---

## 💾 **Step 5: Save and Transfer Cleaned Data**

### **Save the Cleaned Dataset on HPC**
```python
df.to_csv("~/bike_sharing/cleaned_bike_sharing.csv", index=False)
```

### **Download Data to Your Local Machine**
On your local terminal, run:
```bash
scp your_username@csusb-hpc.edu:~/bike_sharing/cleaned_bike_sharing.csv .
```
✅ Now you have the cleaned dataset on your local computer!

---

## 🎯 **Next Steps**

🎉 Congratulations! You learned how to:
✅ Access CSUSB HPC & JupyterLab 🖥️  
✅ Download and load real-world datasets 🔍📂  
✅ Clean missing values and preprocess data 🧹✨  
✅ Analyze and visualize data with Python 📊🎨  
✅ Save and transfer your work from HPC 🚀  

🔜 Next Workshop: **Building an AI Model on HPC! 🤖**  

🔗 **Additional Resources:**  
- [CSUSB HPC Guide](https://csusb-hpc.nrp-nautilus.io/)  
- [Google Colab](https://colab.research.google.com/)  
- [Python Pandas](https://pandas.pydata.org/)  
- [Seaborn Documentation](https://seaborn.pydata.org/)  

🎉 **You did it! Keep exploring AI, and see you at the next workshop!** 🚀

