<div align="center">

<img src="docs/assets/cloud-cards.svg" width="100%" alt="KoeFlux ASR Cloud Cards — run Japanese speech recognition across multiple cloud execution environments">

# KoeFlux ASR Cloud

**日本語文字起こしを、Colab以外のクラウドでも。**<br>
Japanese-first speech-to-text · GPU notebooks · Serverless GPU · Speech APIs

[![License: MIT](https://img.shields.io/github/license/Taichi2005/koeflux-asr-cloud?color=70dcc6)](LICENSE)
[![Release](https://img.shields.io/github/v/release/Taichi2005/koeflux-asr-cloud?include_prereleases)](https://github.com/Taichi2005/koeflux-asr-cloud/releases)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](cloud_cards/README-core.md)
[![QA](https://img.shields.io/badge/offline%20QA-49%20passed-2D8F7A)](cloud_cards/QA-summary.md)

[English](#english) · [カードを選ぶ](#クラウド実行カード) · [使い方](#はじめかた) · [検証状況](#検証状況)

</div>

## クラウド実行カード

KoeFlux ASR Cloudは、既存の[KoeFlux ASR（Google Colab版）](https://github.com/Taichi2005/koeflux-asr)から切り出した、クラウド環境別の音声認識ソースコード集です。

> [!IMPORTANT]
> コードプレビューです。各クラウドの実機推論・API実送信は未確認です。GPU割当、無料クレジット、アカウント資格は提供元に依存します。登録・クラウド実行・API送信や課金の許可が不要になるわけではありません。

| カード | 実行方式 | 入口 |
| :--- | :--- | :--- |
| **Kaggle** | T4×2でファイル並列・1枚でも動作する設計 | [専用Notebook](cloud_cards/kaggle/notebooks/KoeFlux_ASR_Kaggle.ipynb) · [ガイド](cloud_cards/kaggle/README.md) |
| **Modal** | L4/T4のサーバーレスGPU、明示的な送信・費用確認 | [CLI](cloud_cards/modal/modal_batch.py) · [ガイド](cloud_cards/modal/README.md) |
| **Hugging Face ZeroGPU** | Granite TurboCTC・短時間のGradioアプリ | [Spaceテンプレート](cloud_cards/zerogpu/README.md) |
| **Cloudflare Workers AI** | 固定Whisper API、Dry Runが既定 | [ガイド](cloud_cards/api/Cloudflare-README.md) |
| **Groq** | 固定Whisper API、送信・費用の確認と上限管理 | [ガイド](cloud_cards/api/Groq-README.md) |
| **Portable Jupyter** | ModelScope、Databricks、Saturn、Lightning、Paperspace、ローカルCUDA | [Notebook](cloud_cards/portable/notebooks/KoeFlux_ASR_Portable.ipynb) · [互換性ガイド](cloud_cards/portable/docs/COMPATIBILITY.md) |

### 共通CUDAモデル

| モデル | 対応 |
| :--- | :--- |
| **Haas-ja v1.5 ONNX FP16** | 日本語優先の標準。CUDAエンコーダー・CPUネイティブデコーダー |
| Granite TurboCTC | 日本語を含む7言語に対応、並列処理を重視 |
| Whisper large-v3-turbo | 多言語認識 |
| Cohere Transcribe 2 | 多言語・日本語の比較候補 |

共通CUDAコアのモデルセットはKaggle、Modal、Portable向け。ZeroGPUと固定ASR APIは専用モデル構成です。TXT、時刻付きTXT、SRT、JSONを生成し、時刻情報は実音声のクリップ区間です（単語単位ではありません）。

## はじめかた

1. [カード一覧](cloud_cards/README.md)から使うサービスを選びます。
2. リポジトリ全体を取得して公式の利用条件を確認し、カードのガイドに従います（単体Notebookだけでは共通コアを利用できません）。
3. 私有の音声のみを処理し、必要なら課金上限・アップロード先・ファイル公開範囲を先に確認します。
4. 初回は短い合成音声や非機密の音声で確認してください。

```bash
git clone https://github.com/Taichi2005/koeflux-asr-cloud.git
cd koeflux-asr-cloud/cloud_cards
```

[共通コアの依存関係・キャッシュ設定](cloud_cards/README-core.md) · [コードプレビューのリリース](https://github.com/Taichi2005/koeflux-asr-cloud/releases)

## 検証状況

| テスト | 合格 |
| :--- | ---: |
| 共通CUDAコア | 7 |
| Kaggle | 6 |
| Modal | 13 |
| ZeroGPU | 9 |
| Cloudflare / Groq | 8 |
| Portable Jupyter | 6 |
| **合計** | **49** |

1件はWindowsシンボリックリンク権限の制限でスキップ。Pythonと3つのNotebook形式、実FFmpeg・合成音声・モックを検証しました。全GPU/TPUの実機性能、個別サービスでの利用資格は保証しません。

再現するには、Python 3.11+ と FFmpeg / ffprobe を用意して以下を実行します。

```bash
cd cloud_cards
python -m pip install -r requirements-dev.txt
python validate_cards.py
```

[QA詳細](cloud_cards/QA-summary.md) · [ソースチェックサム](cloud_cards/SHA256SUMS.txt)

## English

**KoeFlux ASR Cloud** is a Japanese-first speech-to-text source preview for cloud platforms beyond Google Colab. It includes a Kaggle dual-GPU notebook, an ephemeral Modal GPU CLI, a Hugging Face ZeroGPU Space template, fixed Cloudflare/Groq speech API clients and a portable CUDA notebook. Shared CUDA presets include Haas-ja, Granite TurboCTC, Whisper Turbo and Cohere Transcribe 2.

All six offline regression suites passed (49 tests, one permission-related skip); actual GPU allocation, cloud deployment and live API transcription have **not** been verified. The [original Colab editions](https://github.com/Taichi2005/koeflux-asr) remain separate and unchanged.

## License

[MIT](LICENSE) applies to the source code. Model weights, third-party runners/libraries, and cloud services retain their respective licenses and terms. No model weights, private recordings or credentials are included.
