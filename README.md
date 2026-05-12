# 🚚 Delivery Truck Pallet Packing Optimization

**Course:** Design of Algorithms (DA) – L.EIC016  
**Semester:** Spring 2025  
**Project:** Programming Project II  
**Institution:** FEUP / FCUP – University of Porto  
**Departments:** DEI / DCC  
**Deadline:** May 25, 2025 (23:59 – PT time)

---

## 👥 Authors

This project was developed by a group of students as part of the **Design of Algorithms** course at FEUP.

The work was carried out collaboratively by the group, covering all stages of development, including problem modeling, algorithm design, implementation, and experimental evaluation.

All members contributed to the analysis and comparison of different algorithmic approaches applied to the problem.

---

## 📌 Project Description

This project addresses the **Delivery Truck Pallet Packing Optimization Problem**, a real-world variation of the classic **0/1 Knapsack Problem**.

The objective is to determine the optimal selection of pallets to load into a delivery truck in order to maximize total profit while respecting the truck’s maximum weight capacity.

Each pallet is defined by:
- a weight
- a profit (value)

The solution must decide which subset of pallets should be selected.

---

## 🎯 Objectives

- Develop and compare multiple algorithmic approaches to solve the problem
- Explore exact and approximate solutions
- Analyze trade-offs between:
  - Optimality
  - Computational efficiency
  - Scalability

- Apply algorithmic concepts learned in the course to a realistic optimization problem
- Strengthen teamwork and problem-solving skills in an academic setting

---

## ⚙️ Implemented Approaches

The project includes the implementation and analysis of several algorithmic strategies:

### 🔍 Exhaustive Search (Brute Force)
- Tests all possible combinations of pallets
- Guarantees optimal solution
- Computationally expensive (exponential complexity)

### 📊 Dynamic Programming
- Efficient exact solution for bounded instances
- Reduces complexity compared to brute force
- Based on optimal substructure and overlapping subproblems

### ⚡ Greedy / Approximation Algorithms
- Heuristic approach
- Fast execution
- Does not guarantee optimal solution, but provides good approximations

### 📐 Integer Linear Programming (ILP)
- Mathematical formulation of the problem
- Solved using optimization techniques
- Useful for comparison with algorithmic approaches

---

## 🧠 Problem Motivation

Efficient loading of delivery trucks is a fundamental problem in logistics and supply chain management.

In this context:
- 🚚 Truck corresponds to a knapsack
- 📦 Pallets correspond to items
- 💰 Profit represents value
- ⚖️ Weight represents constraint

The goal is to maximize the total value of transported goods without exceeding the truck’s capacity.

This project highlights the trade-offs between:
- exact optimal solutions
- computational feasibility
- real-world applicability

---

## 📊 Expected Results

- Performance comparison between all implemented algorithms
- Analysis of execution time and solution quality
- Discussion of scalability limitations
- Identification of the most suitable approach depending on problem size

---

## 🏫 Academic Context

Developed within the scope of:

**Design of Algorithms (DA)**  
Bachelor in Informatics and Computing Engineering (L.EIC)  
Faculty of Engineering, University of Porto (FEUP)

---
