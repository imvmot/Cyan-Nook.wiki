# デバッグ設定パネル（Debug Settings）
<img width="214" height="305" alt="デバッグ設定" src="https://github.com/user-attachments/assets/9fe078c0-412b-45d8-a58a-d96038ea6a69" />

## デバッグ関連

パラメータ | 説明
-- | --
Debug Key | デバッグ用キーボード操作のON/OFF。有効にするとキー入力でキャラクターを直接制御できる
JSON Mode | ON: チャット入力欄がJSON直接入力モードに切り替わる。LLMを介さずにキャラクターへ直接JSONコマンドを送信できる
Raw Text | ON: LLMからの生レスポンス（JSON）を画面左側にリアルタイム表示する。プロンプト調整時のデバッグに有用
Timeline Debug | ON: 再生中のTimelineの詳細情報（再生位置、ループ状態等）をパネル表示する
Status Overlay | ON: 画面上部にFPS、キャラクターステート、再生中タイムライン名、ヒープメモリ使用量を常時表示する


## Settings Import/Export

ボタン | 説明
-- | --
Export | 現在の全設定（LLM、音声、アバター等）をJSONファイルとしてダウンロード
Import | JSONファイルから設定を読み込み・復元

## License

ボタン | 説明
-- | --
License | ライセンス情報パネルを表示。使用しているサードパーティライブラリ・アセットのライセンス一覧を確認できる

