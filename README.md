<div align="center">

# 🎸 **SQL & Python: Classic Rock Data Analysis** 🎸

### *Machine Learning Foundation — Reading Data with SQL & Pandas*

[![Python](https://img.shields.io/badge/Python-3.7+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

---

> **"Turn up the volume on your data skills!** 🎸  
> Learn how to connect Python to SQL databases, query real classic rock data, and unlock insights from 1,650+ songs and 37,000+ radio plays."

---

</div>

---

## 📋 **Table of Contents**

- [📖 Project Overview](#-project-overview)
- [🗄️ The Dataset](#️-the-dataset)
- [📓 Demo Notebook](#-demo-notebook)
- [⚙️ Tech Stack](#️-tech-stack)
- [🚀 Getting Started](#-getting-started)
- [📊 Sample Queries & Insights](#-sample-queries--insights)
- [🧠 What You'll Learn](#-what-youll-learn)
- [📁 Project Structure](#-project-structure)
- [📜 License](#-license)

---

## 📖 **Project Overview**

This project is a hands-on **Machine Learning Foundation** exercise that demonstrates how to:

- ✅ Establish a **SQLite database connection** from Python
- ✅ Execute **SQL queries** and load results into **Pandas DataFrames**
- ✅ Use common **`pandas.read_sql()` parameters** (`coerce_float`, `parse_dates`, `chunksize`)
- ✅ Perform **aggregations & grouping** on real-world music data
- ✅ Work with **large datasets** efficiently using streaming (chunks)

The dataset contains **classic rock songs** spanning decades — from `.38 Special` to `ZZ Top` — along with **radio play logs** from multiple stations.

---

## 🗄️ **The Dataset**

> ⭐ **⭐ HIGHLIGHTED DATASET ⭐**  
> **File:** `data/classic_rock.db` — A SQLite database packed with rock 'n' roll history!

### 🎵 **Table 1: `rock_songs`** — *1,650 rows*

| Column | Type | Description |
|--------|------|-------------|
| `Song` | TEXT | Song title |
| `Artist` | TEXT | Artist/band name |
| `Release_Year` | REAL | Year the song was released |
| `PlayCount` | INTEGER | Number of times played |

**Sample Data:**

| Song | Artist | Release_Year | PlayCount |
|------|--------|:-----------:|:---------:|
| Caught Up in You | .38 Special | 1982 | 82 |
| Hold On Loosely | .38 Special | 1981 | 85 |
| Rockin' Into the Night | .38 Special | 1980 | 18 |
| Art For Arts Sake | 10cc | 1975 | 1 |
| Kryptonite | 3 Doors Down | 2000 | 13 |

### 📻 **Table 2: `rock_plays`** — *37,673 rows*

| Column | Type | Description |
|--------|------|-------------|
| `SONG RAW` | TEXT | Raw song title as logged |
| `Song Clean` | TEXT | Cleaned/normalized song title |
| `ARTIST RAW` | TEXT | Raw artist name |
| `ARTIST CLEAN` | TEXT | Cleaned artist name |
| `CALLSIGN` | TEXT | Radio station callsign (e.g., KGLK, KGB) |
| `TIME` | INTEGER | Unix timestamp of the play |
| `UNIQUE_ID` | TEXT | Unique play identifier |
| `COMBINED` | TEXT | Combined "Song by Artist" string |
| `First?` | INTEGER | Whether this was the first play |
| `date_time` | TIMESTAMP | Human-readable datetime |
| `day_of_week` | INTEGER | Day of week (0=Monday, 6=Sunday) |

---

## 📓 **Demo Notebook**

> **File:** [`01a_DEMO_Reading_Data.ipynb`](01a_DEMO_Reading_Data.ipynb)

This Jupyter notebook walks you through **everything step-by-step**:

### 🔹 **Part 1: Database Connection**
```python
import sqlite3 as sq3
import pandas.io.sql as pds

path = 'data/classic_rock.db'
con = sq3.Connection(path)
```

### 🔹 **Part 2: Reading Data with SQL**
```python
query = '''
SELECT * 
FROM rock_songs;
'''
observations = pds.read_sql(query, con)
observations.head()
```

### 🔹 **Part 3: Aggregations & Grouping**
```python
query = '''
SELECT Artist, Release_Year, COUNT(*) AS num_songs, AVG(PlayCount) AS avg_plays  
    FROM rock_songs
    GROUP BY Artist, Release_Year
    ORDER BY num_songs desc;
'''
observations = pds.read_sql(query, con)
observations.head()
```

### 🔹 **Part 4: Advanced Parameters**
```python
observations_generator = pds.read_sql(query,
                            con,
                            coerce_float=True,
                            parse_dates=['Release_Year'],
                            chunksize=5  # Stream results in chunks of 5
                           )
```

---

## ⚙️ **Tech Stack**

| Technology | Purpose |
|------------|---------|
| ![Python](https://img.shields.io/badge/Python-3.7%2B-blue) | Core programming language |
| ![Pandas](https://img.shields.io/badge/Pandas-1.x-lightgrey) | Data manipulation & analysis |
| ![SQLite3](https://img.shields.io/badge/SQLite3-3.x-lightgrey) | Lightweight SQL database engine |
| ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange) | Interactive development environment |

---

## 🚀 **Getting Started**

### **Prerequisites**
- Python 3.7+
- pip (Python package manager)

### **Installation**

```bash
# 1. Clone the repository
git clone https://github.com/your-username/SQL-project01-jupytor.git
cd SQL-project01-jupytor

# 2. Install required packages
pip install pandas sqlite3 jupyter

# 3. Launch Jupyter Notebook
jupyter notebook
```

### **Run the Demo**
1. Open `01a_DEMO_Reading_Data.ipynb` in Jupyter
2. Run all cells (`Cell` → `Run All`)
3. Explore the results!

---

## 📊 **Sample Queries & Insights**

### 🏆 **Top Artists by Song Count**
```sql
SELECT Artist, COUNT(*) AS num_songs
FROM rock_songs
GROUP BY Artist
ORDER BY num_songs DESC
LIMIT 10;
```

### 📅 **Songs by Decade**
```sql
SELECT 
    CASE 
        WHEN Release_Year < 1970 THEN '1960s'
        WHEN Release_Year < 1980 THEN '1970s'
        WHEN Release_Year < 1990 THEN '1980s'
        WHEN Release_Year < 2000 THEN '1990s'
        ELSE '2000s'
    END AS Decade,
    COUNT(*) AS song_count
FROM rock_songs
GROUP BY Decade
ORDER BY Decade;
```

### 📻 **Most Played Songs on Radio**
```sql
SELECT Song, Artist, PlayCount
FROM rock_songs
ORDER BY PlayCount DESC
LIMIT 10;
```

---

## 🧠 **What You'll Learn**

| Concept | Description |
|---------|-------------|
| 🔌 **Database Connections** | Connect Python to SQLite databases |
| 📝 **SQL Queries** | Write SELECT, GROUP BY, ORDER BY, and aggregation queries |
| 🐼 **Pandas Integration** | Load SQL results directly into DataFrames |
| ⚡ **Streaming Data** | Use `chunksize` to handle large datasets efficiently |
| 📅 **Date Parsing** | Parse date columns with `parse_dates` parameter |
| 🔢 **Type Coercion** | Force numeric types with `coerce_float` |

---

## 📁 **Project Structure**

```
📦 SQL-project01-jupytor
 ┣ 📜 01a_DEMO_Reading_Data.ipynb   # 📓 Main demo notebook
 ┣ 📜 README.md                      # 📖 This file
 ┣ 📂 data/
 ┃ ┗ 📜 classic_rock.db              # 🗄️ SQLite database (1,650 songs + 37,673 plays)
```

---

## 📜 **License**

This project is part of the **Machine Learning Foundation** curriculum &copy; 2020 IBM Corporation.  
Distributed for educational purposes.

---

<div align="center">

### 🎸 **Rock on & keep coding!** 🎸

*Made with ❤️, Python, and a whole lot of classic rock*

[![Made with Jupyter](https://img.shields.io/badge/Made%20with-Jupyter-orange?style=flat-square&logo=jupyter)](https://jupyter.org)
[![Maintained](https://img.shields.io/badge/Maintained%3F-yes-green.svg?style=flat-square)](https://github.com/)

</div>