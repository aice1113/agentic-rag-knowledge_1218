# agentic-rag-knowledge_1218

外部の LLM API を使わず、Google Colab（T4 GPU）上のローカルモデルだけで動く、マルチモーダル対応の Agentic RAG システムです。
HTML・PDF・画像からナレッジを作ってこのリポジトリ（**公開**）に保存し、Gradio の画面から根拠付きで質問に答えます。

要件の詳細は [REQUIREMENTS.md](REQUIREMENTS.md) を参照してください。

> **ステータス**：`01_ingest_to_github.ipynb` を実装済み（Colab T4 での実行は未確認）。`02_agentic_rag_app.ipynb` は未実装です。

## 構成

| パス | 内容 |
| :--- | :--- |
| `notebooks/01_ingest_to_github.ipynb` | 参照データを取得してナレッジを作り、このリポジトリへ Push する |
| `notebooks/02_agentic_rag_app.ipynb` | ナレッジを読み込み、Agentic RAG と Gradio の画面を起動する（未実装） |
| `knowledge/` | `chunks.json` / `embeddings.npy` / `manifest.json`（01 ノートブックが生成する） |
| `eval/golden_qa.jsonl` | 評価用の質問と正解（12問・原案） |
| `eval/results/` | 評価結果 |

## 使用モデル

| 役割 | モデル |
| :--- | :--- |
| 画像読取・推論・回答生成（兼用） | `Qwen/Qwen3-VL-4B-Instruct`（4bit 量子化、`torch.float16`） |
| Embedding | `cl-nagoya/ruri-v3-310m` |
| キーワード検索 | SudachiPy + rank-bm25 |

## セットアップ

> **このリポジトリは公開されています。** 置いたものは誰でも閲覧できます。トークン・パスワード・社内文書・個人情報は絶対に置かないでください。ナレッジに取り込むのは、再配布が認められた一般公開の情報だけにしてください。

### 1. GitHub のトークンを作る（Push する 01 ノートブックだけで使う）
1. GitHub の Settings → Developer settings → Fine-grained personal access tokens → Generate new token を開く。
2. Repository access で **Only select repositories** を選び、このリポジトリだけを指定する。
3. Permissions で **Contents: Read and write** だけを付ける（他の権限は付けない）。
4. 有効期限を設定する（例：90日）。期限が来たら作り直す。

### 2. リポジトリの保護設定
- Settings → Code security で、**Secret scanning** と **Push protection** を有効にする。
- 01 ノートブックも、Push の前にトークンらしき文字列の混入を検査します。
- 万一トークンを Push してしまった場合は、ファイルを消すだけでは不十分です。すぐに GitHub でそのトークンを無効化し、作り直してください。

### 3. Colab のシークレットに登録する
Colab の左側の鍵アイコンを開き、次の名前で登録して、ノートブックからのアクセスを許可します。値をコードやセルの出力に書かないでください。

| 名前 | 必須 | 内容 |
| :--- | :--- | :--- |
| `GITHUB_TOKEN` | 01 のみ | 手順1で作ったトークン。02 ノートブックは公開リポジトリをトークンなしで読むため不要 |
| `HF_TOKEN` | — | Hugging Face からのダウンロードが制限されるときに使う |
| `GRADIO_USERNAME` / `GRADIO_PASSWORD` | — | 外部公開リンク（`share=True`）を使うときだけ必要 |

リポジトリ名とブランチは、ノートブック先頭の設定セル（`GITHUB_REPO`, `GITHUB_BRANCH`）に書きます。これらは秘密情報ではありません。

### 4. 実行
1. Colab で「ランタイム → ランタイムのタイプを変更」から **T4 GPU** を選ぶ。
2. `01_ingest_to_github.ipynb` を上から順に実行する（ナレッジを作って Push する）。
3. `02_agentic_rag_app.ipynb` を上から順に実行する（画面がノートブック内に表示される）。

Colab 無料版では、T4 が割り当てられない時間帯や、セッションが切れることがあります。どちらのノートブックも、最初から実行し直せば元の状態に戻ります。

