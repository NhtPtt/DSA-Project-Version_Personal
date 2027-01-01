<div align="center">

# 🚀 DSA Sales Analytics & Benchmark System
### Sales Data Analytics & Performance Benchmarking System with Segment Tree

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=nhtptt-dsa-project&label=PROJECT%20VIEWS&color=0e75b6&style=for-the-badge" alt="Project Views" />
  <img src="https://img.shields.io/github/stars/nhtptt/dsa-project-version_personal?style=for-the-badge&color=yellow" alt="Stars" />
  <img src="https://img.shields.io/github/forks/nhtptt/dsa-project-version_personal?style=for-the-badge&color=orange" alt="Forks" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/GUI-Swing-blue?style=for-the-badge" alt="Java Swing" />
</p>

**An intuitive Java Desktop application that combines the power of the Segment Tree data structure for real-time sales analytics with a comprehensive performance benchmarking suite.**

[Key Features](#-key-features) •
[Project Structure](#-project-structure) •
[Algorithm & Performance](#-algorithm-analysis--performance) •
[Installation & Usage](#-installation--usage)

---

</div>

## ✨ Key Features

- 📊 **High-Speed Data Analytics (`SegmentTreeAnalytics`)**: Implements the Segment Tree data structure to handle range queries and sales data updates at lightning speed.
- 🖥️ **Intuitive Graphical User Interface (`GUI`)**:
  - `MainFrame`: User-friendly central control dashboard designed for easy interaction.
  - `SalesChartPanel`: Dynamic chart panel for visualizing sales and revenue data.
- ⚡ **Benchmarking Suite (`BenchmarkRunner`)**: Automatically runs stress tests and measures algorithm execution times across various dataset sizes.
- 🧩 **Modular Design**: Clean separation of concerns between the core algorithmic logic (`Core`), graphical interface (`GUI`), performance benchmarking (`bench`), and application entry point (`Main`).

---

## 📁 Project Structure

```text
dsa-project-version_personal/
├── 📂 Core/
│   ├── Core.java                   # Core processing logic & data management
│   └── SegmentTreeAnalytics.java   # Segment Tree data structure implementation
├── 📂 GUI/
│   ├── MainFrame.java              # Main application window & UI
│   └── SalesChartPanel.java        # Sales analytics chart visualization panel
├── 📂 bench/
│   └── BenchmarkRunner.java        # Benchmark runner & performance measurement tool
├── 📂 Main/
│   └── Main.java                   # Application entry point
└── README.md                       # Project documentation
```

---

## 🧠 Algorithm Analysis & Performance

This project focuses on solving continuous data query and update problems with optimal time complexity using a **Segment Tree**:

| Operation | Brute Force (Array Scan) | Segment Tree (`Core`) |
| :--- | :---: | :---: |
| **Build** | $O(1)$ | $O(n)$ |
| **Range Query** | $O(n)$ | **$O(\log n)$** |
| **Point Update** | $O(1)$ | **$O(\log n)$** |
| **Space Complexity** | $O(n)$ | $O(4n)$ |

> 💡 *You can verify the performance difference firsthand by running `bench/BenchmarkRunner.java`.*

---

## 🛠️ Installation & Usage

### Prerequisites
- **JDK 8** or higher (JDK 11 or JDK 17+ recommended).
- Any Java IDE (IntelliJ IDEA, Eclipse, VS Code) or Terminal/Command Prompt.

### Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/nhtptt/dsa-project-version_personal.git
   cd dsa-project-version_personal
   ```

2. **Compile the source code:**
   ```bash
   javac -d out Core/*.java GUI/*.java bench/*.java Main/*.java
   ```

3. **Run the main GUI application:**
   ```bash
   java -cp out Main.Main
   ```

4. **Run the performance benchmark (optional):**
   ```bash
   java -cp out bench.BenchmarkRunner
   ```

*(Note: If the source files include `package` declarations, make sure to run them with their corresponding package names or open the project directly in IntelliJ IDEA / VS Code.)*

---

## 🤝 Contributing & Contact

This project was developed for learning and research purposes in the **Data Structures and Algorithms (DSA)** course.

- **Author:** [nhtptt](https://github.com/nhtptt)
- If you find this project helpful, feel free to give it a **Star** ⭐!

<div align="center">
  <sub>Made with ❤️ and Java ☕</sub>
</div>
