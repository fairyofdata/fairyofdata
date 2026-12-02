<!-- 원본: README_KR.md (한국어판이 원본, 영·일은 번역) · 문안은 포트폴리오 사이트와 같다(사이트 data.json에서 생성) · 동기화: 2026-12-03 -->

# 안녕하세요! 👋

[English](README.md) · [한국어](README_KR.md) · [日本語](README_JP.md)

일본 오카야마에서 일하는 AI 엔지니어 **백지헌**입니다.

데이터 사이언스(자연어처리)를 전공하고, LLM과 머신러닝을 활용한 시스템을 설계하고 구현해 왔습니다.

LLM을 서비스에 활용할 때는 먼저 목적에 맞는 출력이 얼마나 안정적으로 나오는지 재 보고, 그 결과에 따라 맡길 범위와 제어 방법을 정합니다. 이어받은 사람이 계속 쓸 수 있는지도 확인합니다.

우리 삶 가까이 다가온 AI를 일상과 일 속에서 안심하고 쓸 수 있게 하는 것. 그것이 제가 추구하는 엔지니어링입니다.

🌐 **포트폴리오** : https://fairyofdata.web.app/?lang=ko  
📧 **Email** : fairyofdata@gmail.com  
💼 **LinkedIn** : https://www.linkedin.com/in/hjbaek/

---

## 🗂️ 프로젝트

### [일본어 화자를 위한 한국어 발음 코칭](https://github.com/fairyofdata/PhonemeJP2KR)

2026.05 – · 개인 개발  

한국어를 배우는 일본어 화자는 자기 발음의 오류를 잘 듣지 못합니다. 모어의 지각 범주가 소리를 먼저 걸러 내기 때문입니다. 이 시스템은 언어 모델이 있어 단어로 듣는 Whisper와, 언어 모델이 없어 소리로 듣는 Wav2Vec2-CTC를 비교해 그 차이를 측정합니다. 점수는 표준발음법 규칙을 구현한 순수 Python G2P 엔진과 자모 단위 정렬로 계산합니다. LLM은 점수를 내지 않고, 구조화된 결과를 읽어 피드백을 씁니다. LLM 채점은 같은 입력에서 IPA 표기가 4가지로 갈려 채점은 규칙 처리에 두었고, 그 타당성은 실제 음성 615건의 사람 평가와 대조해 확인했습니다.

- 실제 L2 발화 615건(화자 198명)에서 AUC 0.818
- 고전적 GOP 기준선보다 우수: AUC 0.818 vs 0.606
- G2P 엔진: 엔진을 보지 않고 뽑은 학습 어휘에서 96.0%

