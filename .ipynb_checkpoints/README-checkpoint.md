<h1 align="center">🧹 JSON Data Cleaning & Recommendation System</h1>
<p align="center">
A <b>Python-based project</b> that cleans JSON datasets and builds <b>Friend & Page Recommendation Systems</b> using simple algorithms and data handling techniques.
</p>

---

## 🚀 Overview

This project demonstrates how to:
- Clean messy JSON data (remove duplicates, handle missing values)
- Build a basic **friend recommendation system**
- Build a simple **page recommendation system**
- Use only core Python (no external libraries like Pandas)

The dataset represents users, their friends, and liked pages — similar to a social network environment.

---


---

## 🧠 Features

✅ Removes users with missing or empty names  
✅ Eliminates duplicate entries in the friends list  
✅ Handles invalid or unhashable data types  
✅ Friend recommendation system based on mutual friends  
✅ Page recommendation system based on friends' liked pages  
✅ Clean, modular, and well-documented code  

---

## ⚙️ How It Works

### 🧹 1. Data Cleaning
- Loads the data from `data.json`
- Removes entries with empty names  
- Removes duplicate friends using `set()` and ensures lists remain hashable  
- Saves the cleaned data to `cleaned_data.json`

### 🧑‍🤝‍🧑 2. Friend Recommendation
Recommends new friends to each user based on **mutual connections**:
- If two users share mutual friends, they are recommended to each other.

### 📄 3. Page Recommendation
Recommends pages based on:
- Pages liked by friends  
- Common interests among connected users  

---

## 🧰 Tech Stack

| Component | Description |
|------------|--------------|
| 💻 Language | Python 3 |
| 📄 Data Format | JSON |
| 📦 Libraries Used | `json`, `collections`, `itertools` |
| 🧪 Environment | Jupyter Notebook |

---

## 🏁 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/Adarsh-Thakur12/-JSON-Data-Cleaning-Recommendation-System.git
   cd json-data-cleaning-and-recommendation
