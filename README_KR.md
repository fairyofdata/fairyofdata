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

각 프로젝트의 설명·수치·그림은 [포트폴리오 사이트](https://fairyofdata.web.app/?lang=ko)에 있습니다.

### 완료

- 2026 · **[일본어 화자를 위한 한국어 발음 코칭](https://github.com/fairyofdata/PhonemeJP2KR)**  
  Whisper와 Wav2Vec2의 인식 차이로, 스스로 듣지 못하는 발음 오류를 음소 단위로 짚습니다.
- 2023 – 2025 · **[LLM 기반 ESG 포트폴리오 최적화](https://github.com/fairyofdata/PortfolioOpt4ESG)**  
  뉴스 138만 건으로 매긴 ESG 점수와 사용자의 가치관을 Black-Litterman 모델에 반영해 포트폴리오를 구성합니다.
- 2025 · **[음성으로 찾는 J-POP 검색과 플레이리스트 생성](https://github.com/fairyofdata/RAGSTT4Lyrics)**  
  기억나는 가사 한 소절을 말하면 곡을 찾고, 플레이리스트 제목과 설명을 만들어 줍니다.
- 2024 · **[일본·한국 보도를 비교해 중립적인 기사로 정리](https://github.com/fairyofdata/Neutralize4KRJP)**  
  같은 사안을 다룬 한·일 기사를 비교해, 공통 사실과 강조점의 차이를 나눈 기사 한 편으로 합성합니다.
- 2023 · **[보이스피싱·스미싱 탐지](https://github.com/fairyofdata/AntiPhishingNLP)**  
  KoBERT·KoELECTRA·Att-BiLSTM 앙상블로 스미싱 문자를 판별합니다.
- 2022 · **[우회 비속어 탐지](https://github.com/fairyofdata/SepticFilterNLP)**  
  글자 분리나 기호 삽입으로 숨긴 욕설을 자모 단위로 잡아냅니다.

### 진행 중

- 2026 · **[한국어 화자를 위한 일본어 작문 코치](https://github.com/fairyofdata/PragmaticsKR2JP)**  
  LLM은 오류의 위치와 유형만 붙이고, 원문 대조·채점·집계는 코드가 맡는 작문 코치입니다.
- 2026 · **[클라우드 LLM에 넘기기 전에 문서를 판정하는 로컬 가명화 관문](https://github.com/fairyofdata/Prudentia)**  
  문서를 가명화해 보낼지, 로컬에서만 다룰지를 로컬 모델이 먼저 판정합니다.
- 2026 · **[에이전트가 도구로 부르는 로컬 음성 합성·인식 서버](https://github.com/fairyofdata/Harmonia)**  
  TTS 3종과 Whisper STT를 클라우드 호출 없이 OpenAI 호환 HTTP·MCP로 제공합니다.
- 2026 · **[레포 공용 CI 워크플로와 공개 저장소 위생 검사](https://github.com/fairyofdata/Concordia)**  
  공개·비공개 레포 14곳의 CI가 함께 쓰는 워크플로와 위생 검사입니다.
- 2026 · **[한일 언론 바깥의 세계 보도 지형 — 노출 격차·프레이밍 대조](https://github.com/fairyofdata/Beyond4KRJP)**  
  한·일 밖의 세계 각국 보도가 같은 사안을 얼마나, 어떻게 다루는지 비교합니다.
- 2026 · **[채보 생성을 오디오 특징 시퀀스 조건의 토큰 생성으로 다루는 리듬게임](https://github.com/fairyofdata/RhythmNN)**  
  외부 채보 없이, 한 사람의 플레이와 수정만으로 채보 생성을 학습하도록 설계했습니다.
- 2026 · **[소리를 지키는 일본어↔한국어 가사 번안 도구](https://github.com/fairyofdata/Lyrics4JPKR)**  
  원곡 가사의 소리를 살리면서 일본어와 한국어 사이를 번안합니다.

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

## 📚 학력·논문·수상·자격

**학력**

- [광운대학교](https://ic.kw.ac.kr:501/program/process.php) — 데이터사이언스 전공 공학사 (부전공: 국제무역) (2019 – 2026)
- [성신여자대학교](https://m.dhnews.co.kr/news/view/1065594826213812) — 비학위 과정 ─ 인공지능 (2024)
- [한국외국어대학교](https://ime.hufs.ac.kr/bbs/ime/509/71087/artclView.do) — 비학위 과정 ─ 자연어처리 (2023)

**논문**

- [LLM 기반 ESG 포트폴리오 최적화](https://doi.org/10.1007/s10614-026-11413-9) — Computational Economics, Springer (2026)
- [일본어 화자의 한국어 발음 평가: 두 음성 인식 모델의 차이와 규칙 기반 G2P (가제)](https://github.com/fairyofdata/PhonemeJP2KR) — 준비 중

**수료·자격**

- [데이터 사이언스 아카데미 (SCIT Master)](https://newtradecampus.kita.net/page/user_job_CloudIT_courseguide_outline) — 한국무역협회(KITA) (2025)
- [데이터 인텔리전스 과정 (LG Aimers)](https://lgresearch.ai/news/view?seq=488) — LG AI Research (2024)
- [데이터 사이언스/엔지니어링 (K-Digital)](https://www.multicampus.com/em/enrolment/courseDetai?p_menu=NzUjU1VC&p_gubun=Qw==&corsCd=FA00NM) — Multicampus (2022)

**수상**

- 🏆 1위 — 사이버보안 AI·빅데이터 챌린지, 한국인터넷진흥원(KISA) (2023)
- 🏆 1위 — 빅데이터 활용 공모전, Multicampus (2022)
- 🏆 2위 — SCIT 과정 프로젝트 발표회, 한국무역협회(KITA) (2025)
- 🏆 2위 — 졸업 전시회 / 산학협력 SW 프로젝트 발표회, 광운대학교 인공지능융합대학 (2024)
