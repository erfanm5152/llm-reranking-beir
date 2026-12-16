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

### A matched reranking comparison at cutoff ten

![Mean nDCG at ten for manual BM25, pointwise yes/no and pointwise QLM on NFCorpus and SciFact](pointwise-bm25-ndcg.png)

| Saved ranking | NFCorpus nDCG@10 | SciFact nDCG@10 |
| --- | ---: | ---: |
| Manual BM25 | 0.2831 | 0.7311 |
| Pointwise yes/no over the top ten | 0.2999 | 0.7066 |
| Pointwise QLM over the top ten | 0.3122 | 0.7430 |

These values come from the BM25 evaluation and the subsequent top-ten pointwise evaluation cells. The notebook samples 25 queries per collection using seed 42. At cutoff ten, the manual BM25 row provides the original order of the same shortlist. The yes/no scorer estimates relevance directly. The query-likelihood (QLM) variant scores the query conditioned on a candidate. The QLM ordering improves nDCG@10 on both samples, while yes/no improves NFCorpus and drops on SciFact. P@10 stays fixed at 0.2120 and 0.0880 respectively for all three rows because each ranking retains the same ten documents. Comparisons across the full benchmark would require a larger run.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

Python, PyTorch, transformers, beir, rank-bm25. The notebook obtains the NFcorpus and SciFact BEIR splits. The [llm-rankers project](https://github.com/ielab/llm-rankers) is the reference codebase. See the [primary references](../README.md#primary-references) for the papers behind the methods and benchmark.

## Data access

Use the [BEIR benchmark](https://github.com/beir-cellar/beir) distribution for the splits and judgments used here. The underlying collections are [NFCorpus](https://www.cl.uni-heidelberg.de/statnlpgroup/nfcorpus/) and [SciFact](https://github.com/allenai/scifact).

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
- [report.pdf](report.pdf)
