# 🚀 Parallel Matrix Multiplication using Multithreading

## 📌 Overview
This project analyzes the effect of multithreading on matrix multiplication performance. We multiply 500 randomly generated 5×5 matrices with a constant matrix and measure execution time and CPU usage across different thread counts.

---

## 🎯 Objective
- Implement parallel matrix multiplication  
- Measure execution time and CPU utilization  
- Identify optimal number of threads  
- Visualize results using graphs  

---

## ⚙️ Methodology

### 🔹 Step 1: Data Generation
- Generate 500 random matrices (5×5)
- Create one constant matrix (5×5)

### 🔹 Step 2: Parallel Execution
- Use ThreadPoolExecutor
- Each thread performs matrix multiplication independently

### 🔹 Step 3: Experiment Setup
- Run for:
  Threads = 1 → 2 × CPU cores
- Record:
  - Execution time (minutes)
  - CPU usage (%)

### 🔹 Step 4: Visualization
- Plot:
  - Threads vs Execution Time
  - Threads vs CPU Usage

---

## 🔄 Workflow (Flowchart)

Start  
↓  
Generate 500 Random Matrices  
↓  
Create Constant Matrix  
↓  
Select Number of Threads  
↓  
Parallel Matrix Multiplication  
↓  
Measure Time & CPU Usage  
↓  
Store Results  
↓  
More Threads?  
→ Yes → Repeat  
→ No → Plot Graphs  
↓  
End  

---

## 🧠 Core Concept
- Increasing threads improves performance initially  
- After optimal point → performance decreases  

Reason:
- Thread overhead  
- Context switching  

---

## 📊 Results Table (Sample)

| Threads | Time Taken (min) |
|--------|------------------|
| T=1    | 10               |
| T=2    | 8                |
| T=3    | 6                |
| T=4    | 5 (Optimal)      |
| T=5    | 7                |
| T=6    | 9                |
| T=7    | 11               |
| T=8    | 13               |

---

## 📈 Result Graphs

### Execution Time vs Threads
<img width="686" height="510" alt="image" src="https://github.com/user-attachments/assets/463729ff-abed-43ca-9c3d-732654275b47" />






## ⚠️ Important Observation
- Python uses Global Interpreter Lock (GIL)  
- Threads are not fully parallel for CPU-bound tasks  

---

## 💡 Key Insights
- Optimal threads ≈ number of CPU cores  
- Too many threads reduce performance  
- Multithreading has limitations in Python  
- Parallelism must be used carefully  

---

## 🔥 Future Improvements
- Use multiprocessing instead of threading  
- Try larger matrices (e.g., 100×100)  
- Compare CPU vs GPU performance  

---

## 🛠️ Tech Stack
- Python  
- NumPy  
- Matplotlib  
- psutil  
- concurrent.futures  

---

## 📌 Conclusion
Multithreading improves performance up to a certain point. Beyond that, overhead and Python’s GIL reduce efficiency. Choosing the right number of threads is crucial for optimal performance.

---

## Author

**Avnoor Kamboj**
