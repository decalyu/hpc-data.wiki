# 🚀✨ **Workshop 2: 📊 Visualize AI Data on HPC!** ✨🚀

# 🎯 **Goal**

📊 Learn how to **clean, analyze, and visualize** real-world datasets using Python tools like Pandas and Seaborn. No prior experience needed—just bring your **curiosity and creativity**! 🚀

---
## 📌 **What You Will Learn 🧠💡**

✅ Access HPC Terminal via JupyterHub – Log in and navigate CSUSB HPC 🖥️

✅ Install Dependencies and Download Dataset – Set up tools and fetch real-world data 📂🔍

✅ Load and Clean the Dataset – Handle missing values and prepare data for analysis 🧹✨

✅ Visualize Data with Charts – Create bar charts, scatter plots, and histograms 📊🎨

✅ Save and Transfer Cleaned Data – Store processed data and download it locally 💾🔄

---


## 🔍 **1: Access HPC Terminal via JupyterHub**

1️⃣ Go to [CSUSB HPC](https://csusb-hpc.nrp-nautilus.io).

2️⃣ Click **CI Logon** to log in using your school account.

3️⃣ Select the GPU model that best fits your needs

4️⃣ After logging in, Welcome to JupyterLab.

✅ You're ready to go!

---

## 💻 **2. Install Dependencies, Setup Kaggle, and Download Dataset**

### **Step 1: Open Terminal in JupyterLab**
1️⃣ **Click Terminal to open a command-line interface**  
2️⃣ In the terminal, paste and run the following commands:

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/67cad04a-c6ec-8011-ad7b-09641bf45380)

```bash
# Install essential Python libraries for data analysis and visualization
pip install --user pandas seaborn matplotlib kaggle  
# Temporarily add Kaggle to your system PATH
export PATH=~/.local/bin:$PATH  
# Permanently add Kaggle to your system PATH
echo 'export PATH=~/.local/bin:$PATH' >> ~/.bashrc  
# Apply the changes immediately
source ~/.bashrc  
# Create a new directory for your dataset and navigate into it
mkdir -p ~/playstore_data && cd ~/playstore_data  
# Download the Google Playstore dataset from Kaggle
kaggle datasets download -d gauthamp10/google-playstore-apps  
# Unzip the downloaded dataset
unzip google-playstore-apps.zip  
# List the extracted files to confirm successful download
ls -lh  
```

▶ **Click Run (▶) and check the output.**

✅ Dependencies installed, Kaggle configured, and dataset downloaded successfully! 🎉



---


## 💾 **3: Load the Dataset into Jupyter Notebook**

