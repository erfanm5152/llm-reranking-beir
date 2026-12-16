# BM25 and zero-shot reranking

## Problem

Compare how four ways of presenting candidates to a language model change ranking quality on two BEIR datasets.

## Approach

Run BM25 retrieval on NFCorpus and SciFact, then rerank the candidate lists with pointwise, pairwise, listwise and setwise scoring. Evaluate the recorded ranking outputs with the BEIR queries and judgments.

```mermaid
flowchart LR
    A["Retrieve a BM25 candidate set"]
    B["Format candidates for the chosen ranker"]
    C["Score or reorder the shortlist"]
    D["Evaluate against BEIR judgments"]
    A --> B --> C --> D
```

## Results and examples

Read nDCG and MAP by collection and rank cutoff. Some alternative orderings appear as commented experiments in the source; the saved tables cover executed cells.

![Archived ranking metrics for NFCorpus and SciFact](result-30.png)

Archived ranking metrics for NFCorpus and SciFact · archived submission, page 30.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

Python, PyTorch, transformers, beir, rank-bm25. The notebook obtains the NFcorpus and SciFact BEIR splits. The [reference llm-rankers project](https://github.com/ielab/llm-rankers) is credited; the submitted notebook and report document the course experiments.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
- [report.pdf](report.pdf)
