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

### [日本語話者のための韓国語発音コーチング](https://github.com/fairyofdata/PhonemeJP2KR)

2026.05 – ・ 個人開発  

韓国語を学ぶ日本語話者は、自分の発音の誤りを聞き取れないことがよくあります。母語の知覚カテゴリが音を先にふるい分けてしまうためです。このシステムは、言語モデルを持ち単語として聞くWhisperと、言語モデルを持たず音として聞くWav2Vec2-CTCを比較して、その差を測ります。スコアは標準発音法の規則を実装した純PythonのG2Pエンジンと字母単位の整列で算出します。LLMはスコアを出さず、構造化された結果を読んでフィードバックを書きます。LLMの採点は同じ入力でIPA表記が4通りに分かれたため採点は規則処理に置き、その妥当性は実音声615件の人手評価と照合して確かめました。

- AI-Hub 日本語話者の韓国語発話 615件・198名、AUC 0.818、ρ = 0.473
- 古典的なGOPベースラインを上回る：AUC 0.818 対 0.606
- G2Pエンジン：事前に定めた手順で無作為抽出した学習語彙で 96.0%

`ASR` `G2P` `Evaluation` `Gemini` · [Webアプリの分析結果画面を見る](https://raw.githubusercontent.com/fairyofdata/PhonemeJP2KR/main/docs/assets/demo_phoneme_diff.png)

### [LLMによるESGポートフォリオ最適化](https://github.com/fairyofdata/PortfolioOpt4ESG)

2023.11 – 2025.03 ・ チーム3名  
🏆 光云大学 産学連携SWプロジェクト展 優秀賞（2位）  
🏆 2024年度 卒業展示会 優秀賞（2位）  

ESGを重視する投資家には、読みきれないほどの企業ニュースがあります。このプロジェクトでは、タスクごとにファインチューニングしたKoELECTRAで韓国の企業ニュースを採点し、その結果をBlack-Littermanモデルの投資家ビューとして組み込みます。TextRankによる抽出型要約でAPIのトークン使用量を削減しました。PMとしてチームを率い、前処理・NLPモデル・最適化を担当しました。研究成果は共著論文（第2著者）としてComputational Economics（Springer, 2026）に掲載されました。

- KOSPI上場68社・約138万件のニュース記事
- TextRank前処理によりOpenAI APIのトークン使用量を約65%削減

|   | シャープレシオ | 最大ドローダウン |
|---|---|---|
| KOSPI | 0.190 | 0.357 |
| ESG ETF | 0.251 | 0.352 |
| 均等加重 | 0.323 | 0.362 |
| **PortfolioOpt4ESG (τ = 0.5)** | **0.499** | **0.187** |

`NLP` `KoELECTRA` `Black-Litterman` `PM` · [論文ページを見る（Computational Economics, Springer）](https://doi.org/10.1007/s10614-026-11413-9)

### その他

- **[韓国語話者のための日本語作文コーチ](https://github.com/fairyofdata/PragmaticsKR2JP)** · *開発中*  
  2026.09 – ・ 個人開発  
  日本語作文の誤りを、固定の分類表に沿ってLLMが位置と種類だけタグ付けし、引用照合・タグなし修正の検出・3回採点の多数決・集計はコードが行う。プロンプトの規則が守られないことを実験で確かめ、コード検査に移した。  
  `LLM-as-annotator` `Structured Outputs` `Streamlit`

- **[クラウドLLMに渡す前に文書を判定する、ローカルの仮名化ゲート](https://github.com/fairyofdata/Prudentia)** · *開発中*  
  2026.09 – ・ 個人開発  
  機微な項目をルール・人が確定した用語集・ローカルLLMの順に探し、文書を仮名化して送るか、ローカルだけで扱うかを判定する。韓国語・日本語・英語の混在文書が対象。合成データで測ると、名前を伏せても文書の内容は原文と同程度に読み取れたため、内容そのものが機微な文書はローカル専用に回す判定を加えた。  
  `Local LLM` `MCP` `Pseudonymization`

- **[音声によるJ-POP検索とプレイリスト生成](https://github.com/fairyofdata/RAGSTT4Lyrics)** · 🏆 韓国貿易協会（KITA）SCIT課程 発表優秀賞（2位）  
  2025.07 – 2025.09 ・ チーム6名  
  覚えている歌詞の一節を話すとWhisperで文字起こしし、歌詞・楽曲・要約の3つのFAISSインデックスで曲を探す。GPTは見つかった曲の要約・タグからプレイリストのタイトルと説明を書く。チームプロジェクトURFITで音声・音楽マッチングのパートリーダーとして、検索・生成とその連携を担当。  
  `Whisper` `FAISS` `RAG` `FastAPI` `Spotify API` `Part lead`

- **[日韓の報道を比較し、中立的な記事にまとめる](https://github.com/fairyofdata/Neutralize4KRJP)**  
  2024.10 – 2024.11 ・ 個人開発  
  同じ出来事を報じた日韓の記事を構造化した英語要約にして比べ、共通の事実と食い違いを分けた一本の記事にまとめる。出力スキーマはPydanticで検証。  
  `Structured Outputs` `Pydantic`

- **[ボイスフィッシング・スミッシング検出](https://github.com/fairyofdata/AntiPhishingNLP)** · 🏆 韓国インターネット振興院（KISA）最優秀賞（1位）  
  2023 ・ チーム5名  
  スミッシングをKoBERT・KoELECTRA・Att-BiLSTMのアンサンブルで検出（ボイスフィッシングは別のデモ）。担当はAtt-BiLSTMの構成、ソフトボーティング戦略、SMOTEの適用、推論モジュールで、提案から実装までを主導（細部の一部はチームで共同）。  
  `Ensemble` `SMOTE`

- **[迂回表現による卑語の検出](https://github.com/fairyofdata/SepticFilterNLP)** · 🏆 Multicampus 最優秀賞（1位）  
  2022 ・ チーム6名  
  「미1친」「ㅁㅊ」のような変形表記の卑語を字母単位で検出。担当はクローリング、MySQLのスキーマ設計、データ取り込み、Django連携。  
  `Crawling` `MySQL` `Django`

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

- 1位 — サイバーセキュリティAI・ビッグデータチャレンジ, 韓国インターネット振興院（KISA） (2023)
- 1位 — ビッグデータ活用コンテスト, Multicampus (2022)
- 2位 — SCIT課程 プロジェクト発表会, 韓国貿易協会（KITA） (2025)
- 2位 — 卒業展示会／産学連携SWプロジェクト展, 光云大学 人工知能融合大学 (2024)

---

<sub>このページの数値は、各プロジェクトのリポジトリに基づいています。</sub>
