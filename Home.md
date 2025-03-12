# 🚀✨ **Workshop 2: 📊 Visualize AI Data on HPC!** ✨🚀

## 🎯 **Goal**

📊 Learn how to **clean, analyze, and visualize** real-world datasets using Python tools like Pandas and Seaborn. No prior experience needed—just bring your **curiosity and creativity**! 🚀

---
## 📌 **What You Will Learn 🧠💡**

✅ Access HPC Terminal via JupyterHub – Log in and navigate CSUSB HPC 🖥️<br>
✅ Install Dependencies and Download Dataset – Set up tools and fetch real-world data 📂🔍<br>
✅ Load and Clean the Dataset – Handle missing values and prepare data for analysis 🧹✨<br>
✅ Visualize Data with Charts – Create bar charts, scatter plots, and histograms 📊🎨<br>
✅ Save and Transfer Cleaned Data – Store processed data and download it locally 💾🔄<br>

---


## 🔍 **1: Access HPC Terminal via JupyterHub**

1️⃣ Go to [CSUSB HPC](https://csusb-hpc.nrp-nautilus.io).<br>
2️⃣ Click **CI Logon** to log in using your school account.<br>
3️⃣ Select the GPU model that best fits your needs.<br>
4️⃣ After logging in, Welcome to JupyterLab.<br>
✅ You're ready to go!

---

## 💻 **2. Install Dependencies, Setup Kaggle, and Download Dataset**

### **Open Terminal in JupyterLab**
1️⃣ **Click Terminal to open a command-line interface** <br> 
2️⃣ In the terminal, paste and run the following commands:<br>

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/67cfd2f4-b0ec-8011-9d19-9381a2369495)

```bash
# Install essential Python libraries for data analysis and visualization
pip install --user pandas seaborn matplotlib 

# Create a dataset storage directory
mkdir -p ~/playstore_data && cd ~/playstore_data

# Download Kaggle dataset
curl -L -o google-playstore-apps.zip \
  https://www.kaggle.com/api/v1/datasets/download/gauthamp10/google-playstore-apps

# Unzip dataset
unzip google-playstore-apps.zip

# List extracted files
ls -lh
```

3️⃣ **Click Run (▶) and check the output.**

✅ Dependencies installed, Kaggle configured, and dataset downloaded successfully! 🎉



---


## 💾 **3: Load the Dataset into Jupyter Notebook**

