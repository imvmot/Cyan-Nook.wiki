# LLM設定パネル（LLM Settings）

<img width="214" height="306" alt="LLM設定" src="https://github.com/user-attachments/assets/c93da606-aa05-45c9-be54-63f21222edcc" />

***


## API Config

パラメータ | 説明
-- | --
API Type | 使用するAIサービスの選択。Ollama / LM Studio / OpenAI / Claude / Gemini / Dify / WebLLM に対応。詳細は[AIプロバイダー設定](https://github.com/imvmot/Cyan-Nook/wiki/AI%E3%83%97%E3%83%AD%E3%83%90%E3%82%A4%E3%83%80%E3%83%BC%E8%A8%AD%E5%AE%9A)を参照
Endpoint | APIのエンドポイントURL（例: http://localhost:11434/api）
API Key | APIキー（Dify / OpenAI / Claude / Gemini で使用）
Model Name | 使用するモデル名（例: qwen3:4b, gemini-2.5-flash-lite）

### Generation Parameters

Dify選択時はこのセクションは非表示（Dify側で管理するため）。

パラメータ | 説明
-- | --
Temperature | 応答のランダム性。高いほど多様な応答（0.0〜2.0）
Top P | 累積確率によるトークン選択の閾値（0.0〜1.0）
Top K | 上位K個のトークンからサンプリング
Num Predict | 最大応答トークン数
Num Ctx | コンテキスト長（トークン数）
Repeat Penalty | 繰り返しペナルティ。高いほど同じ表現の繰り返しを抑制
Think | Thinkingモード。モデルが思考過程を出力する（対応モデルのみ）(Qwen3.5は効果無し)

### Conversation

パラメータ | 説明
-- | --
Max History | 会話履歴の最大保持数。多いほどコンテキストを維持するがトークン消費が増える

### Vision

パラメータ | 説明
-- | --
Use Vision | ON: LLMリクエスト時にキャラクターカメラの画像を添付する（マルチモーダル対応モデルが必要）
Camera Preview | キャラクターカメラのプレビュー表示ON/OFF
WebCam | ON: PCのWebカメラ映像を室内モニターに表示する
Screen Capture | ON: 画面キャプチャ映像を室内モニターに表示する


***

## IdleChat（自律発話）

パラメータ | 説明
-- | --
IdleChat | ON: キャラクターがアイドル状態のとき自動的にLLMへリクエストを送信する
Cooldown | 自律リクエストの最小間隔（秒）
Message | 自律リクエスト時にLLMに送信するメッセージ

***


## Cron Scheduler

StreamingAssets/cron　フォルダ内のjsonを使用する。詳細は[Cron Scheduler](https://github.com/imvmot/Cyan-Nook/wiki/Cron-Scheduler)を参照。

パラメータ | 説明
-- | --
Cron Scheduler | ON: Cronジョブによる定期LLMリクエストを有効化
Reload | Cronジョブ設定の再読み込みボタン
Auto Reload Interval | Cronジョブの自動リロード間隔（分）。0で無効

***

## Sleep Chat

睡眠ステートに入った瞬間＋睡眠ステート中の定期リクエスト

パラメータ | 説明
-- | --
Default Sleep Duration | LLMが睡眠時間を指定しなかった場合のデフォルト値（分）
Min Sleep Duration | 最小睡眠時間（分）。LLMの指定がこれより短い場合はこの値に補正
Max Sleep Duration | 最大睡眠時間（分）。LLMの指定がこれより長い場合はこの値に補正
Dream Interval | 睡眠中に夢メッセージを表示する間隔（分）
Dream Prompt | 睡眠中にLLMへ送信する夢メッセージのプロンプト
Wake Up Message | 起床時にLLMへ送信するシステムメッセージ

***

## Outing Message

外出ステートに入った瞬間＋外出ステート中の定期リクエスト

パラメータ | 説明
-- | --
Outing Interval | 外出中にメッセージを表示する間隔（分）
Outing Prompt | 外出中にLLMへ送信するプロンプト
Entry Prompt | 入室時にLLMへ送信するプロンプト

***


## Buttons

ボタン | 説明
-- | --
Save | 現在の設定をブラウザのローカルストレージに保存
Test Connection | 設定したエンドポイントへの接続テスト