### **Step 2: Open the /playstore_data/ Directory**
1️⃣ Navigate to **/playstore_data/** in JupyterLab.  
2️⃣ Inside the folder, create a new **Python 3 (ipykernel)** notebook.  

### **Step 3: Run the Following Code in a New Cell**
1️⃣ In the next available cell, add the following code.

2️⃣ Paste and run the following code:

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/67cad0ae-d564-8011-ac8c-0108237ee338)

```python
!pip install pandas 
import pandas as pd  # Pandas helps us handle structured data

# Load the Google Playstore dataset into a DataFrame
playstore_df = pd.read_csv("~/playstore_data/Google-Playstore.csv")

# Display the first few rows of the dataset
playstore_df.head()
```

▶ **Click Run (▶) and check the output.**

✅ You should now see your dataset displayed! 🎉



---

## 🧹 **4. Cleaning the Data**

### **Step 4: Run the Following Code in a New Cell**

1️⃣ In the next available cell, add the following code.
2️⃣ Paste and run the following code:

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/67cad0fe-1c0c-8011-bf8b-a939a5f6f034)

```python
# Check for missing values
print(playstore_df.isnull().sum())  # Shows count of missing values per column

# Remove missing values and duplicates
playstore_df.dropna(inplace=True)  # Remove rows with missing values
playstore_df.drop_duplicates(inplace=True)  # Remove duplicate rows

# Display cleaned dataset
playstore_df.head()  # Show cleaned data table
```

▶ **Click Run (▶) and check the output.**



✅ No more missing values! Everything is clean and ready for analysis. 🎉

---

## 🎨  **5: Data Visualization**

### 📊 **Bar Chart: Trending Video Categories**

### **Step 5: Add a New Code Cell**

1️⃣ Click **+ Code** to add another code cell.

2️⃣ Copy and paste the following code:

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/67cad140-f288-8011-a529-f3cd2ce37bd7)

```python
import matplotlib.pyplot as plt  # Import Matplotlib for plotting
import seaborn as sns  # Import Seaborn for advanced visualizations

plt.figure(figsize=(12, 5))  # Set the figure size to make the plot more readable
sns.countplot(x=df["category_id"])  # Create a count plot to show the distribution of category IDs
plt.title("Trending Videos by Category")  # Set the title of the plot
plt.xlabel("Category ID")  # Label the x-axis as "Category ID"
plt.ylabel("Count")  # Label the y-axis as "Count" to show frequency
plt.show()  # Display the plot

```

▶ **Click Run (▶) and check the output.**

🎯 Challenge: Reclassify App Categories!

Modify the dataset by changing the category of two apps to "Productivity" to observe how it affects the visualization.

💡Extra Tip: Choose apps from different categories and compare changes in the bar chart.

✅ This will show the distribution of trending videos across different categories.

---

### 📊 **Scatter Plot: Engagement Analysis (Likes vs. Dislikes)**

### **Step 6: Add a New Code Cell**

1️⃣ Click **+ Code** to add another code cell.

2️⃣ Copy and paste the following code:

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/67cad19b-a288-8011-be1e-5ba3814f23f6)

```python
sns.scatterplot(x=df["likes"], y=df["dislikes"])  # Create a scatter plot showing the relationship between likes and dislikes
plt.xlabel("Likes")  # Label the x-axis as "Likes"
plt.ylabel("Dislikes")  # Label the y-axis as "Dislikes"
plt.title("Likes vs. Dislikes on Trending Videos")  # Set the title of the plot
plt.show()  # Display the plot
```

▶ **Click Run (▶) and check the output.**

✅ This will help analyze the engagement dynamics on trending videos.

---

### 📊 **Histogram: App Ratings**

### **Step 7: Add a New Code Cell**

1️⃣ Click **+ Code** to add another code cell.

2️⃣ Copy and paste the following code:

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/67cad211-0d0c-8011-8135-a47809d946e2)

```python
# Import visualization libraries
import seaborn as sns  # For beautiful graphs
import matplotlib.pyplot as plt  # For customizing plots

# Create a histogram of app ratings
plt.figure(figsize=(12, 6))  # Set plot size
sns.histplot(playstore_df["Rating"], bins=30, kde=True)  # Histogram with distribution line
plt.title("Distribution of App Ratings")  # Chart title
plt.xlabel("Rating")  # Label for X-axis
plt.ylabel("Frequency")  # Label for Y-axis
plt.show()  # Display the plot
```

▶ **Click Run (▶) and check the output.**

✅ A colorful histogram appears, showing app rating trends! 🎉

---

## 💾 **6: Save and Transfer Cleaned Data**

### **Step 8: Save the Cleaned Dataset on HPC**

1️⃣ Click **+ Code** to add another code cell.

2️⃣ Copy and paste the following code:


🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/67cad26e-8ffc-8011-ad71-81eb63ba4d02)
```python
playstore_df.to_csv("~/playstore_data/cleaned_playstore_data.csv", index=False)

```

▶ **Click Run (▶) and check the output.**


✅ The cleaned dataset is now saved on HPC.

### **Step 9: Download Data to Your Local Machine via JupyterLab**

1️⃣ Open JupyterLab in your browser.

2️⃣ Navigate to the folder **`youtube_trending`** where your cleaned dataset is stored.

3️⃣ Right-click on **`cleaned_youtube_trending.csv`** and select **Download**.

4️⃣ The file will be saved to your local computer.

✅ Now you have the cleaned dataset on your local machine! 🎉

---

## 🎯 **7. Wrap-Up & Next Steps**

🎉 Congratulations! You learned how to:

✅ Access CSUSB HPC & JupyterLab 🖥️  
✅ Download and load real-world datasets 🔍📂  
✅ Clean missing values and preprocess data 🧹✨  
✅ Analyze and visualize data with Python 📊🎨  
✅ Save and transfer your work from HPC 🚀  

🚀 **Next Workshop: Building an AI Model on HPC! 🤖**  

## 🔗 **Additional Resources**  

- [JupyterBook: Introduction](https://jupyterbook.org/en/stable/intro.html) 📖  
- [JupyterBook: Interactive data visualization](https://jupyterbook.org/en/stable/interactive/interactive.html) 🎛️  
- [Microsoft Learn: Introduction to HPC & Big Data](https://learn.microsoft.com/en-us/training/modules/explore-hpc-big-data/) 🖥️  
- [NVIDIA HPC Documentation](https://developer.nvidia.com/hpc-sdk) 🚀  

🎉 **You did it! Keep exploring AI, and see you at the next workshop!** 🚀