### **Step 1: Open the /playstore_data/ Directory**
1️⃣ Navigate to **/playstore_data/** in JupyterLab.<br>
2️⃣ Inside the folder, create a new **Python 3 (ipykernel)** notebook.  

### **Step 2: Run the Following Code in a New Cell**
3️⃣ In the next available cell, add the following code.<br>
4️⃣ Paste and run the following code:<br>

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/67cad0ae-d564-8011-ac8c-0108237ee338)

```python
import pandas as pd  # Pandas helps us handle structured data

# Load the Google Playstore dataset into a DataFrame
playstore_df = pd.read_csv("~/playstore_data/Google-Playstore.csv")

# Display the first few rows of the dataset
playstore_df.head()
```

5️⃣ **Click Run (▶) and check the output.**

✅ You should now see your dataset displayed! 🎉



---

## 🧹 **4. Cleaning the Data**

###Run the Following Code in a New Cell**

1️⃣ In the next available cell, add the following code.<br>
2️⃣ Paste and run the following code:<br>

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/67cfd623-b2e4-8011-a920-cd79f3b128f2)

```python
# Check for missing values
print(playstore_df.isnull().sum())  # Shows count of missing values per column

# Remove missing values and duplicates
playstore_df.dropna(inplace=True)  # Remove rows with missing values
playstore_df.drop_duplicates(inplace=True)  # Remove duplicate rows

# Display cleaned dataset
playstore_df.head()  # Show cleaned data table

# Check all columns
print(playstore_df.columns) 
```

3️⃣ **Click Run (▶) and check the output.**

✅ No more missing values! Everything is clean and ready for analysis. 🎉

---

## 🎨  **5: Data Visualization**

### 📊 **Bar Chart: Trending Video Categories**

### **Step 1: Add a New Code Cell**

1️⃣ Click **+ Code** to add another code cell.<br>
2️⃣ Copy and paste the following code:<br>

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/67cfd33d-4c88-8011-bb42-42bf827bb5b1)

```python
import matplotlib.pyplot as plt  # Import Matplotlib for creating plots
import seaborn as sns  # Import Seaborn for advanced data visualization

# Set the figure size for better readability
plt.figure(figsize=(12, 8))
# Create a count plot to visualize the number of apps in each category
# `order` ensures that categories are displayed in descending order based on frequency
sns.countplot(y=playstore_df["Category"], order=playstore_df["Category"].value_counts().index)
# Set the title of the plot to describe the visualization
plt.title("Most Common App Categories")  
# Label the x-axis as "Count" to indicate the number of apps in each category
plt.xlabel("Count")  
# Label the y-axis as "Category" to show different app categories
plt.ylabel("Category")  
# Display the plot
plt.show()


```

3️⃣ **Click Run (▶) and check the output.**

✅ This will show the distribution of trending videos across different categories.

<img src="https://github.com/user-attachments/assets/f1b02bca-fee0-474e-8e44-d92fe9586a74" width="500">

🎯 Challenge: Modify the dataset by changing the x-axis column in the bar chart from "Category" to "Content Rating".

💡 Extra Tip: Edit the sns.countplot(x=playstore_df["Category"]) section and replace "Category" with "Content Rating".



### 📊 **Scatter Plot: Engagement Analysis (Likes vs. Dislikes)**

### **Step 2: Add a New Code Cell**

1️⃣ Click **+ Code** to add another code cell.<br>
2️⃣ Copy and paste the following code:<br>

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/67cfd381-d25c-8011-87d7-fb11026ac137)

```python
# Set the figure size to improve readability
plt.figure(figsize=(10, 5))
# Create a scatter plot showing the relationship between the number of ratings and the app rating
sns.scatterplot(x=playstore_df["Rating Count"], y=playstore_df["Rating"])
# Set the x-axis label to indicate the number of ratings an app has received
plt.xlabel("Number of Ratings")  
# Set the y-axis label to indicate the app's rating score
plt.ylabel("App Rating")  
# Set the title to provide context about the visualization
plt.title("Ratings vs. Rating Count")  
# Display the plot
plt.show()

```

3️⃣ **Click Run (▶) and check the output.**

✅ This will help analyze the engagement dynamics on trending videos.

<img src="https://github.com/user-attachments/assets/2d168f74-9db8-4acd-b07b-594f16a784ac" width="500">

### 📊 **Histogram: App Ratings**

### **Step 3: Add a New Code Cell**

1️⃣ Click **+ Code** to add another code cell.<br>
2️⃣ Copy and paste the following code:<br>

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/67cad211-0d0c-8011-8135-a47809d946e2)

```python
# Create a histogram of app ratings
plt.figure(figsize=(12, 6))  # Set plot size
sns.histplot(playstore_df["Rating"], bins=30, kde=True)  # Histogram with distribution line
plt.title("Distribution of App Ratings")  # Chart title
plt.xlabel("Rating")  # Label for X-axis
plt.ylabel("Frequency")  # Label for Y-axis
plt.show()  # Display the plot
```

3️⃣ **Click Run (▶) and check the output.**

✅ A colorful histogram appears, showing app rating trends! 🎉

<img src="https://github.com/user-attachments/assets/49801895-3673-4c37-80f7-5a11123f975b" width="500">

---

## 💾 **6: Save and Transfer Cleaned Data**

### **Step 1: Save the Cleaned Dataset on HPC**

1️⃣ Click **+ Code** to add another code cell.<br>
2️⃣ Copy and paste the following code:<br>


🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/67cad26e-8ffc-8011-ad71-81eb63ba4d02)
```python
playstore_df.to_csv("~/playstore_data/cleaned_playstore_data.csv", index=False)

```

3️⃣ **Click Run (▶) and check the output.**


✅ The cleaned dataset is now saved on HPC.

### **Step 2: Download Data to Your Local Machine via JupyterLab**

1️⃣ Open JupyterLab in your browser.<br>
2️⃣ Navigate to the folder **`youtube_trending`** where your cleaned dataset is stored.<br>
3️⃣ Right-click on **`cleaned_youtube_trending.csv`** and select **Download**.<br>
4️⃣ The file will be saved to your local computer.<br>
✅ Now you have the cleaned dataset on your local machine! 🎉<br>

---

## 🎯 **7. Wrap-Up & Next Steps**

🎉 Congratulations! You learned how to:

✅ Access CSUSB HPC & JupyterLab 🖥️  
✅ Download and load real-world datasets 🔍📂  
✅ Clean missing values and preprocess data 🧹✨  
✅ Analyze and visualize data with Python 📊🎨  
✅ Save and transfer your work from HPC 🚀  

🚀 **Next Workshop: [Building an AI Model on HPC!🤖](https://github.com/DrAlzahrani/HPC-AI-Resources/wiki/)**  

## 🔗 **Additional Resources**  

- [JupyterBook: Introduction](https://jupyterbook.org/en/stable/intro.html) 
- [JupyterBook: Interactive data visualization](https://jupyterbook.org/en/stable/interactive/interactive.html)  
- [Microsoft Learn: Introduction to HPC & Big Data](https://learn.microsoft.com/en-us/training/modules/explore-hpc-big-data/) 

🎉 **You did it! Keep exploring AI, and see you at the next workshop!** 🚀




