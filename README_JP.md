<!-- 原本: README_KR.md（韓国語版が原本、英語・日本語は翻訳）· 文面はポートフォリオサイトと同じ（サイトの data.json から生成）· 同期: 2026-12-03 -->

# こんにちは！ 👋

[English](README.md) · [한국어](README_KR.md) · [日本語](README_JP.md)

日本・岡山で働くAIエンジニア、**白 知憲**（ペク・ジホン）です。

データサイエンス（自然言語処理）を専攻し、LLMと機械学習を活用したシステムの設計と実装に取り組んできました。

LLMをサービスに活用するときは、まず目的に合った出力がどれだけ安定して得られるかを測り、その結果から任せる範囲と制御の方法を決めます。引き継いだ人が使い続けられることも確かめます。

身近になったAIを、暮らしや仕事の中で安心して使えるものにする。それが私の目指すエンジニアリングです。

🌐 **ポートフォリオ** : https://fairyofdata.web.app/  
📧 **Email** : fairyofdata@gmail.com  
💼 **LinkedIn** : https://www.linkedin.com/in/hjbaek/

---

## 🗂️ プロジェクト

各プロジェクトの説明・数値・図は[ポートフォリオサイト](https://fairyofdata.web.app/)にあります。

### 完了

- 2026 · **[日本語話者のための韓国語発音コーチング](https://github.com/fairyofdata/PhonemeJP2KR)**  
  WhisperとWav2Vec2の認識の差から、学習者が自分では聞き取れない発音の誤りを音素単位で示します。
- 2023 – 2025 · **[LLMによるESGポートフォリオ最適化](https://github.com/fairyofdata/PortfolioOpt4ESG)**  
  ニュース138万件から算出したESGスコアと利用者の価値観をBlack-Littermanモデルに反映し、ポートフォリオを組みます。
- 2025 · **[音声によるJ-POP検索とプレイリスト生成](https://github.com/fairyofdata/RAGSTT4Lyrics)**  
  覚えている歌詞を一節口にすると曲を探し、プレイリストのタイトルと説明を作ります。
- 2024 · **[日韓の報道を比較し、中立的な記事にまとめる](https://github.com/fairyofdata/Neutralize4KRJP)**  
  同じ出来事を扱った日韓の記事を比べ、共通の事実と強調点の違いを分けた一本の記事にまとめます。
- 2023 · **[ボイスフィッシング・スミッシング検出](https://github.com/fairyofdata/AntiPhishingNLP)**  
  KoBERT・KoELECTRA・Att-BiLSTMのアンサンブルでスミッシングを判別します。
- 2022 · **[迂回表現による卑語の検出](https://github.com/fairyofdata/SepticFilterNLP)**  
  文字の分解や記号の挿入で隠した卑語を、字母単位で検出します。

### 進行中

- 2026 · **[韓国語話者のための日本語作文コーチ](https://github.com/fairyofdata/PragmaticsKR2JP)**  
  LLMは誤りの位置と種類だけを付け、原文照合・採点・集計はコードが担う作文コーチです。
- 2026 · **[クラウドLLMに渡す前に文書を判定する、ローカルの仮名化ゲート](https://github.com/fairyofdata/Prudentia)**  
  文書を仮名化して送るか、ローカルだけで扱うかを、ローカルモデルが先に判定します。
- 2026 · **[エージェントがツールとして呼ぶ、ローカルの音声合成・認識サーバー](https://github.com/fairyofdata/Harmonia)**  
  TTS 3種とWhisper STTを、クラウド呼び出しなしでOpenAI互換HTTP・MCPとして提供します。
- 2026 · **[リポジトリ共通のCIワークフローと公開リポジトリの衛生チェック](https://github.com/fairyofdata/Concordia)**  
  公開・非公開リポジトリ14件のCIが共通で使うワークフローと衛生チェックです。
- 2026 · **[日韓メディアの外にある世界の報道地形 — 露出の差とフレーミングの比較](https://github.com/fairyofdata/Beyond4KRJP)**  
  日韓以外の各国の報道が、同じ出来事をどれだけ、どう扱うかを比べます。
- 2026 · **[譜面生成を、オーディオ特徴量系列を条件とするトークン生成として扱うリズムゲーム](https://github.com/fairyofdata/RhythmNN)**  
  外部の譜面なしに、一人のプレイと修正だけで譜面生成を学習するよう設計しました。
- 2026 · **[音を保つ日本語↔韓国語の歌詞翻案ツール](https://github.com/fairyofdata/Lyrics4JPKR)**  
  原曲の歌詞の響きを保ちながら、日本語と韓国語の間で翻案します。

---

## 💻 技術スタック

**機械学習・音声**  
<img src="https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54"> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"> <img src="https://img.shields.io/badge/Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black"> <img src="https://img.shields.io/badge/Whisper-412991?style=for-the-badge&logo=openai&logoColor=white"> <img src="https://img.shields.io/badge/Wav2Vec2-0467DF?style=for-the-badge&logo=meta&logoColor=white">

**LLM・検索**  
<img src="https://img.shields.io/badge/OpenAI_API-74AA9C?style=for-the-badge&logo=openai&logoColor=white"> <img src="https://img.shields.io/badge/Gemini_API-4285F4?style=for-the-badge&logo=google&logoColor=white"> <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white"> <img src="https://img.shields.io/badge/MCP-1A1A1A?style=for-the-badge&logo=modelcontextprotocol&logoColor=white"> <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white"> <img src="https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logo=meta&logoColor=white">

**Web・API・データベース**  
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"> <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"> <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white">

**開発環境**  
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white">

---

## 📚 学歴・論文・受賞・資格

**学歴**

- [光云大学](https://ic.kw.ac.kr:501/program/process.php) — データサイエンス専攻・工学士（副専攻：国際貿易） (2019 – 2026)
- [誠信女子大学](https://m.dhnews.co.kr/news/view/1065594826213812) — 非学位課程 ─ 人工知能 (2024)
- [韓国外国語大学](https://ime.hufs.ac.kr/bbs/ime/509/71087/artclView.do) — 非学位課程 ─ 自然言語処理 (2023)

**論文**

- [LLMによるESGポートフォリオ最適化](https://doi.org/10.1007/s10614-026-11413-9) — Computational Economics, Springer (2026)
- [日本語話者の韓国語発音評価：2つの音声認識モデルの差と規則ベースG2P（仮題）](https://github.com/fairyofdata/PhonemeJP2KR) — 準備中

**修了・資格**

- [データサイエンスアカデミー（SCIT Master）](https://newtradecampus.kita.net/page/user_job_CloudIT_courseguide_outline) — 韓国貿易協会（KITA） (2025)
- [データインテリジェンス課程（LG Aimers）](https://lgresearch.ai/news/view?seq=488) — LG AI Research (2024)
- [データサイエンス／エンジニアリング（K-Digital）](https://www.multicampus.com/em/enrolment/courseDetai?p_menu=NzUjU1VC&p_gubun=Qw==&corsCd=FA00NM) — Multicampus (2022)

**受賞**

- 🏆 1位 — サイバーセキュリティAI・ビッグデータチャレンジ, 韓国インターネット振興院（KISA） (2023)
- 🏆 1位 — ビッグデータ活用コンテスト, Multicampus (2022)
- 🏆 2位 — SCIT課程 プロジェクト発表会, 韓国貿易協会（KITA） (2025)
- 🏆 2位 — 卒業展示会／産学連携SWプロジェクト展, 光云大学 人工知能融合大学 (2024)
