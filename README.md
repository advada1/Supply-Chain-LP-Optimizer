# Supply-Chain-LP-Optimizer
A Python-based Linear Programming (LP) solver for optimizing maximal flow in bipartite supply-demand networks.

## Overview
This repository contains a Python-based Linear Programming (LP) model designed to solve a maximal flow problem within a bipartite supply-demand network. The algorithm calculates the optimal distribution of products from a set of suppliers to a set of consumers, ensuring that the total transferred goods are maximized without violating any structural constraints.

## The Problem
We are given a bipartite graph $G = (U \cup V, E)$ where:
* **$U$ (Suppliers):** Each supplier has a maximum supply capacity ($a_i$).
* **$V$ (Consumers):** Each consumer has a maximum demand capacity ($b_j$).
* **$E$ (Edges):** Valid distribution channels between specific suppliers and consumers.

The objective is to find a legal flow configuration that maximizes the total quantity of products delivered, strictly adhering to supply limits, demand limits, and non-negativity constraints.

## Technologies Used
* **Python 3.x**
* **PuLP:** An LP modeler written in Python for mathematical optimization.

## Mathematical Model
The script translates the physical network into a formal mathematical model:
* **Objective Function:** Maximize $\sum x_{i,j}$ (Total flow across all active edges).
* **Supply Constraints:** $\sum x_{i,j} \le a_i$ for each supplier.
* **Demand Constraints:** $\sum x_{i,j} \le b_j$ for each consumer.

## Getting Started

### Prerequisites
To run this project, you need to install the `pulp` library. You can install it via pip:
```bash
pip install pulp
