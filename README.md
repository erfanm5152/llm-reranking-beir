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

The project follows the setwise prompting method and four-way comparison in [1]. The two pointwise variants use yes/no relevance scoring [2] and query likelihood [3]. The pairwise method compares two passages [4], while the listwise method generates a relevance-ordered sequence of passage identifiers [5]. The NFCorpus and SciFact test splits come from BEIR [6].

[1] S. Zhuang, H. Zhuang, B. Koopman, and G. Zuccon, “A setwise approach for effective and highly efficient zero-shot ranking with large language models,” in *Proc. 47th Int. ACM SIGIR Conf. Res. Develop. Inf. Retrieval*, Washington, DC, USA, 2024, pp. 38–47, doi: [10.1145/3626772.3657813](https://doi.org/10.1145/3626772.3657813).

[2] R. Nogueira, Z. Jiang, R. Pradeep, and J. Lin, “Document ranking with a pretrained sequence-to-sequence model,” in *Findings Assoc. Comput. Linguistics: EMNLP*, 2020, pp. 708–718, doi: [10.18653/v1/2020.findings-emnlp.63](https://doi.org/10.18653/v1/2020.findings-emnlp.63).

[3] S. Zhuang, B. Liu, B. Koopman, and G. Zuccon, “Open-source large language models are strong zero-shot query likelihood models for document ranking,” in *Findings Assoc. Comput. Linguistics: EMNLP*, Singapore, 2023, pp. 8807–8817, doi: [10.18653/v1/2023.findings-emnlp.590](https://doi.org/10.18653/v1/2023.findings-emnlp.590).

[4] Z. Qin et al., “Large language models are effective text rankers with pairwise ranking prompting,” in *Findings Assoc. Comput. Linguistics: NAACL*, Mexico City, Mexico, 2024, pp. 1504–1518, doi: [10.18653/v1/2024.findings-naacl.97](https://doi.org/10.18653/v1/2024.findings-naacl.97).

[5] W. Sun et al., “Is ChatGPT good at search? Investigating large language models as re-ranking agents,” in *Proc. Conf. Empirical Methods Natural Language Process. (EMNLP)*, Singapore, 2023, pp. 14918–14937, doi: [10.18653/v1/2023.emnlp-main.923](https://doi.org/10.18653/v1/2023.emnlp-main.923).

[6] N. Thakur, N. Reimers, A. Rücklé, A. Srivastava, and I. Gurevych, “BEIR: A heterogeneous benchmark for zero-shot evaluation of information retrieval models,” in *Proc. NeurIPS Datasets Benchmarks Track*, vol. 1, 2021. [Online]. Available: [NeurIPS proceedings](https://datasets-benchmarks-proceedings.neurips.cc/paper/2021/hash/65b9eea6e1cc6bb9f0cd2a47751a186f-Abstract-round2.html)

The course archive includes the [arXiv version of the source paper](https://arxiv.org/abs/2310.09497v2).

## Dataset links

- [Experiment data and access notes](experiment/README.md#data-access)
