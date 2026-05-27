# Link Prediction on the Karate Club Network

A beginner-friendly Jupyter notebook exploring graph theory and link prediction
on one of the most famous small datasets in network science.

## What this project covers

**Part 1 — Graph exploration:** load the Karate Club graph, compute standard
metrics (density, diameter, clustering coefficient, degree distribution), and
visualize the network with community colors.

**Part 2 — Link prediction:** hide 20% of edges, then use three structural
heuristics — Common Neighbors, Jaccard, and Adamic-Adar — to score candidate
pairs. Evaluate with AUC-ROC and compare all three on a single plot.

No machine learning, no embeddings — just graph structure.

## What I learned

- Short average paths + high clustering = small-world network signature
- Hub nodes inflate Common Neighbors scores; Adamic-Adar corrects for this
- AUC > 0.5 on all heuristics confirms that topology alone predicts edges

## How to run

```bash
pip install networkx scikit-learn matplotlib pandas numpy notebook
jupyter notebook karate_club_link_prediction.ipynb
```

Run all cells top to bottom. Every cell is self-contained and outputs its
results inline. Plots appear in-notebook.
