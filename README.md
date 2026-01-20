# TOPSIS-Daksh-102303322

[![PyPI](https://img.shields.io/badge/PyPI-v1.0.3-blue)](https://pypi.org/project/topsis-daksh-102303322/)
[![Web Service](https://img.shields.io/badge/Web-App-green)](https://5bgz7halru5ecigf5thqkh.streamlit.app/)

**Author:** Daksh Garg  
**Type:** UCS654 - Predictive Analysis Assignment 1

---

## Overview
This repository contains a complete implementation of the **Technique for Order of Preference by Similarity to Ideal Solution (TOPSIS)**. It includes three components:
1.  **Python Package:** A publicly available PyPI library.
2.  **CLI Tool:** A command-line script for local execution.
3.  **Web Service:** A web-based interface for calculating TOPSIS scores.

---

## What is TOPSIS?
TOPSIS is a multi-criteria decision analysis method. It compares a set of alternatives based on a set of criteria. The fundamental idea is that the chosen alternative should have the shortest geometric distance from the **Positive Ideal Solution (PIS)** and the longest geometric distance from the **Negative Ideal Solution (NIS)**.

### Methodology
The algorithm follows these standard steps:
1.  **Normalization:** Create a normalized decision matrix to transform various attribute dimensions into non-dimensional attributes.
2.  **Weighting:** Calculate the weighted normalized decision matrix using the weights provided for each criterion.
3.  **Ideal Solutions:** Identify the Positive Ideal Solution (best possible values) and Negative Ideal Solution (worst possible values).
    * For `+` impact: Max is best, Min is worst.
    * For `-` impact: Min is best, Max is worst.
4.  **Separation Measures:** Calculate the Euclidean distance of each alternative from the PIS and NIS.
5.  **Ranking:** Calculate the performance score for each alternative. The score ranges from 0 to 1, where a higher score indicates a better rank.

---

## Example

sample.csv

A csv file showing data for different car models having varying features.

| Model | Price (In lakhs) | Fuel Efficiency (Km/Lit) | Comfort | Looks |
|---|---|---|---|---|
| Car1 | 4 | 15 | Good | Average |
| Car2 | 8 | 16 | Good | Good |
| Car3 | 10 | 17 | Excellent | Excellent |
| Car4 | 3.5 | 16 | Average | Average |

Note: Categorical values have been converted to numerical scales (Good=4, Average=3, Excellent=5).

weights vector = [ 0.25 , 0.25 , 0.25 , 0.25 ]

impacts vector = [ - , + , + , + ]

Note: Price is a cost (-) factor, while Efficiency, Comfort, and Looks are benefit (+) factors.

### input:

```bash
topsis sample.csv "0.25,0.25,0.25,0.25" "-,+,+,+" output.csv
```

### output:

```bash 
Model  Price  Fuel Efficiency  Comfort  Looks  Topsis Score  Rank
 Car1    4.0               15        4      3      0.602439     1
 Car2    8.0               16        4      4      0.384213     4
 Car3   10.0               17        5      5      0.436903     3
 Car4    3.5               16        3      3      0.566388     2
```
