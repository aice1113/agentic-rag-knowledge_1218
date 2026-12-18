# agentic-rag-knowledge

外部の LLM API を使わず、Google Colab（T4 GPU）上のローカルモデルだけで動く、マルチモーダル対応の Agentic RAG システムです。
HTML・PDF・画像からナレッジを作ってこのリポジトリ（Private）に保存し、Gradio の画面から根拠付きで質問に答えます。

要件の詳細は [REQUIREMENTS.md](REQUIREMENTS.md) を参照してください。

> **ステータス**：初期ファイルのみ。ノートブックはこれから実装します（REQUIREMENTS.md 10章のステップ2以降）。

## 構成

| パス | 内容 |
| :--- | :--- |
| `notebooks/01_ingest_to_github.ipynb` | 参照データを取得してナレッジを作り、このリポジトリへ Push する（未実装） |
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

### 1. GitHub のトークンを作る
1. GitHub の Settings → Developer settings → Fine-grained personal access tokens → Generate new token を開く。
2. Repository access で **Only select repositories** を選び、このリポジトリだけを指定する。
3. Permissions で **Contents: Read and write** だけを付ける（他の権限は付けない）。
4. 有効期限を設定する（例：90日）。期限が来たら作り直す。

### 2. リポジトリの保護設定
- Settings → Code security で、**Secret scanning** と **Push protection** が表示されていれば有効にする（アカウントのプランによっては、Private リポジトリでは使えません）。
- 使えない場合も、01 ノートブックの Push 前検査でトークンらしき文字列の混入を止めます。

### 3. Colab のシークレットに登録する
Colab の左側の鍵アイコンを開き、次の名前で登録して、ノートブックからのアクセスを許可します。値をコードやセルの出力に書かないでください。

| 名前 | 必須 | 内容 |
| :--- | :--- | :--- |
| `GITHUB_TOKEN` | ○ | 手順1で作ったトークン |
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

## 既知の制約

- 参照データには、答えられるマルチホップ質問を作れる組み合わせがありません。そのため、マルチホップ推論は「1つ目の事実は見つかるが、2つ目がない → 情報不足と答える」形（TC-01）でのみ検証します。
- 同時に処理できる質問は1件だけです（GPU 1枚のため）。

## 動作確認済みバージョン

実装後に記入します（ライブラリのバージョン、モデルの revision、T4 での計測値）。

## 評価セット（`eval/golden_qa.jsonl`）

- 12問（単純な事実確認5、マルチホップで答えられない質問2、画像2、答えられない質問3）。
- `evidence.text` は正解の根拠となる原文です。参照データに含まれることを確認済みです（画像は目視で書き起こした内容と照合）。
- `status: draft` の問題は、利用者が正解を確認したら `confirmed` に変えてください。
