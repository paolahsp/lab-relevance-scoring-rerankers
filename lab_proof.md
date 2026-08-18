# Lab Proof: Relevance Scoring and Reranking

Generated: 2026-08-18T18:14:40.516884+00:00

## Question

What transparency obligations apply under the EU AI Act when people interact with an AI system, and why does transparency matter for trustworthy AI?

## Environment

- Python executable: `C:\Users\bruji\lab-relevance-scoring-rerankers\.venv\Scripts\python.exe`
- Embedding model: `sentence-transformers/all-MiniLM-L6-v2`
- Cross-encoder model: `cross-encoder/ms-marco-MiniLM-L6-v2`
- Corpus chunks: 20

## Source Retrieval

| URL | Status | Content Type | Bytes or Chars |
|---|---|---|---|
| https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=OJ%3AL_202401689 | 200 | application/pdf | 2583319 |
| https://uxpodcast.com/building-trust-in-ai/ | 200 | text/html; charset=UTF-8 | 129978 |
| https://pondering-ai.transistor.fm/episodes/ep19/transcript | 200 | text/html; charset=utf-8 | 74427 |

## Baseline Embedding Ranking

| Rank | Chunk ID | Source | Section | Pages | Score | Preview |
|---|---|---|---|---|---|---|
| 1 | eu_ai_act_article_050 | eu_ai_act | Article 50 - transparency obligations for providers and deployers | 82-83 | 0.701036 | Article 50 Transparency obligations for providers and deployers of certain AI systems 1. Providers shall ensure that AI systems intended to interact directly with natural persons are designed and developed in such a way that the natural persons concerned are informed that they are interacting with an AI system, unless ... |
| 2 | eu_ai_act_recital_006 | eu_ai_act | Recital 6 - trust and human-centric AI | 2 | 0.626813 | (6) Given the major impact that AI can have on society and the need to build trust, it is vital for AI and its regulatory framework to be developed in accordance with Union values as enshrined in Article 2 of the Treaty on European Union (TEU), the fundamental rights and freedoms enshrined in the Treaties and, pursuant... |
| 3 | eu_ai_act_recital_027 | eu_ai_act | Recital 27 - transparency as trustworthy AI principle | 8 | 0.591132 | (27) While the risk-based approach is the basis for a proportionate and effective set of binding rules, it is important to recall the 2019 Ethics guidelines for trustworthy AI developed by the independent AI HLEG appointed by the Commission. In those guidelines, the AI HLEG developed seven non-binding ethical principle... |
| 4 | eu_ai_act_article_001 | eu_ai_act | Article 1 - subject matter | 44 | 0.568359 | Article 1 Subject matter` 1. The purpose of this Regulation is to improve the functioning of the internal market and promote the uptake of human-centric and trustworthy artificial intelligence (AI), while ensuring a high level of protection of health, safety, fundamental rights enshrined in the Charter, including democ... |
| 5 | pondering_ai_06 | pondering_ai | transcript words 1290-1550 | n/a | 0.531070 | is actually-- in one article I wrote-- it's the wrong question. The question, do you trust AI, is actually a wrong question. Because you want to ask, do you trust the AI to do what? To achieve what? You always want to put it in context. So that's important. And the other thing you mentioned is who's the trustee? I am t... |
| 6 | pondering_ai_02 | pondering_ai | transcript words 430-690 | n/a | 0.508732 | the human and how they interact with technology. KIMBERLY NEVALA: And for those of you who are not already following Marisa on Twitter or LinkedIn, you really, really should. I will tell you it's one of the most fascinating, curated feeds I look at and has become one of my favorites hands down: lots of challenging and ... |
| 7 | ux_podcast_00 | ux_podcast | transcript words 0-260 | n/a | 0.490424 | Building trust in AI February 16, 2024 Transcript A transcript of S02E11 (321) of UX Podcast. James Royal-Lawson and Per Axbom are joined by Carol Smith to discuss creating trustworthy AI systems and how that requires not only trust but transparency, communication, guardrails and ethics. This transcript has been machin... |
| 8 | pondering_ai_07 | pondering_ai | transcript words 1505-1765 | n/a | 0.488766 | not the AI we don't trust. It's really the people behind it. So it seems like there is still this interpersonal trust concept flying around somewhere that they place their trust in the people and maybe rely on the machines that they trust or that they put their trust in. So it makes sense that you could distinguish tru... |

## Cross-Encoder Reranked Ranking

| Rank | Chunk ID | Source | Section | Pages | Score | Preview |
|---|---|---|---|---|---|---|
| 1 | eu_ai_act_article_050 | eu_ai_act | Article 50 - transparency obligations for providers and deployers | 82-83 | 6.282046 | Article 50 Transparency obligations for providers and deployers of certain AI systems 1. Providers shall ensure that AI systems intended to interact directly with natural persons are designed and developed in such a way that the natural persons concerned are informed that they are interacting with an AI system, unless ... |
| 2 | eu_ai_act_recital_027 | eu_ai_act | Recital 27 - transparency as trustworthy AI principle | 8 | 3.990020 | (27) While the risk-based approach is the basis for a proportionate and effective set of binding rules, it is important to recall the 2019 Ethics guidelines for trustworthy AI developed by the independent AI HLEG appointed by the Commission. In those guidelines, the AI HLEG developed seven non-binding ethical principle... |
| 3 | eu_ai_act_article_001 | eu_ai_act | Article 1 - subject matter | 44 | 2.268179 | Article 1 Subject matter` 1. The purpose of this Regulation is to improve the functioning of the internal market and promote the uptake of human-centric and trustworthy artificial intelligence (AI), while ensuring a high level of protection of health, safety, fundamental rights enshrined in the Charter, including democ... |
| 4 | eu_ai_act_recital_006 | eu_ai_act | Recital 6 - trust and human-centric AI | 2 | 0.228164 | (6) Given the major impact that AI can have on society and the need to build trust, it is vital for AI and its regulatory framework to be developed in accordance with Union values as enshrined in Article 2 of the Treaty on European Union (TEU), the fundamental rights and freedoms enshrined in the Treaties and, pursuant... |
| 5 | ux_podcast_00 | ux_podcast | transcript words 0-260 | n/a | -1.132297 | Building trust in AI February 16, 2024 Transcript A transcript of S02E11 (321) of UX Podcast. James Royal-Lawson and Per Axbom are joined by Carol Smith to discuss creating trustworthy AI systems and how that requires not only trust but transparency, communication, guardrails and ethics. This transcript has been machin... |
| 6 | pondering_ai_02 | pondering_ai | transcript words 430-690 | n/a | -3.926976 | the human and how they interact with technology. KIMBERLY NEVALA: And for those of you who are not already following Marisa on Twitter or LinkedIn, you really, really should. I will tell you it's one of the most fascinating, curated feeds I look at and has become one of my favorites hands down: lots of challenging and ... |
| 7 | pondering_ai_06 | pondering_ai | transcript words 1290-1550 | n/a | -4.173157 | is actually-- in one article I wrote-- it's the wrong question. The question, do you trust AI, is actually a wrong question. Because you want to ask, do you trust the AI to do what? To achieve what? You always want to put it in context. So that's important. And the other thing you mentioned is who's the trustee? I am t... |
| 8 | pondering_ai_07 | pondering_ai | transcript words 1505-1765 | n/a | -6.120949 | not the AI we don't trust. It's really the people behind it. So it seems like there is still this interpersonal trust concept flying around somewhere that they place their trust in the people and maybe rely on the machines that they trust or that they put their trust in. So it makes sense that you could distinguish tru... |