`ASR` `G2P` `Evaluation` `Gemini` · [웹앱 분석 결과 화면 보기](https://raw.githubusercontent.com/fairyofdata/PhonemeJP2KR/main/docs/assets/demo_phoneme_diff.png)

### [LLM 기반 ESG 포트폴리오 최적화](https://github.com/fairyofdata/PortfolioOpt4ESG)

2023.11 – 2025.03 · 3인 팀  
🏆 광운대 산학연계 SW 프로젝트전 우수상 (2위)  
🏆 2024년도 졸업전시회 우수상 (2위)  

ESG를 중시하는 투자자에게는 다 읽기 어려울 만큼 많은 기업 뉴스가 있습니다. 이 프로젝트는 과제별로 파인튜닝한 KoELECTRA로 한국 기업 뉴스를 점수화하고, 그 결과를 Black-Litterman 모델의 투자자 뷰로 반영합니다. TextRank 추출 요약으로 API 토큰 사용량을 줄였습니다. PM으로 팀을 이끌며 전처리·NLP 모델·최적화를 맡았습니다. 연구 결과는 공저 논문(제2저자)으로 Computational Economics(Springer, 2026)에 게재됐습니다.

- KOSPI 상장 68개사·약 138만 건
- TextRank 사전 요약으로 OpenAI API 토큰 사용량 약 65% 절감

|   | 샤프 지수 | 최대 낙폭 |
|---|---|---|
| KOSPI | 0.190 | 0.357 |
| ESG ETF | 0.251 | 0.352 |
| 동일가중 | 0.323 | 0.362 |
| **PortfolioOpt4ESG (τ = 0.5)** | **0.499** | **0.187** |

`NLP` `KoELECTRA` `Black-Litterman` `PM` · [논문 페이지 보기 (Computational Economics, Springer)](https://doi.org/10.1007/s10614-026-11413-9)

### 그 외

- **[한국어 화자를 위한 일본어 작문 코치](https://github.com/fairyofdata/PragmaticsKR2JP)** · *개발 중*  
  2026.09 – · 개인 개발  
  일본어 작문의 오류를 고정 유형표에 따라 LLM이 위치와 유형만 태깅하고, 인용 대조·태그 없는 수정 검출·3회 채점 다수결·집계는 코드가 한다. 프롬프트 규칙이 지켜지지 않는 것을 실험으로 확인하고 코드 검사로 옮겼다.  
  `LLM-as-annotator` `Structured Outputs` `Streamlit`

- **[클라우드 LLM에 넘기기 전에 문서를 판정하는 로컬 가명화 관문](https://github.com/fairyofdata/Prudentia)** · *개발 중*  
  2026.09 – · 개인 개발  
  민감한 항목을 규칙·사람이 확정한 용어집·로컬 LLM 순서로 찾아, 문서를 가명화해 보낼지 로컬에서만 다룰지를 판정한다. 한국어·일본어·영어가 섞인 문서가 대상. 합성 데이터로 재 보니 이름을 가려도 문서의 내용은 원문과 비슷하게 읽혀, 내용 자체가 민감한 문서는 로컬 전용으로 돌리는 판정을 더했다.  
  `Local LLM` `MCP` `Pseudonymization`

- **[음성으로 찾는 J-POP 검색과 플레이리스트 생성](https://github.com/fairyofdata/RAGSTT4Lyrics)** · 🏆 한국무역협회(KITA) SCIT 과정 발표 우수상 (2위)  
  2025.07 – 2025.09 · 6인 팀  
  기억나는 가사 한 소절을 말하면 Whisper로 받아쓰고, 가사·곡·요약 세 FAISS 인덱스로 곡을 찾는다. GPT는 찾은 곡의 요약·태그로 플레이리스트 제목과 설명을 쓴다. 팀 프로젝트 URFIT에서 음성·음악 매칭 파트 리더로 검색·생성과 그 연동을 담당.  
  `Whisper` `FAISS` `RAG` `FastAPI` `Spotify API` `Part lead`

- **[일본·한국 보도를 비교해 중립적인 기사로 정리](https://github.com/fairyofdata/Neutralize4KRJP)**  
  2024.10 – 2024.11 · 개인 개발  
  같은 사건을 다룬 한·일 기사를 구조화된 영어 요약으로 비교해, 공통 사실과 엇갈리는 점을 나눈 기사 한 편으로 정리. 출력 스키마는 Pydantic으로 검증.  
  `Structured Outputs` `Pydantic`

- **[보이스피싱·스미싱 탐지](https://github.com/fairyofdata/AntiPhishingNLP)** · 🏆 한국인터넷진흥원(KISA) 최우수상 (1위)  
  2023 · 5인 팀  
  스미싱을 KoBERT·KoELECTRA·Att-BiLSTM 앙상블로 탐지(보이스피싱은 별도 데모). 담당: Att-BiLSTM 구조, 소프트 보팅 전략, SMOTE 적용, 추론 모듈을 제안부터 구현까지 주도(세부 일부는 팀과 공동).  
  `Ensemble` `SMOTE`

- **[우회 비속어 탐지](https://github.com/fairyofdata/SepticFilterNLP)** · 🏆 멀티캠퍼스 최우수상 (1위)  
  2022 · 6인 팀  
  '미1친'·'ㅁㅊ' 같은 변형 표기 비속어를 자모 단위로 탐지. 담당: 크롤링, MySQL 스키마 설계, 수집, Django 연동.  
  `Crawling` `MySQL` `Django`

---

## 💻 기술 스택

**머신러닝·음성**  
<img src="https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54"> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"> <img src="https://img.shields.io/badge/Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black"> <img src="https://img.shields.io/badge/Whisper-412991?style=for-the-badge&logo=openai&logoColor=white"> <img src="https://img.shields.io/badge/Wav2Vec2-0467DF?style=for-the-badge&logo=meta&logoColor=white">

**LLM·검색**  
<img src="https://img.shields.io/badge/OpenAI_API-74AA9C?style=for-the-badge&logo=openai&logoColor=white"> <img src="https://img.shields.io/badge/Gemini_API-4285F4?style=for-the-badge&logo=google&logoColor=white"> <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white"> <img src="https://img.shields.io/badge/MCP-1A1A1A?style=for-the-badge&logo=modelcontextprotocol&logoColor=white"> <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white"> <img src="https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logo=meta&logoColor=white">

**웹·API·데이터베이스**  
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"> <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"> <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white">

**개발 환경**  
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white">

---

## 📚 학력·수상·자격

**학력**

- [광운대학교](https://ic.kw.ac.kr:501/program/process.php) — 데이터사이언스 전공 공학사 (부전공: 국제무역) (2019 – 2026)
- [성신여자대학교](https://m.dhnews.co.kr/news/view/1065594826213812) — 비학위 과정 ─ 인공지능 (2024)
- [한국외국어대학교](https://ime.hufs.ac.kr/bbs/ime/509/71087/artclView.do) — 비학위 과정 ─ 자연어처리 (2023)

**수료·자격**

- [데이터 사이언스 아카데미 (SCIT Master)](https://newtradecampus.kita.net/page/user_job_CloudIT_courseguide_outline) — 한국무역협회(KITA) (2025)
- [데이터 인텔리전스 과정 (LG Aimers)](https://lgresearch.ai/news/view?seq=488) — LG AI Research (2024)
- [데이터 사이언스/엔지니어링 (K-Digital)](https://www.multicampus.com/em/enrolment/courseDetai?p_menu=NzUjU1VC&p_gubun=Qw==&corsCd=FA00NM) — Multicampus (2022)

**수상**

- 1위 — 사이버보안 AI·빅데이터 챌린지, 한국인터넷진흥원(KISA) (2023)
- 1위 — 빅데이터 활용 공모전, Multicampus (2022)
- 2위 — SCIT 과정 프로젝트 발표회, 한국무역협회(KITA) (2025)
- 2위 — 졸업 전시회 / 산학협력 SW 프로젝트 발표회, 광운대학교 인공지능융합대학 (2024)

---

<sub>이 페이지의 수치는 각 프로젝트 저장소를 근거로 합니다.</sub>
