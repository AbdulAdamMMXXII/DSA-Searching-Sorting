# Data Structures & Algorithms – Searching and Sorting (Python)

This project implements, tests and analyses four fundamental algorithms used in searching and sorting: **Linear Search**, **Binary Search**, **Selection Sort** and **Quick Sort**. It was developed as part of the *Data Structures and Algorithms (CMP4272)* module and includes correctness testing, algorithmic strategy explanations, and both dynamic and static complexity analysis.

---

## Project Overview

The project demonstrates:

- Implementation of four core algorithms  
- Correctness testing using Python test cases  
- Algorithmic process, plans, and strategies  
- Dynamic runtime analysis across multiple input sizes  
- Static analysis using Big‑O, Big‑Θ, and Big‑Ω  
- Comparison of pivot strategies for Quick Sort  
- Clear documentation and structured Python code  

---

## Algorithms Implemented

### **1. Linear Search**
- Sequentially checks each element  
- Strategy: *Brute Force*  
- Best/Worst/Average: **O(n)**  

### **2. Binary Search**
- Requires sorted input  
- Strategy: *Divide‑and‑Conquer*  
- Best/Average: **O(log n)**  
- Worst: **O(log n)**  

### **3. Selection Sort**
- Repeatedly selects the smallest element  
- Strategy: *Brute Force*  
- Best/Average/Worst: **O(n²)**  

### **4. Quick Sort**
Implemented with three pivot strategies:
- First element pivot  
- Last element pivot  
- Random pivot  

Complexity:
- Best/Average: **O(n log n)**  
- Worst: **O(n²)** (rare with random pivot)  

---

## Correctness Testing

Each algorithm is tested using Python driver code with multiple test cases, including:

- Successful searches  
- Failed searches  
- Sorted and unsorted lists  
- Edge cases (small lists, already sorted lists)  

The project prints expected vs actual results to verify correctness.

---

## Dynamic Runtime Analysis

Runtime was measured using:

- Randomly generated lists  
- Input sizes: **5, 10, 15, 100, 1000, 10,000**  
- Average of **5 iterations** per input size  
- Python’s `time` module for precise measurement  

### **Key Findings**
- Quick Sort (random pivot) is consistently the fastest  
- Selection Sort becomes extremely slow for large inputs  
- All Quick Sort pivot strategies outperform Selection Sort for n ≥ 100  
- Binary Search is significantly faster than Linear Search on sorted data  

---

## Static Complexity Analysis

### **Selection Sort**
- **O(n²)** worst  
- **Θ(n²)** average  
- **Ω(n²)** best  

### **Quick Sort**
- **O(n log n)** best/average  
- **O(n²)** worst (unbalanced partitions)  
- Random pivot greatly reduces worst‑case likelihood  

### **Linear Search**
- **O(n)** worst  
- **Θ(n)** average  
- **Ω(1)** best  

### **Binary Search**
- **O(log n)** worst  
- **Θ(log n)** average  
- **Ω(1)** best  

---

## 📚 Learning Outcomes

Through this project, I strengthened my understanding of:

- Algorithm design and decomposition  
- Searching and sorting strategies  
- Time complexity analysis  
- Dynamic vs static analysis  
- Python implementation and testing  
- Performance measurement and interpretation  

---

## Author

**Abdulrazig Adam**  
BSc (Hons) Computer Science  
Birmingham City University  

---

## License

This project is for academic and educational use.
