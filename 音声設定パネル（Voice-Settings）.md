# 音声設定パネル（Voice Settings）
<img width="214" height="306" alt="音声設定" src="https://github.com/user-attachments/assets/6d5c72bf-9a53-4919-9c09-5db886bb2fe6" />

## TTS（テキスト読み上げ）

パラメータ | 説明
-- | --
TTS Enabled | 音声読み上げ機能のON/OFF
TTS Engine | 読み上げエンジンの選択: Web Speech API または VOICEVOX


## Web Speech API 設定

ブラウザ内蔵の音声合成を使用します。セットアップ不要ですが、音声品質はブラウザとOSに依存します。


パラメータ | 範囲 | 説明
-- | -- | --
Voice | - | 使用するボイスの選択（ブラウザが提供するボイス一覧から選択）
Rate | 0.5〜3.0 | 話速。1.0が標準
Pitch | 0.0〜2.0 | 音声のピッチ。1.0が標準
Test | - | 選択中のボイスでテスト再生

## VOICEVOX 設定

外部アプリ [VOICEVOX](https://voicevox.hiroshiba.jp/) と連携して高品質な日本語音声合成を行います。事前にVOICEVOXの起動が必要です。

パラメータ | 範囲 | 説明
-- | -- | --
API URL | - | VOICEVOXのAPIエンドポイント（デフォルト: http://localhost:50021）
Test Connection | - | VOICEVOXへの接続テスト。成功するとSpeaker一覧が読み込まれる
Speaker | - | VOICEVOXのキャラクター・スタイルを選択するドロップダウン
Speed | 0.5〜2.0 | 話速。1.0が標準
Pitch | -0.15〜0.15 | 音高。0.0が標準
Intonation | 0.0〜2.0 | 抑揚の強さ。1.0が標準
Test Text | - | テスト再生用のテキスト入力欄
Test Play | - | 入力テキストでVOICEVOX音声をテスト再生

`クレジット表記について: VOICEVOXの音声を使用した動画・配信等を公開する場合、各キャラクターの利用規約に従ったクレジット表記が必要です。詳しくは [VOICEVOX公式サイト](https://voicevox.hiroshiba.jp/) をご確認ください。`

## 音声入力（Speech to Text）

ブラウザのWeb Speech APIを使用した音声認識入力です。Chrome推奨。

パラメータ | 説明
-- | --
Microphone | マイク入力のON/OFF
Echo Prevention | エコー防止。キャラクターの音声をマイクが拾うのを防ぐ。ヘッドセット使用時はOFFでよい
Language | 音声認識の言語選択
Silence Threshold | 無音検出から自動送信までの秒数。この時間無音が続くと認識結果を自動送信する

## Buttons

ボタン | 説明
-- | --
Save | 現在の音声設定をブラウザのローカルストレージに保存
Test Connection | 設定したVOICEVOXエンドポイントへの接続テスト

