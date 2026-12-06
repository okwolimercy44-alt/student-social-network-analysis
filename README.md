# Social Network Analysis of Student Social Engagement and Academic Performance (Python)

## Introduction
This project uses social network analysis (SNA) to ask a simple question:
**do students who engage more with their classmates also do better academically?**
It maps who works with whom among 52 students, finds the most connected students,
and compares their grades with those of the students around them.

**Tools used:** Python (pandas, NetworkX, PyVis, Matplotlib, spaCy), Google Colab

## Data
A survey of 52 students recording each student's degree class, how many times they engaged with classmates,
and who they engaged with most often. All names are anonymised as "Student 1" to "Student 52".
Degree classes were converted to numbers for comparison: First Class = 4.0, Second Class Upper = 3.5,
Second Class Lower = 3.0, Third Class = 2.5.

## Method
1. Built a directed network graph with NetworkX: each student is a node, and each "frequently engaged with" link is an edge.
2. Drew an interactive network graph with PyVis, with node size showing the number of engagements.
3. Measured **degree centrality** to find the most connected students.
4. Compared the grades of the top students, the students they engage with, and students with no frequent engagements.

## Findings
- The three most connected students were Student 39 (degree centrality 0.33), Student 4 (0.25) and Student 19 (0.23).
- Their own grades varied: First Class, Second Class Upper and Second Class Lower.
- Students who frequently engaged with these top students averaged **3.5** (Second Class Upper).
- Students with no frequent engagements averaged **3.23**.
- So students who were part of the most active groups did slightly better on average, but being highly connected
  did not by itself mean a student had the top grade.

## How to run it
Open `student-social-network-analysis.ipynb` in [Google Colab](https://colab.research.google.com/) or Jupyter and run the cells in order.
The data is included inside the notebook.
