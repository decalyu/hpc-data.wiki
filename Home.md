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

### **Download YouTube Trending Videos Dataset**

1️⃣ Open the **HPC Terminal** in JupyterLab.  
2️⃣ Run the following command to download the dataset:
```bash
mkdir -p ~/youtube_trending && cd ~/youtube_trending
kaggle datasets download -d datasnaek/youtube-new
unzip youtube-new.zip
```

### **Load the Dataset in Jupyter Notebook**

Copy and paste the following code into a new code cell in your Jupyter Notebook:
```python
import pandas as pd  # Pandas helps us work with structured data like tables

# Load the dataset
file_path = "~/youtube_trending/USvideos.csv"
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
df["publish_time"] = pd.to_datetime(df["publish_time"])  # Convert to datetime format
```

3️⃣ **Drop unnecessary columns:**  
```python
df.drop_duplicates(inplace=True)  # Remove duplicate entries
```

✅ Now your data is clean and ready for analysis!

---

## 📊 **Step 4: Data Visualization**

### **1. Trending Video Categories**
```python
import matplotlib.pyplot as plt
import seaborn as sns

plt.figure(figsize=(12, 5))
sns.countplot(x=df["category_id"])
plt.title("Trending Videos by Category")
plt.xlabel("Category ID")
plt.ylabel("Count")
plt.show()
```
✅ This will show the distribution of trending videos across different categories.

### **2. Engagement Analysis: Likes vs. Dislikes**
```python
sns.scatterplot(x=df["likes"], y=df["dislikes"])
plt.xlabel("Likes")
plt.ylabel("Dislikes")
plt.title("Likes vs. Dislikes on Trending Videos")
plt.show()
```
✅ This will help analyze the engagement dynamics on trending videos.

---

## 💾 **Step 5: Save and Transfer Cleaned Data**

### **Save the Cleaned Dataset on HPC**
```python
df.to_csv("~/youtube_trending/cleaned_youtube_trending.csv", index=False)
```

### **Download Data to Your Local Machine**
On your local terminal, run:
```bash
scp your_username@csusb-hpc.edu:~/youtube_trending/cleaned_youtube_trending.csv .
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



