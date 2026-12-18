# Customer Review Semantic Analysis

A Python project that uses text embeddings and a vector database to analyze customer reviews from a women's clothing e-commerce store, uncover recurring themes, and surface customer sentiment.

## Overview

Customer feedback is one of the richest sources of insight for an online store. This project processes the `Review Text` column of the **Women's Clothing E-Commerce Reviews** dataset (999 reviews), converts each review into a vector embedding, and stores it in a persistent [ChromaDB](https://www.trychroma.com/) collection. From there it:

- Visualizes the embedding space in 2D, colored by customer rating.
- Retrieves the most relevant reviews for key feedback topics (quality, fit, style, comfort).
- Finds the reviews most similar to any given comment.

These capabilities can support customer service and product improvement decisions.

## Features

- **Embedding storage:** all reviews are embedded and stored in a persistent ChromaDB collection, so similarity queries run without recomputing embeddings.
- **Embedding visualization:** t-SNE reduces the embeddings to 2D, and a Matplotlib scatter plot colors each review by its rating to reveal sentiment clusters.
- **Topic-based semantic search:** queries for `quality`, `fit`, `style`, and `comfort` return the closest matching reviews for each topic.
- **Similar review retrieval:** a reusable `similar_comments()` function returns the reviews closest to any input text.

## Tech Stack

| Category | Tools |
|----------|-------|
| Language | Python |
| Vector database | ChromaDB (0.4.17) |
| Data handling | Pandas, NumPy |
| Dimensionality reduction | scikit-learn (t-SNE) |
| Visualization | Matplotlib |
| Environment | Jupyter Notebook |

## Dataset

**File:** `womens_clothing_e-commerce_reviews.csv`

| Column | Description |
|--------|-------------|
| `Review Text` | Textual feedback provided by customers about their shopping experience and product quality. |

The analysis also uses the `Rating` column to color the t-SNE plot.

## Getting Started

### Prerequisites

- Python 3.9+
- Jupyter Notebook or JupyterLab

### Installation

```bash
git clone <your-repo-url>
cd <your-repo-folder>
pip install chromadb==0.4.17 pysqlite3-binary==0.5.2 pandas numpy matplotlib scikit-learn
```

> `pysqlite3-binary` is used to swap in a newer SQLite version, which ChromaDB requires in some environments.

### Running the project

1. Place `womens_clothing_e-commerce_reviews.csv` in the project folder.
2. Open the notebook and run the cells in order.

## How It Works

1. **Load the data:** read the CSV with Pandas.
2. **Create the collection:** initialize a persistent ChromaDB client (stored in the `embeddings` folder) and add every review as a document. ChromaDB generates the embeddings with its default embedding function.
3. **Visualize:** retrieve the embeddings, reduce them to 2 dimensions with t-SNE, and plot them colored by rating.
4. **Query by topic:** run semantic queries for each feedback topic.
5. **Find similar reviews:** use `similar_comments()` to retrieve the closest matches to any comment.

## Example

```python
similar_comments("Absolutely wonderful - silky and sexy and comfortable", closest=3)
```

Returns the most semantically similar reviews to the input comment, which can be used to spot patterns in how customers describe comfort and style.

## Project Structure

```
.
├── womens_clothing_e-commerce_reviews.csv   # Dataset
├── notebook.ipynb                           # Analysis notebook
├── embeddings/                              # Persistent ChromaDB storage (generated)
└── README.md
```

## Notes

- Each run of the "add documents" cell inserts the reviews again with new IDs. Delete the `embeddings` folder (or the collection) before re-running to avoid duplicate entries.
- The t-SNE perplexity is set relative to the number of reviews, so you may want to tune it if you use a different dataset size.

## Future Improvements

- Add sentiment classification on top of the embeddings.
- Cluster the embeddings (e.g., K-Means) to discover themes automatically.
- Build a simple interface to search reviews interactively.

## Author

**Ignacio Zelada Araya**
Junior Software Developer | Costa Rica
[GitHub](https://github.com/IgnacioZAraya)
