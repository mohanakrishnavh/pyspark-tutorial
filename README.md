# PySpark Tutorial

Jupyter notebooks working through PySpark — Spark DataFrames, and Spark's
MLlib for regression, classification, clustering, recommender systems, NLP,
and Spark Streaming — using Python's DataFrame API rather than raw RDDs.

The curriculum (see [Course Outline](#course-outline) below) closely follows
Jose Portilla / Pierian Data's *"Python and Spark for Big Data"* course. These
are personal working notebooks from going through that material, not an
original curriculum — if you're looking for the course itself, that's the
place to go. This repo is useful as a set of runnable, worked PySpark
examples; treat the original course as the source for structured teaching
material and licensing terms on redistribution.

## Repository layout

Each topic exists as a set of "along-with" notebooks at the top level, plus a
`Course_Notes/` tree that mirrors the same five topic folders one level
deeper — a separate, largely-duplicate copy (verified: most files are
byte-identical to their top-level counterpart; a handful differ only in
which output cells were last executed). If you're just here to read or run
the material, the top-level folders are the ones to use.

| Folder | Notebooks | Covers |
|---|---|---|
| `Python-Crash-Course/` | 3 | Python basics as a warm-up before Spark |
| `Spark_DataFrames/` | 5 | DataFrame basics, operations, groupby/aggregates, missing data, dates & timestamps |
| `Spark_DataFrame_Project_Exercise/` | 2 | A DataFrame exercise plus its worked solution |
| `Spark_for_Machine_Learning/` | 21 | MLlib, split into: |
| &nbsp;&nbsp;`Linear_Regression/` | 5 | incl. a housing-data consulting project + solution |
| &nbsp;&nbsp;`Logistic_Regression/` | 4 | incl. a customer-churn consulting project + solution |
| &nbsp;&nbsp;`Tree_Methods/` | 4 | decision trees, random forests, dog-food & Facebook-data projects |
| &nbsp;&nbsp;`Clustering/` | 4 | k-means, Iris dataset, a customer-segmentation project |
| &nbsp;&nbsp;`Recommender_Systems/` | 2 | collaborative filtering on the MovieLens dataset |
| &nbsp;&nbsp;`Natural_Language_Processing/` | 2 | Naive Bayes spam classification, ML pipelines |
| `Spark Streaming/` | 1 | a Spark Streaming code-along |
| `Data_Set_Generator/` | 1 | notebook + CSVs used to generate/hold sample datasets for the exercises above (renamed from `Data Set Generator (remove me the future!)`) |
| `Course_Notes/` | 32 | largely-duplicate mirror of the topic folders above, as noted |

## Setup

These notebooks were written against **Python 3.6** and an early **Spark 2.x**
(per the original course's install guides, which targeted EC2 or a local
VirtualBox VM — neither is the easiest path today). They have **not** been
re-verified against a current PySpark/Python combination; expect some API
drift, especially in the MLlib notebooks, if you run them on Spark 3.x/4.x.

The simplest modern setup, without EC2 or VirtualBox:

```bash
python3 -m venv .venv
source .venv/bin/activate      # .venv\Scripts\activate on Windows
pip install pyspark jupyter
jupyter notebook
```

`pyspark` on PyPI bundles its own Spark distribution, so no separate Spark
install, Hadoop setup, or cluster is needed to run these notebooks locally —
you will still need a JDK installed (Java 11 or 17 is a safe bet for recent
PySpark releases).

## Running the notebooks

Open any notebook under a topic folder and run its cells top to bottom —
each one is self-contained and creates its own `SparkSession`. The
`_Project_Exercise` and `Consulting Project` notebooks are meant to be
attempted first, with the matching `..._SOLUTIONS` notebook alongside it for
comparison afterward.

## Course Outline

<details>
<summary>Full topic list (click to expand)</summary>

* **Course Introduction** — Spark, RDDs, and Spark 2.0 overview
* **Course Set-up** — EC2 / local VirtualBox / Databricks notebooks, Unix & Jupyter basics
* **Spark DataFrames** — basics, operations, groupby/aggregates, missing data, dates & timestamps
* **Spark DataFrame Project** — exercise + solution
* **Machine Learning** — intro to ML and MLlib
* **Linear Regression** — intro, data transformations, car-data example, housing-data consulting project + solution
* **Logistic Regression** — intro, example, customer-churn consulting project + solution
* **Tree Methods** — decision trees & random forests, dog-food classification project, Facebook-data regression project
* **Clustering** — k-means, Iris dataset, customer-segmentation project
* **Recommender System** — collaborative filtering, MovieLens code-along
* **Natural Language Processing** — Naive Bayes, ML pipelines
* **Spark Streaming** — intro + code-along

</details>

## Repo housekeeping note

GitHub description/topics for this repo haven't been set — worth adding
(e.g. `pyspark`, `spark`, `machine-learning`, `tutorial`, `jupyter-notebook`)
so it surfaces better in search.