## 運用上の注意

- **外部公開リンク**：既定ではオフです（`GRADIO_SHARE=False`）。他の人に見せるときだけ `True` にしてください。その場合は、質問と回答が Gradio のサーバーを経由することと、認証が必須になることに注意してください。使い終わったらすぐに止めてください。
- **コミット前**：ノートブックの出力をクリアしてからコミットしてください（`nbstripout` の導入を推奨）。
- **ページ番号**：`page_no` は PDF の物理ページ番号です。参照 PDF では印刷されたページ番号と一致しますが、他の PDF ではずれることがあります。
- **画像由来の情報**：VLM で読み取ったチャンクには誤読の可能性があり、画面上でもその旨を表示します。

## データの出典

ナレッジ（`knowledge/`）は、次の公開情報から自動で抽出したものです。各コンテンツの権利は、それぞれの権利者に帰属します。権利者から削除を求められた場合は、すぐに対応します。

| 種別 | 名称 | URL | 取得日 |
| :--- | :--- | :--- | :--- |
| HTML | ニュースサンプルサイト（RAG セミナー用サンプル） | https://koichi-imamura.github.io/rag-seminar/news_sample.html | Ingest 時に記入 |
| PDF | 厚生労働省「モデル就業規則」 | https://www.mhlw.go.jp/content/001620507.pdf | Ingest 時に記入 |
| 画像 | 衛星管制システム 定期点検のお知らせ（RAG セミナー用サンプル） | https://raw.githubusercontent.com/koichi-imamura/rag-seminar/main/notice_sample.png | Ingest 時に記入 |

> 取り込み対象を追加するときは、取得元の利用規約で再配布（二次利用）が認められているかを確認し、この表に追記してください。

## 既知の制約

- 参照データには、答えられるマルチホップ質問を作れる組み合わせがありません。そのため、マルチホップ推論は「1つ目の事実は見つかるが、2つ目がない → 情報不足と答える」形（TC-01）でのみ検証します。
- 同時に処理できる質問は1件だけです（GPU 1枚のため）。

## 動作確認の状況

### 01_ingest_to_github.ipynb
ノートブックで固定しているバージョン：`transformers==5.27.1`、`accelerate==1.16.0`、`bitsandbytes==0.51.0`、`sentence-transformers==6.3.0`、`pypdf==7.4.1`、`pypdfium2==5.15.2`、`beautifulsoup4==4.15.0`（`torch` は Colab に入っているものを使う。2.6 以上が必要）。

| 範囲 | 確認方法 | 結果 |
| :--- | :--- | :--- |
| 取得・抽出・ノイズ除去・チャンク化・manifest・Push 前検証・評価セットの根拠の紐づけ | 実データで、GPU なしの環境でノートブックのセルをそのまま実行（DRY_RUN） | 698 チャンク（HTML 500、PDF 197、画像 1）。評価セットの根拠 7件すべてを紐づけ。検証はすべて合格 |
| Embedding（ruri-v3-310m） | CPU で実際に生成し、テスト質問で検索 | TC-01〜03 の根拠チャンクがすべて1位 |
| VLM の入力作成（Qwen3-VL のプロセッサ） | CPU で実行 | 通知画像は約190トークン、PDF 表紙は縮小後に約960トークン |
| **VLM の読み込みと生成（4bit, T4）** | — | **未確認**（GPU が必要。Colab での初回実行で確認する） |
| **GitHub への Push（Git Data API）** | — | **未確認**（トークンが必要。Colab での初回実行で確認する） |

Colab での初回実行の後、VRAM のピーク・所要時間・モデルの revision をここに記入します。

## 評価セット（`eval/golden_qa.jsonl`）

- 12問（単純な事実確認5、マルチホップで答えられない質問2、画像2、答えられない質問3）。
- `evidence.text` は正解の根拠となる原文です。参照データに含まれることを確認済みです（画像は目視で書き起こした内容と照合）。
- `status: draft` の問題は、利用者が正解を確認したら `confirmed` に変えてください。
