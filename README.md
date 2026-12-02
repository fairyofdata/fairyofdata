<!-- Source: README_KR.md (Korean is the source; English and Japanese are translations) · text matches the portfolio site (generated from its data.json) · synced 2026-12-03 -->

# Hi there! 👋

[English](README.md) · [한국어](README_KR.md) · [日本語](README_JP.md)

I'm **Jiheon Baek**, an applied AI engineer in Okayama, Japan.

I studied data science with a focus on NLP, and I have designed and built systems that use LLMs and machine learning.

When I use an LLM in a service, I first measure how reliably it produces output that fits the purpose, and use the result to decide what to hand it and how to control it. I also check that whoever inherits it can keep using it.

AI has come close to everyday life. The engineering I pursue is making it something people can use with confidence, at home and at work.

🌐 **Portfolio** : https://fairyofdata.web.app/?lang=en  
📧 **Email** : fairyofdata@gmail.com  
💼 **LinkedIn** : https://www.linkedin.com/in/hjbaek/

---

## 🗂️ Projects

### [Korean pronunciation coaching for Japanese speakers](https://github.com/fairyofdata/PhonemeJP2KR)

May 2026 – · Solo  

Japanese speakers learning Korean often cannot hear their own pronunciation errors, because their native perceptual categories filter the sound first. This system measures that gap by comparing Whisper, which has a language model and hears words, with Wav2Vec2-CTC, which has none and hears sound. Scores come from a pure-Python G2P engine that implements Standard Korean pronunciation rules, plus jamo-level alignment. The LLM does not produce scores; it reads the structured results and writes the feedback. An LLM scorer wrote four different IPA transcriptions of the same input, so scoring stays rule-based, and its validity was checked against human ratings of 615 real utterances.

- AUC 0.818 on 615 real L2 utterances (198 speakers)
- Beats the classic GOP baseline: AUC 0.818 vs 0.606
- G2P engine: 96.0% on learner vocabulary drawn without the engine in view

