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

### Experimental design

The BM25 stage produces a shared candidate set. The pointwise variant scores a candidate in isolation. Pairwise ranking makes document-to-document decisions. Listwise and setwise methods pass several candidates to the model, with different comparison units. Keep corpus, queries, judgments and rank cutoff fixed when comparing rows. Measure retrieval gains separately from changes in the number of model calls.

![Illustrative comparison units used by the four rerankers](reranking-comparison.png)

## Results and examples

Read nDCG and MAP by collection and rank cutoff. Some alternative orderings appear as commented experiments in the source; the saved tables cover executed cells.

![Archived ranking metrics for NFCorpus and SciFact](result-30.png)

Archived ranking metrics for NFCorpus and SciFact · archived submission, page 30.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

Python, PyTorch, transformers, beir, rank-bm25. The notebook obtains the NFcorpus and SciFact BEIR splits. The [reference llm-rankers project](https://github.com/ielab/llm-rankers) is credited; the submitted notebook and report document the course experiments.

## Data access

Use the [BEIR benchmark](https://github.com/beir-cellar/beir) distribution for the splits and judgments used here. The underlying collections are [NFCorpus](https://www.cl.uni-heidelberg.de/statnlpgroup/nfcorpus/) and [SciFact](https://github.com/allenai/scifact).

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
- [report.pdf](report.pdf)
