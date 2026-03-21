# AIプロバイダー設定

## 概要
Cyan Nookは以下のAIプロバイダーに対応しています。

プロバイダー | 種別 | APIキー | 特徴
-- | -- | -- | --
LM Studio | ローカルLLM | 不要 | PC上でLLMを実行。無料だがGPU推奨
Ollama | ローカルLLM | 不要 | CLI型のローカルLLM。軽量
Gemini | クラウドAPI | 必要 | Google AI。無料枠あり
OpenAI | クラウドAPI | 必要 | GPT-4o等。従量課金
Claude | クラウドAPI | 必要 | Anthropic。従量課金
Dify | プラットフォーム | 必要 | ワークフロー自由設計。上級者向け
WebLLM | ブラウザ内AI | 不要 | セットアップ不要。動作確認用（性能低）


***


## LM Studio

PCでLLMを動かす方法です。APIキー不要・無料で使えますが、ある程度のPCスペック（VRAM 4GB以上推奨）が必要です。

### 手順

1. [LM Studio](https://lmstudio.ai/) をダウンロード・インストール
2. LM Studioを起動し、好きなモデルをダウンロード
    - おすすめ: Qwen3-VL-4B-Instruct-GGUF など日本語対応の軽量モデル
    - Qwen3.5系はThink無効化できず挙動が不安定なため非推奨
3. LM Studioの Local Server タブでサーバーを起動（Startボタン）
4. Server Settings で Enable CORS を有効にする（ブラウザからの接続に必要）
5. Cyan Nookの 上部設定アイコン > LLM を開き、以下を設定:

設定項目 | 値
-- | --
API Type | LM Studio
Endpoint | http://localhost:1234/v1/chat/completions（自動入力）
Model | LM Studioで読み込んだモデル名

6. Test Connection で接続確認後、チャット欄からメッセージを送信

### ネットワーク越しに接続する場合
LM Studioが別のPCで動いている場合は、EndpointのIPアドレスを変更してください。
例: http://192.168.1.100:1234/v1/chat/completions

`LM Studio側で Serve on Local Network を有効にする必要があります。`


***


## Ollama

CLI型のローカルLLMランタイムです。LM Studioと同様にAPIキー不要・無料です。

### 手順
1. [Ollama](https://ollama.com/) をダウンロード・インストール
2. モデルをダウンロード: ollama pull qwen3:4b
3. Ollamaが起動していることを確認（デフォルトで自動起動）
4. Cyan Nookの 上部設定アイコン > LLM を開き、以下を設定:

設定項目 | 値
-- | --
API Type | Ollama
Endpoint | http://localhost:11434/api/generate（自動入力）
Model | qwen3:4b（ダウンロードしたモデル名）

5. Test Connection で接続確認

`注意: OllamaはデフォルトでCORSが制限されています。ブラウザから接続する場合は環境変数 OLLAMA_ORIGINS=* を設定してください。`


***

## Gemini（Google AI）

Google APIキーを使う方法です。PCスペックに依存せず使えます。

### 手順
1. [Google AI Studio](https://aistudio.google.com/apikey) にアクセスしてAPIキーを取得
2. Googleアカウントでログインし、「APIキーを作成」
3. Cyan Nookの 上部設定アイコン > LLM を開き、以下を設定:

設定項目 | 値
-- | --
API Type | Gemini
Endpoint | https://generativelanguage.googleapis.com/v1beta（自動入力）
API Key | 取得したAPIキー
Model | gemini-2.0-flash（推奨）

3. Test Connection で接続確認

`注意: Gemini APIには無料枠がありますが、大量に使うと課金が発生する場合があります。テスト利用であれば無料枠内で十分です。`


***

## OpenAI
GPT-4o等のOpenAIモデルを使用します。従量課金です。

### 手順
1. [OpenAI Platform](https://platform.openai.com/) でAPIキーを取得
2. Cyan Nookの 上部設定アイコン > LLM を開き、以下を設定:

設定項目 | 値
-- | --
API Type | OpenAI
Endpoint | https://api.openai.com/v1/chat/completions（自動入力）
API Key | 取得したAPIキー
Model | gpt-4o-mini（推奨）

3. Test Connection で接続確認

`Vision機能を使用する場合は、マルチモーダル対応モデル（gpt-4o 等）を選択してください。`


***

## Claude（Anthropic）
Anthropic APIを使用します。従量課金です。

### 手順
1. [Anthropic Console](https://console.anthropic.com/) でAPIキーを取得
2. Cyan Nookの 上部設定アイコン > LLM を開き、以下を設定:

設定項目 | 値
-- | --
API Type | Claude
Endpoint | https://api.anthropic.com/v1/messages（自動入力）
API Key | 取得したAPIキー
Model | claude-sonnet-4-6（推奨）

3. Test Connection で接続確認


***

## Dify（上級者向け）
[Dify](https://dify.ai/) を使ってプロンプトやワークフローを自由にカスタマイズする方法です。
セルフホストまたはDify Cloudで動作します。会話履歴・プロンプトはDify側で管理されます。

### 手順
1. Difyでチャットボットアプリを作成
2. アプリの「変数」に以下の入力変数を追加（Cyan Nookが自動送信します）:

変数名 | Dify型 | 推奨最大長 | 内容
-- | -- | -- | --
current_datetime | テキスト入力 | 256 | 現在日時（例: 2026-03-20 15:30 (Thu)）
current_pose | テキスト入力 | 256 | キャラクターの現在のアクション
current_emotion | テキスト入力 | 256 | 現在の感情
available_furniture | 段落 | 2048 | 利用可能な家具リスト
available_room_targets | 段落 | 2048 | 利用可能な部屋ターゲットリスト
spatial_context | 段落 | 2048 | 空間コンテキスト（JSON）
bored | テキスト入力 | 256 | 退屈度（0〜100の整数）
visible_objects | 段落 | 2048 | キャラクターの視界内オブジェクト（Vision有効時）

3. Difyアプリの「公開」からAPIキーを取得
4. Cyan Nookの 上部設定アイコン > LLM を開き、以下を設定:

設定項目 | 値
-- | --
API Type | Dify
Endpoint | http://<Difyサーバー>/v1（例: http://localhost/v1）
API Key | DifyアプリのAPIキー

5. Test Connection で接続確認

`注意: Difyモードではシステムプロンプトと会話履歴はDify側で管理されます。Cyan Nookの設定パネルで入力したプロンプトは使用されません。`
`Vision（画像送信）を使用する場合は、Difyアプリの「機能」でビジョンを有効にしてください。`


***

## WebLLM（ブラウザ内AI）
セットアップ不要で試せるモードです。ブラウザ内でAIモデルをダウンロード・実行します。

項目 | 内容
-- | --
モデル | Qwen3-1.7B
性能 | 低（動作確認用）
初回起動時 | モデルダウンロード（約1GB）が発生

`注意: WebLLMはあくまで動作確認用です。キャラクターの応答品質や行動の正確さは、ローカルLLMやクラウドAPIに比べて大幅に劣ります。`