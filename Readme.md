# 🚑 AIDRA: Adaptive Intelligent Disaster Response Agent

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![PyQt6](https://img.shields.io/badge/UI-PyQt6-green.svg)](https://pypi.org/project/PyQt6/)
[![scikit-learn](https://img.shields.io/badge/ML-scikit--learn-orange.svg)](https://scikit-learn.org/)

**[▶️ Watch the 2-Minute System Demonstration Video Here](https://www.linkedin.com/posts/umairqaiserchaudhary_ai-disasterresponse-machinelearning-ugcPost-7459295698103021568-xi6a?utm_source=share&utm_medium=member_desktop&rcm=ACoAAFoD3TYBvHPMLDVp64KcY3f3hWEkDtTgsLE)**

## 📌 Project Overview
AIDRA is a complex, hybrid Artificial Intelligence system designed to manage resource allocation and dynamic routing in a simulated urban disaster environment. 

Rather than relying on a single algorithm, AIDRA integrates multiple AI paradigms to balance conflicting objectives: minimizing victim rescue time (speed) versus minimizing hazard exposure (safety). The system operates within a custom-built, real-time PyQt6 graphical simulation that dynamically introduces environmental chaos (blocked roads, spreading fire, and new victims) to force real-time algorithmic replanning.

## 🧠 Core AI Modules Integrations

* **Search & Planning (Routing)**
  * Implements dynamic **A* Search** with a custom heuristic that mathematically penalizes paths cutting through active hazard zones.
  * Includes baseline comparisons against Breadth-First Search (BFS), Depth-First Search (DFS), Greedy Best-First, and Hill Climbing algorithms.
  * 
* **Machine Learning (Risk Oracle)**
  * Trains a **k-Nearest Neighbors (kNN)** and a **Gaussian Naive Bayes** model on synthetic disaster data (utilizing features like injury severity, age, and hazard proximity) to predict victim survival probability.
* **Constraint Satisfaction Problem (CSP Resource Allocator)**
  * Manages the assignment of 5 victims to 2 ambulances (with strict capacity constraints).
  * Solved using **Backtracking** augmented with the **Minimum Remaining Values (MRV)** heuristic and **Forward Checking** to minimize computational overhead.
* **Fuzzy Logic (Decision Engine)**
  * Computes a normalized "Urgency Score" using triangular membership functions. It weighs the ML-predicted survival rate against the route's risk exposure to dictate whether the routing engine prioritizes speed or safety.

## ⚙️ Installation & Usage

### Prerequisites
Ensure you have Python 3 installed. The simulation relies on the following libraries:
```bash
pip install PyQt6 numpy scikit-learn
