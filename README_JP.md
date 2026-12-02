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

- **[日本語話者のための韓国語発音コーチング](https://github.com/fairyofdata/PhonemeJP2KR)** · *改善中* · [🖼️ 結果画面](https://raw.githubusercontent.com/fairyofdata/PhonemeJP2KR/main/docs/assets/demo_phoneme_diff.png)  
  2026.05 – ・ 個人開発
- **[LLMによるESGポートフォリオ最適化](https://github.com/fairyofdata/PortfolioOpt4ESG)** · [📄 論文](https://doi.org/10.1007/s10614-026-11413-9)  
  2023.11 – 2025.03 ・ チーム3名
- **[音声によるJ-POP検索とプレイリスト生成](https://github.com/fairyofdata/RAGSTT4Lyrics)**  
  2025.07 – 2025.09 ・ チーム6名
- **[日韓の報道を比較し、中立的な記事にまとめる](https://github.com/fairyofdata/Neutralize4KRJP)**  
  2024.10 – 2024.11 ・ 個人開発
- **[ボイスフィッシング・スミッシング検出](https://github.com/fairyofdata/AntiPhishingNLP)**  
  2023 ・ チーム5名
- **[迂回表現による卑語の検出](https://github.com/fairyofdata/SepticFilterNLP)**  
  2022 ・ チーム6名

### 進行中

- **[韓国語話者のための日本語作文コーチ](https://github.com/fairyofdata/PragmaticsKR2JP)**  
  2026.09 – ・ 個人開発
- **[クラウドLLMに渡す前に文書を判定する、ローカルの仮名化ゲート](https://github.com/fairyofdata/Prudentia)**  
  2026.09 – ・ 個人開発
- **[エージェントがツールとして呼ぶ、ローカルの音声合成・認識サーバー](https://github.com/fairyofdata/Harmonia)**  
  2026.10 – ・ 個人開発
- **[リポジトリ共通のCIワークフローと公開リポジトリの衛生チェック](https://github.com/fairyofdata/Concordia)**  
  2026.11 – ・ 個人開発 ・ 公開・非公開リポジトリ14件のCIが利用
- **[日韓メディアの外にある世界の報道地形 — 露出の差とフレーミングの比較](https://github.com/fairyofdata/Beyond4KRJP)**  
  2026.11 – ・ 個人開発 ・ 合成データで端から端まで動く骨格の段階
- **[譜面生成を、オーディオ特徴量系列を条件とするトークン生成として扱うリズムゲーム](https://github.com/fairyofdata/RhythmNN)**  
  2026.10 – ・ 個人開発 ・ 外部の譜面コーパスなしに一人のプレイと修正から学ぶ設計、ゲーム・規則生成・エディタは動作
- **[音を保つ日本語↔韓国語の歌詞翻案ツール](https://github.com/fairyofdata/Lyrics4JPKR)**  
  2026.11 – ・ 個人開発 ・ 設計段階（実装前）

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

## 📚 学歴・受賞・資格

**学歴**

- [光云大学](https://ic.kw.ac.kr:501/program/process.php) — データサイエンス専攻・工学士（副専攻：国際貿易） (2019 – 2026)
- [誠信女子大学](https://m.dhnews.co.kr/news/view/1065594826213812) — 非学位課程 ─ 人工知能 (2024)
- [韓国外国語大学](https://ime.hufs.ac.kr/bbs/ime/509/71087/artclView.do) — 非学位課程 ─ 自然言語処理 (2023)

**修了・資格**

- [データサイエンスアカデミー（SCIT Master）](https://newtradecampus.kita.net/page/user_job_CloudIT_courseguide_outline) — 韓国貿易協会（KITA） (2025)
- [データインテリジェンス課程（LG Aimers）](https://lgresearch.ai/news/view?seq=488) — LG AI Research (2024)
- [データサイエンス／エンジニアリング（K-Digital）](https://www.multicampus.com/em/enrolment/courseDetai?p_menu=NzUjU1VC&p_gubun=Qw==&corsCd=FA00NM) — Multicampus (2022)

**受賞**

- 🏆 1位 — サイバーセキュリティAI・ビッグデータチャレンジ, 韓国インターネット振興院（KISA） (2023)
- 🏆 1位 — ビッグデータ活用コンテスト, Multicampus (2022)
- 🏆 2位 — SCIT課程 プロジェクト発表会, 韓国貿易協会（KITA） (2025)
- 🏆 2位 — 卒業展示会／産学連携SWプロジェクト展, 光云大学 人工知能融合大学 (2024)
