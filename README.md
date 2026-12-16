# Zero-Shot LLM Reranking on BEIR

A course project comparing four LLM reranking strategies against BM25. Graduate coursework at Amirkabir University of Technology.

| Submission | Scope |
| --- | --- |
| [BM25 and zero-shot reranking](experiment/) | Compare how four ways of presenting candidates to a language model change ranking quality on two BEIR datasets. |

Each submission page explains the problem, implementation, data, execution path and evidence. Report excerpts and saved notebook outputs come from the original coursework. To reproduce a result, use the inputs and dependencies listed on its submission page.

## A result from the saved run

[Compare the original BM25 shortlist with both pointwise variants](experiment/README.md#a-matched-reranking-comparison-at-cutoff-ten). The archived nDCG@10 results show that the two scoring prompts can move the same candidate set in different directions.

![Archived nDCG at ten comparing three BM25 shortlist orderings on NFCorpus and SciFact](experiment/pointwise-bm25-ndcg.png)

## Dataset links

- [Experiment data and access notes](experiment/README.md#data-access)
