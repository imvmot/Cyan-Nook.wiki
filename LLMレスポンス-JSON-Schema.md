# LLMレスポンス JSON Schema

## 概要

Cyan Nookはキャラクターの感情・行動・発言をすべて1つのJSONオブジェクトで制御します。DifyのようにJSON Schema出力を制御できる環境では、以下のスキーマに従ってLLMの出力を設定してください。

### スキーマ
```
{
  "emotion": {
    "happy": 0.0,
    "relaxed": 0.0,
    "angry": 0.0,
    "sad": 0.0,
    "surprised": 0.0
  },
  "reaction": "",
  "action": "",
  "target": {
    "type": "",
    "clock": 12,
    "distance": "mid",
    "height": "mid"
  },
  "emote": "",
  "sleep_duration": 0,
  "message": ""
}
```

***

## フィールド詳細

### emotion(表情)

VRM Expressionの各感情値。省略時はすべて0（無表情）

フィールド | 型 | 範囲 | 説明
-- | -- | -- | --
happy | float | 0.0〜1.0 | 喜び
relaxed | float | 0.0〜1.0 | リラックス・穏やか
angry | float | 0.0〜1.0 | 怒り
sad | float | 0.0〜1.0 | 悲しみ
surprised | float | 0.0〜1.0 | 驚き

値が高い上位2感情がブレンドされてキャラクターの表情に反映されます。

### reaction（即座リアクション）

型 | 省略 | 説明
-- | -- | --
string | 可 | 短い相槌（「えっ」「うん」など）。ストリーミング中にmessageより先に即座表示・読み上げされる

### action（行動指示）

値 | 説明
-- | --
move | 移動する（移動先はtarget.typeで決定）
interact_sit | 椅子に座る
interact_sleep | ベッドで眠る
interact_exit | 部屋から外出する
ignore | 何もしない（発言のみ）

省略・空欄時のデフォルトは**move**です。

### target（移動先・視線ターゲット）

フィールド | 型 | 説明
-- | -- | --
type | string | ターゲット種別（下記参照）
clock | int | 方向（1〜12、時計方向。12=正面）。dynamic時のみ有効
distance | string | 距離: near / mid / far。dynamic時のみ有効
height | string | 高さ: high / mid / low。dynamic時のみ有効

#### target.type の値

値 | 説明
-- | --
talk | ユーザー（talk位置）に向かう。action:moveと組み合わせるとTalk状態に遷移
interact_sit | 座れる家具に向かう
interact_sleep | 寝られる家具に向かう
interact_exit | 出口に向かう
dynamic | clock/distance/heightで指定した任意の方向・位置を見る
{room_target_name} | シーン内に配置された名前付きターゲット（例: mirror, window）


### emote(感情モーション)

値 | 説明
-- | --
Neutral | モーションなし
happy01 | 喜びモーション
relaxed01 | リラックスモーション
angry01 | 怒りモーション
sad01 | 悲しみモーション
surprised01 | 驚きモーション

### sleep_duration（睡眠時間）

型 | 説明
-- | --
int | 睡眠時間（分）。action: interact_sleep の時のみ有効。0または省略でデフォルト値を使用

### message（メイン本文）

型 | 省略 | 説明
-- | -- | --
string | 可 | キャラクターの発言本文。ストリーミング表示される。JSONの最後のフィールドに配置推奨


***

## 推奨フィールド順序

`emotion → reaction → action → target → emote → sleep_duration → message`

`reaction `はストリーミング中に先行表示されるため前方に、`message` はストリーミング表示されるため最後に配置してください。JSONの仕様上フィールド順序は任意ですが、ストリーミングパーサーの応答性に影響します。


***

## action × target.type の組み合わせ

action | target.type | 動作
-- | -- | --
move | talk | ユーザーの前まで移動 → Talk状態に遷移
move | dynamic | 指定方向・距離へ移動
move | {name} | 名前付きターゲットへ移動
interact_sit | (任意) | 最寄りの空き椅子に座る。target.typeは視線方向に使用
interact_sleep | (任意) | ベッドで眠る。sleep_durationで時間指定
interact_exit | (任意) | ドアから外出する
ignore | (任意) | 移動なし。target.typeは視線方向にのみ使用

***

## レスポンス例
```
// ユーザーに近づいて嬉しそうに話す
{
  "emotion": {"happy": 0.8, "relaxed": 0.3, "angry": 0.0, "sad": 0.0, "surprised": 0.0},
  "reaction": "うん！",
  "action": "move",
  "target": {"type": "talk"},
  "emote": "happy01",
  "message": "それすごくいいね、もっと聞かせて！"
}
```
```
// 何もせず相槌だけ打つ
{
  "emotion": {"happy": 0.2, "relaxed": 0.5, "angry": 0.0, "sad": 0.0, "surprised": 0.0},
  "action": "ignore",
  "target": {"type": "talk"},
  "emote": "Neutral",
  "message": "なるほどね"
}
```
```
// 眠くなって寝る（60分間）
{
  "emotion": {"happy": 0.0, "relaxed": 0.8, "angry": 0.0, "sad": 0.0, "surprised": 0.0},
  "reaction": "ふぁ…",
  "action": "interact_sleep",
  "target": {"type": "interact_sleep"},
  "emote": "relaxed01",
  "sleep_duration": 60,
  "message": "ちょっと眠くなってきた…少し休むね"
}
```
