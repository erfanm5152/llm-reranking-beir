# Zero-Shot LLM Reranking on BEIR

A course project comparing four LLM reranking strategies against BM25. Graduate coursework at Amirkabir University of Technology.

| Submission | Scope |
| --- | --- |
| [BM25 and zero-shot reranking](experiment/) | Compare how four ways of presenting candidates to a language model change ranking quality on two BEIR datasets. |

Each submission page explains the problem, implementation, data, execution path and evidence. Report excerpts and saved notebook outputs come from the original coursework. To reproduce a result, use the inputs and dependencies listed on its submission page.

## A result from the saved run

[Compare the original BM25 shortlist with both pointwise variants](experiment/README.md#a-matched-reranking-comparison-at-cutoff-ten). The archived nDCG@10 results show that the two scoring prompts can move the same candidate set in different directions.

![Archived nDCG at ten comparing three BM25 shortlist orderings on NFCorpus and SciFact](experiment/pointwise-bm25-ndcg.png)

## Primary references

- **Project source.** Shengyao Zhuang, Honglei Zhuang, Bevan Koopman, and Guido Zuccon (SIGIR 2024). This paper introduces setwise prompting and provides the comparison framework used for the project's pointwise, pairwise, listwise, and setwise methods. [*A Setwise Approach for Effective and Highly Efficient Zero-shot Ranking with Large Language Models*](https://doi.org/10.1145/3626772.3657813) · [Archived preprint version](https://arxiv.org/abs/2310.09497v2).
- **Pointwise yes/no scoring.** Nogueira et al. (Findings of EMNLP 2020) provide the sequence-to-sequence precedent for casting passage relevance as a two-label prediction. [*Document Ranking with a Pretrained Sequence-to-Sequence Model*](https://aclanthology.org/2020.findings-emnlp.63/).
- **Pointwise query likelihood.** Shengyao Zhuang et al. (Findings of EMNLP 2023) describe ranking passages by the likelihood of generating the query from each candidate. [*Open-source Large Language Models are Strong Zero-shot Query Likelihood Models for Document Ranking*](https://aclanthology.org/2023.findings-emnlp.590/).
- **Pairwise prompting.** Qin et al. (Findings of NAACL 2024) describe prompting a model to choose which of two passages is more relevant to a query. [*Large Language Models are Effective Text Rankers with Pairwise Ranking Prompting*](https://aclanthology.org/2024.findings-naacl.97/).
- **Listwise prompting.** Sun et al. (EMNLP 2023) describe generating a relevance-ordered permutation of passage identifiers. [*Is ChatGPT Good at Search? Investigating Large Language Models as Re-Ranking Agents*](https://aclanthology.org/2023.emnlp-main.923/).
- **Evaluation benchmark.** Thakur et al. (NeurIPS Datasets and Benchmarks 2021) introduce the benchmark that provides the NFCorpus and SciFact splits used here. [*BEIR: A Heterogeneous Benchmark for Zero-shot Evaluation of Information Retrieval Models*](https://datasets-benchmarks-proceedings.neurips.cc/paper/2021/hash/65b9eea6e1cc6bb9f0cd2a47751a186f-Abstract-round2.html).

## Dataset links

- [Experiment data and access notes](experiment/README.md#data-access)
