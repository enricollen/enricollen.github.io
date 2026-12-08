---
title: 🇮🇹🫒 Nostrano - Native Italian Data for Retrieval and RAG
date: 2026-12-02 11:00 +0100
categories: [Personal Projects, Nostrano - Native Italian Retrieval Data]
tags: [NLP, Information Retrieval, Dataset, Synthetic Data, RAG, Hugging Face, Knowledge Distillation]
image: /assets/img/posts/nostrano/banner_mercato.jpg
---

after training [ItColBERT](/posts/ItColBERT-Italian-Late-Interaction-Retriever/), one thing kept bothering me: almost every Italian retrieval dataset I could train on was **translated from English**. MS MARCO in Italian, BEIR in Italian, fine-tuning collections in Italian — all machine translations of queries and documents that were born in another language, about another country.

translated data works, but it carries English topics, English phrasing and translation artefacts. so I wanted to see what happens with data that is Italian from the start: Italian texts, questions written in Italian, and relevance labels from a strong teacher.

the result is **Nostrano** ("homegrown" in Italian): a dataset for Italian retrieval and RAG, built entirely on one RTX 3090 at home. the write-up is also a paper, together with the reranker trained on it: **[Nostrano: Native Italian Retrieval Data and a Compact Reranker Trained on It](https://arxiv.org/abs/2612.08384)** ([arXiv:2612.08384](https://arxiv.org/abs/2612.08384)).

## 🧺 What's Inside

Nostrano is built from **33,617 passages** written in Italian:

- **Italian Wikipedia** — 18,002 passages, CC BY-SA 4.0
- **Italian national legislation** from [Normattiva](https://www.normattiva.it/) open data — codes, legislative decrees, budget laws, transpositions of EU directives and more — 15,615 passages, CC BY 4.0

on top of that corpus there are four subsets, each one aimed at a different part of a search or RAG system:

| Subset | What it contains | Size |
|---|---|---|
| **A. Retrieval** | simple questions, their positive passage, 10 hard negatives and teacher scores | 59,815 queries |
| **B. Reasoning** | questions linked to the passage by one logical step — implication, concrete case, comparison, calculation — with explanation and answer | 12,371 queries |
| **C. Conversations** | three-turn dialogues with context-dependent questions, their full rewrite and per-turn dependency signals | 7,571 conversations |
| **D. Decisions** | relevance 0–3, "contains the answer" and "none answers" labels over 10 candidates | 9,996 queries |

A and B are training data for embedding models, ColBERT models and rerankers. C and D are, to my knowledge, the first native Italian resources of their kind: I'm publishing them as benchmarks and resources, without claiming yet that they improve training.

## 🛠️ How It Was Built

<div align="center">
  <img src="../assets/img/posts/nostrano/pipeline.png" alt="Nostrano pipeline: corpus, generation with Qwen 3.8 27B, filters, hard-negative mining with BM25, Qwen3-Embedding-8B, bge-reranker-v2-m3 and Nemotron-3.5-Rerank-8B, and the four subsets A, B, C, D" style="width:100%; max-width:900px;">
  <br><em>A and B go through the cascade that mines and scores the hard negatives; D is judged by Qwen on the mined candidates; the conversations (C) skip the mining.</em>
</div>

**generation.** every passage goes to **Qwen 3.8 27B**, quantized and served locally with llama.cpp, with thinking off and output constrained to a JSON schema. for each passage it writes two retrieval questions of different types and one reasoning question with explanation and answer. conversations are built from two consecutive passages of the same document. each call draws one of 14 personas — citizen, lawyer, accountant, student, tourist and so on — to vary style and vocabulary.

**hard negatives.** each query searches the whole corpus with BM25 and **Qwen3-Embedding-8B**, fused with reciprocal rank fusion. the best candidates are then scored by **Nemotron-3.5-Rerank-8B**, which I picked as teacher after comparing 7 rerankers on 300 queries judged by Qwen 27B. candidates scoring almost as high as the positive are discarded as likely false negatives, and the 10 hardest remaining ones are kept, together with the raw teacher logits for distillation.

**filters.** a record is kept only if it passes every check: language, length, not copying the passage, faithfulness to the passage (judged by Qwen), retrievability, and no near-duplicates. reasoning questions must also be retrievable *without* sharing many words with the passage — the strictest filter, which keeps only 37% of them.

**splits.** train, dev and test are split by document, so passages from the same Wikipedia article or the same law never end up on both sides.

## 🔍 Reviewing the Test Split

a synthetic test is only useful if its errors are measured, so the whole test of A, B and C was reviewed by an LLM (**Claude Sonnet 5.5**), from a different model family than both the generator and the teacher. I then checked 30 of its objections by hand: 27 were well founded, 2 partly, 1 wrong.

| Subset | Wrong in the test, according to the review | 95% CI |
|---|---|---|
| A. Retrieval | 2.1% | 1.6–2.9% |
| B. Reasoning | 12.2% | 9.2–15.9% |
| C. Conversations | 26.8% | 21.4–32.9% |

wrong test records were corrected and reviewed again, or removed. train and dev are not reviewed: since the test is a random sample by document, these rates are also the best estimate of their noise. I'd rather publish these numbers than hide them — B and C are harder to generate well, and the dataset card says so.

## 📊 Does Native Data Help?

this was the real question. I trained the same models, with the same recipe and **the same number of queries**, once on Nostrano and once on the best existing Italian training data I found: [LightOn's Italian fine-tuning collection](https://huggingface.co/datasets/lightonai/embeddings-fine-tuning-filtered-it), machine-translated from English and scored by an mxbai reranker.

the comparison covers three model families: a small embedding model (multilingual-e5-small), ItColBERT with one more distillation stage, and an Italian-ModernBERT reranker. nDCG@10 on four public Italian benchmarks; **\*** = significant under a paired bootstrap.

| Model family | Training data | NanoBEIR-it | NanoMuPLeR-it | JuriFindIT | MLDR-it |
|---|---|---|---|---|---|
| e5-small | LightOn-it | **0.554** | 0.793 | 0.488 | 0.453 |
| e5-small | **Nostrano** | 0.538 | **0.851** | **0.504** | **0.458** |
| | *difference* | −0.016\* | **+0.058\*** | +0.016 | +0.005 |
| ItColBERT | LightOn-it | **0.527** | 0.903 | 0.482 | 0.412 |
| ItColBERT | **Nostrano** | 0.521 | **0.939** | **0.502** | **0.472** |
| | *difference* | −0.006 | **+0.036\*** | +0.020 | **+0.060\*** |
| reranker | LightOn-it | **0.574** | 0.937 | **0.622** | 0.529 |
| reranker | **Nostrano** | 0.572 | **0.966** | 0.605 | **0.560** |
| | *difference* | −0.002 | **+0.029\*** | −0.016 | +0.032 |

what this says, honestly:

- **legal domain:** Nostrano wins clearly on EU law in all three families, and on long Wikipedia documents with ColBERT
- **general domain:** mostly a tie, with a small loss for the embedding model on NanoBEIR-it — LightOn's collection covers task types that Nostrano doesn't, like web search and duplicate questions
- **Italian law (JuriFindIT):** no significant difference. its questions are mostly *practical cases* ("this happened to me: which rule applies?"), a query type Nostrano doesn't have yet

one more thing I learned along the way: with plain contrastive training, without teacher scores, the two datasets are basically on par. much of Nostrano's advantage comes from the **teacher scores and curated negatives**, not just from the Italian text.

I also checked for contamination: at most one query and one document overlap with NanoBEIR-it, NanoMuPLeR-it and MLDR-it; JuriFindIT shares 6 of 179 queries at the 8-gram level, and removing them doesn't change any comparison.

## ⚠️ Limitations

- **synthetic queries from one generator** — cleaner and more regular than what real users type
- **Qwen everywhere in the pipeline** (generator, judges, mining embedding), so evaluating Qwen-family models on the test splits may overrate them
- **two domains only**: encyclopedia and national legislation, and the legal text is unofficial and in force at one date
- **a small corpus**: the tests are mainly useful to compare models trained on this data, not for absolute measures
- **noise in B and C train**, estimated at 12% and 27%

## 🔜 What's Next

the next version will add **practical legal cases** — questions that describe a situation and ask for the applicable rule — which is exactly where today's models trained on Nostrano still struggle. the first model trained on Nostrano is **[Setaccio](/posts/Setaccio-Italian-Reranker/)**, a small Italian reranker with its own write-up.

## 🔗 Links

- 📄 Paper: **[Nostrano: Native Italian Retrieval Data and a Compact Reranker Trained on It](https://arxiv.org/abs/2612.08384)** — Nello, E. (2026). arXiv:2612.08384. [doi:10.48550/arXiv.2612.08384](https://doi.org/10.48550/arXiv.2612.08384)
- 🤗 Dataset: **[huggingface.co/datasets/enricollen/nostrano](https://huggingface.co/datasets/enricollen/nostrano)** — data, dataset card, quality report and licenses
- 🐙 Code: **[github.com/enricollen/nostrano](https://github.com/enricollen/nostrano)** — the full pipeline, prompts, filters and comparison results (a star ⭐ is always appreciated)
- 🔎 Reranker trained on it: **[huggingface.co/enricollen/setaccio-reranker-base](https://huggingface.co/enricollen/setaccio-reranker-base)**

if you train Italian retrieval or RAG models, give it a try and tell me what works and what doesn't on your data.