## Official EU AI Act Evidence

| Evidence ID | Reranked Rank | Baseline Rank | Chunk ID | Section | Pages | Cross-Encoder Score |
|---|---|---|---|---|---|---|
| E1 | 1 | 1 | eu_ai_act_article_050 | Article 50 - transparency obligations for providers and deployers | 82-83 | 6.282046 |
| E2 | 2 | 3 | eu_ai_act_recital_027 | Recital 27 - transparency as trustworthy AI principle | 8 | 3.990020 |
| E3 | 3 | 4 | eu_ai_act_article_001 | Article 1 - subject matter | 44 | 2.268179 |
| E4 | 4 | 2 | eu_ai_act_recital_006 | Recital 6 - trust and human-centric AI | 2 | 0.228164 |

## Grounded Answer

Under Article 50 of Regulation (EU) 2024/1689, when an AI system is intended to interact directly with natural persons, the provider must design and develop it so the people concerned are informed that they are interacting with an AI system, unless that fact is obvious to a reasonably well-informed, observant, and circumspect person in the circumstances and context of use. Article 50 also requires providers of AI systems that generate synthetic audio, image, video, or text content to mark outputs in a machine-readable way so they are detectable as artificially generated or manipulated, subject to the limits and exceptions stated in that Article. Deployers must inform people exposed to emotion recognition or biometric categorisation systems about the operation of the system, and deployers of systems that generate or manipulate image, audio, or video content constituting a deep fake must disclose that the content has been artificially generated or manipulated. Article 50 further says the required information must be clear and distinguishable and provided no later than the first interaction or exposure.

Transparency matters for trustworthy AI because the Act's stated purpose is to promote human-centric and trustworthy AI while protecting health, safety, fundamental rights, democracy, the rule of law, and environmental protection. Recital 6 links trust to development in accordance with Union values and says AI should serve as a tool for people. Recital 27 identifies transparency as one of the ethical principles associated with trustworthy AI, alongside human agency and oversight, robustness and safety, privacy and data governance, fairness, societal and environmental well-being, and accountability.

Grounding: Article 50 evidence is from PDF pages 82-83; the trust and transparency rationale is from Article 1 on page 44, Recital 6 on page 2, and Recital 27 on page 8. This answer does not add penalties, effective dates, national-law details, or legal advice because those claims were not needed from the retrieved evidence.

## Manual Evaluation

Manual evaluation:
- The baseline embedding retrieval already found Article 50 at rank 1, so the baseline was not a total miss.
- The cross-encoder kept Article 50 at rank 1 and gave it the strongest reranking score, while also keeping the official Article 1 and Recital 27 evidence above the secondary podcast chunks.
- Article 50 is identifiable by chunk id `eu_ai_act_article_050`, section label, official source metadata, and PDF page range 82-83.
- The final answer is grounded only in official EU AI Act chunks. Podcast transcript chunks were useful distractors for retrieval comparison but were not used as legal authority.
- Unsupported claims avoided: the answer does not state penalty amounts, application dates, national implementation rules, or advice about a specific product or deployment.


## Limitation

Limitation: the corpus is intentionally small and the reranker is a general MS MARCO MiniLM cross-encoder, not a legal-specialist model. Results can change with different chunking, a larger evidence corpus, or a different reranking model.

## Reproduction

Reproduction instructions:
1. Create or activate the repository virtual environment.
2. Install dependencies with `.venv\Scripts\python.exe -m pip install -r requirements.txt` on Windows.
3. Execute the notebook with `.venv\Scripts\jupyter-nbconvert.exe --to notebook --execute --inplace relevance_scoring_rerankers.ipynb --ExecutePreprocessor.timeout=900`.
4. The notebook writes `lab_proof.md` from the computed rankings and grounded answer.
