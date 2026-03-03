# Culinary Polarization on Reddit

## Analyzing Ethnic and Dietary Preferences in Online Food Communities

**[Alberto Corti](https://github.com/acorti5)** – Department of Physics, University of Pisa
**[Lorenzo Lattanzi](https://github.com/LorenzoLattanzi-Git)** – Department of Computer Science, University of Pisa

---

## Overview

This project explores whether culinary preferences influence interaction patterns and polarization within the Reddit community **r/food**.

Using Social Network Analysis (SNA), we construct a user interaction network from Reddit posts and comments (year 2022) and compare it with synthetic models to study:

* Network structural properties
* Information spreading dynamics
* Behavioral clustering based on food preferences

For a complete description of methodology, results, and discussion, please refer to the full project report.

---

## Project Components

### Data Collection and Network Construction

* Reddit data dump (r/food, 2022)
* Nodes: users who created at least one post
* Edges: commenting interactions between users
* Construction of weighted and unweighted graphs

### Network Analysis

* Degree distribution
* Path analysis
* Clustering and assortativity
* Centrality measures
* Comparison with Erdős–Rényi and Barabási–Albert models

### Spreading Simulations

Implementation of epidemic models using **NDlib**:

* SI
* SIS
* SIR
* Threshold model

Simulations performed on real and synthetic networks to evaluate the impact of topology on diffusion.

### User Classification and Polarization

Posts were classified (via LLM) into:

* Vegetarian / Omnivorous
* Sweet / Savory
* [I Ate] / [Homemade]
* Ethnicity

Users were labeled via majority rule and analyzed to measure:

* Homophily
* Assortativity
* Community structure

---

## Tools and Libraries

* Python
* NetworkX
* iGraph
* NDlib
* HuggingFace Transformers
* Louvain community detection