`ASR` `G2P` `Evaluation` `Gemini` · [View the web app's result screen](https://raw.githubusercontent.com/fairyofdata/PhonemeJP2KR/main/docs/assets/demo_phoneme_diff.png)

### [LLM-driven ESG portfolio optimisation](https://github.com/fairyofdata/PortfolioOpt4ESG)

Nov 2023 – Mar 2025 · Team of 3  
🏆 Excellence Award (2nd), Kwangwoon Univ. industry–academia SW exhibition  
🏆 Excellence Award (2nd), 2024 graduation exhibition  

Investors who want ESG exposure face more corporate news than they can read. This project scores Korean corporate news with KoELECTRA models fine-tuned per task and feeds the result into the Black-Litterman model as an investor view. TextRank extractive summarisation reduces API token usage. I led the team as PM and handled preprocessing, the NLP models and the optimiser. The research was published as a co-authored paper (2nd author) in Computational Economics (Springer, 2026).

- 68 KOSPI-listed companies, ~1.38M news articles
- Cut OpenAI API token usage by ~65% via TextRank pre-summarisation

|   | Sharpe | Max drawdown |
|---|---|---|
| KOSPI | 0.190 | 0.357 |
| ESG ETF | 0.251 | 0.352 |
| Equal-weighted | 0.323 | 0.362 |
| **PortfolioOpt4ESG (τ = 0.5)** | **0.499** | **0.187** |

`NLP` `KoELECTRA` `Black-Litterman` `PM` · [View the paper (Computational Economics, Springer)](https://doi.org/10.1007/s10614-026-11413-9)

### More

- **[A Japanese writing coach for Korean speakers](https://github.com/fairyofdata/PragmaticsKR2JP)** · *In progress*  
  Sep 2026 – · Solo  
  An LLM tags only the span and type of errors in my Japanese against a fixed taxonomy; code does quote matching, untagged-edit detection, a majority vote over three gradings and the counting. Experiments showed prompt rules were not reliably followed, so they moved into code checks.  
  `LLM-as-annotator` `Structured Outputs` `Streamlit`

- **[A local pseudonymization gate that rules on documents before they reach a cloud LLM](https://github.com/fairyofdata/Prudentia)** · *In progress*  
  Sep 2026 – · Solo  
  Finds sensitive items with rules, a human-confirmed glossary and a local LLM in turn, then decides whether a document is sent pseudonymized or handled only locally. Built for documents mixing Korean, Japanese and English. Measured on synthetic data, masking the names left the content about as readable as the original, so documents whose content itself is sensitive are routed to local-only handling.  
  `Local LLM` `MCP` `Pseudonymization`

- **[Speech-driven J-POP search and playlist generation](https://github.com/fairyofdata/RAGSTT4Lyrics)** · 🏆 2nd place, KITA SCIT course presentation  
  Jul – Sep 2025 · Team of 6  
  Transcribes a spoken line of half-remembered lyrics with Whisper and finds the song across three FAISS indices (lyrics, songs, summaries); GPT then writes the playlist title and description from the songs' summaries and tags. In the URFIT team project I led the voice-and-music matching part and handled retrieval, generation and their integration.  
  `Whisper` `FAISS` `RAG` `FastAPI` `Spotify API` `Part lead`

- **[Neutral article synthesis from Japanese and Korean media](https://github.com/fairyofdata/Neutralize4KRJP)**  
  Oct – Nov 2024 · Solo  
  Pairs Japanese and Korean articles on one event, compares them as structured English summaries, and writes one article separating shared facts from differences. Output schema validated with Pydantic.  
  `Structured Outputs` `Pydantic`

- **[Voice phishing and smishing detection](https://github.com/fairyofdata/AntiPhishingNLP)** · 🏆 Grand Prize (1st), Korea Internet & Security Agency (KISA)  
  2023 · Team of 5  
  Smishing detection with a KoBERT, KoELECTRA and Att-BiLSTM ensemble (voice phishing is a separate demo). My part: the Att-BiLSTM design, the soft-voting strategy, SMOTE and the inference module, led from proposal through implementation (some details jointly with the team).  
  `Ensemble` `SMOTE`

- **[Evasive profanity detection](https://github.com/fairyofdata/SepticFilterNLP)** · 🏆 Multicampus Grand Prize (1st)  
  2022 · Team of 6  
  Detects disguised profanity such as 미1친 or ㅁㅊ at the jamo level. My part: crawling, MySQL schema design, ingestion and Django integration.  
  `Crawling` `MySQL` `Django`

---

## 💻 Stack

**ML & speech**  
<img src="https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54"> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"> <img src="https://img.shields.io/badge/Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black"> <img src="https://img.shields.io/badge/Whisper-412991?style=for-the-badge&logo=openai&logoColor=white"> <img src="https://img.shields.io/badge/Wav2Vec2-0467DF?style=for-the-badge&logo=meta&logoColor=white">

**LLM & retrieval**  
<img src="https://img.shields.io/badge/OpenAI_API-74AA9C?style=for-the-badge&logo=openai&logoColor=white"> <img src="https://img.shields.io/badge/Gemini_API-4285F4?style=for-the-badge&logo=google&logoColor=white"> <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white"> <img src="https://img.shields.io/badge/MCP-1A1A1A?style=for-the-badge&logo=modelcontextprotocol&logoColor=white"> <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white"> <img src="https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logo=meta&logoColor=white">

**Web, API & databases**  
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"> <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"> <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white">

**Tooling**  
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white">

---

## 📚 Education & awards

**Education**

- [Kwangwoon University](https://ic.kw.ac.kr:501/program/process.php) — Bachelor's degree, Data Science (minor: Korea–Japan International Trade) (2019 – 2026)
- [Sungshin Women's University](https://m.dhnews.co.kr/news/view/1065594826213812) — Non-degree — Artificial Intelligence (2024)
- [Hankuk University of Foreign Studies](https://ime.hufs.ac.kr/bbs/ime/509/71087/artclView.do) — Non-degree — Natural Language Processing (2023)

**Certifications**

- [Data Science Academy (SCIT Master)](https://newtradecampus.kita.net/page/user_job_CloudIT_courseguide_outline) — Korea International Trade Association (KITA) (2025)
- [Data Intelligence Course (LG Aimers)](https://lgresearch.ai/news/view?seq=488) — LG AI Research (2024)
- [Data Science / Engineering (K-Digital)](https://www.multicampus.com/em/enrolment/courseDetai?p_menu=NzUjU1VC&p_gubun=Qw==&corsCd=FA00NM) — Multicampus (2022)

**Awards**

- 1st — Cybersecurity AI·Big Data Challenge, Korea Internet & Security Agency (KISA) (2023)
- 1st — Big Data Problem-Solving Competition, Multicampus (2022)
- 2nd — SCIT Programme Project Presentation, Korea International Trade Association (KITA) (2025)
- 2nd — Graduation Exhibition / Industry-Academic SW Project Exhibition, College of AI Convergence, Kwangwoon University (2024)

---

<sub>Figures on this page are taken from the project repositories.</sub>
