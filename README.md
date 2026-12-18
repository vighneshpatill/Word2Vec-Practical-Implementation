# Word2Vec Practical Implementation

## Project Overview

This project demonstrates the practical implementation of Word2Vec using the Gensim library in Python. It uses pre-trained Google News Word2Vec embeddings to understand word representations, word similarities, and semantic relationships between words.

## Technologies Used

- Python
- Gensim
- Word2Vec
- Google News Pre-trained Word Embeddings
- Jupyter Notebook

## Installation

Install the required library:

```bash
pip install gensim
```

## Implementation

The following operations are performed in this project:

1. Import Gensim and Word2Vec libraries.

2. Load the pre-trained Google News Word2Vec model.

3. Retrieve word vectors for words like "king" and "cricket".

4. Check the dimensions of word vectors.

5. Find the most similar words using `most_similar()`.

6. Calculate similarity between "hockey" and "sports".

7. Perform word vector arithmetic using:

   `king - man + woman`

8. Find semantically similar words using the resulting vector.

## Dataset / Pre-trained Model

**Google News Word2Vec Model**

The project uses the pre-trained `word2vec-google-news-300` model available through Gensim.

Note: The model is large and is downloaded automatically when loading it for the first time.

## How to Run

1. Clone this repository.
2. Open the Jupyter Notebook.
3. Install Gensim.
4. Run all cells sequentially.
5. Explore word vectors and semantic similarities.

## Repository Contents

- `Word2Vec-Practical-Implementation.ipynb` – Jupyter Notebook containing the complete implementation.

## Learning Outcomes

- Understanding Word2Vec embeddings.
- Working with pre-trained word vectors.
- Measuring word similarity.
- Understanding semantic relationships between words.
- Performing vector arithmetic using word embeddings.

## Author

**Vighnesh Patil**
https://github.com/vighneshpatill

