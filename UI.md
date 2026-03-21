# UI
<img width="400" height="500" alt="cyan-nook_mainimage" src="https://github.com/user-attachments/assets/522cd3d0-d482-4b11-8446-c72f2c358b08" />

## A:チャットパネル
LLMへ送信するテキストを入力します。
音声入力ONの場合は、認識したテキストが自動入力されます。

### Json Mode
デバッグ設定パネルよりJsonモードへ切り替え可能です。
適切なJsonを入力することでアバターの操作をテストできます。

<img width="427" height="180" alt="jsonmode_input" src="https://github.com/user-attachments/assets/17744084-14c4-44f6-9b52-3cd79c205779" />

## B:LLMレスポンスパネル

LLMからの返答が表示されます。

## C:使用中の音声

### VOICEVOX使用時

VOICEVOXで使用中のキャラクター名が表示されます。

### WebSpeechAPI

WebSpeechと表示されます。

## D:マイクON/OFFショートカット

音声入力のON/OFF切り替えができます。
音声設定パネルにあるトグルUIと連動しています。

## E:設定アイコン

各種UIパネルを開きます。
閉じる場合は画面上のパネル以外の部分をクリックします。

### アバター設定パネル
<img width="128" height="128" alt="ButtonAvatar" src="https://github.com/user-attachments/assets/e70cadc8-9ae6-4a92-b0d9-0883b290733b" />

アバターの選択やプロンプト、Boredパラメータの調整を行います。

### LLM設定パネル
<img width="128" height="128" alt="ButtonLLM" src="https://github.com/user-attachments/assets/403fca35-c69d-415a-86e2-048cf8ac3070" />

使用するAIサービスのAPI設定やLLMの各種パラメータ設定、各種定期リクエストの設定を行います。

### 音声設定パネル
<img width="128" height="128" alt="ButtonAudio" src="https://github.com/user-attachments/assets/7bd75740-2863-4e99-b93e-69b0c7e093eb" />

Text to Speech(音声合成)設定、音声入力設定を行います。

### 未定パネル
<img width="128" height="128" alt="ButtonDebug" src="https://github.com/user-attachments/assets/39901c43-a079-42f4-aa69-857d13ecd2ac" />

現在(2026/03/21)未設定の設定パネルです。部屋変更設定が配置される予定です。

### デバッグ設定パネル
<img width="128" height="128" alt="ButtonSetting" src="https://github.com/user-attachments/assets/534f720d-9fac-4013-b6c8-08748b9204c0" />

各種デバッグ機能のON/OFF、設定のインポート/エクスポート、ライセンス表示を行います。

## F:UI表示/非表示
UI全体の表示/非表示を切り替えます

## G:ステート表示
現在のFPS、アバターのステート、使用中メモリ(ブラウザ参照)などの表示を行います。