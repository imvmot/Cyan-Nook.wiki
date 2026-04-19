# 概要
Cyan Nookに同梱の `build/server.ps1`（Windows）および `build/server.js`（Mac/Linux）には、Claude/OpenAI APIへのCORSプロキシが含まれています。  
これらのサーバーを使わず、自前でリバースプロキシ（nginx, Caddy, Cloudflare Workers, 自作サーバー等）を経由させたい人向けの補足情報です。

## なぜプロキシが必要か

- **Gemini**: ブラウザからの直接アクセスをCORSで許可しているため、WebGLからそのまま接続可能
- **Claude (Anthropic) / ChatGPT(OpenAI)**: ブラウザからの直接アクセスをCORSで拒否しているため、同一オリジンのサーバー経由にする必要あり

## Unity側の仕組み

Cyan Nook（WebGLビルド）は `Application.absoluteURL` が `http://localhost` で始まる場合のみ、  
Claude/OpenAIのリクエストURLを `http://<同一オリジン>/proxy/<URLエンコード済みのターゲットURL>` に自動変換します（LLMClient.GetCorsProxyUrl()）。

そのため自前サーバーでも、`localhost` からCyan Nookを配信し、かつ `/proxy/<encoded-target>` パスでリバースプロキシを実装すれば、Unity側の設定変更は不要です。

非localhost（自ドメイン等）から配信したい場合は、Unity側のコード改修が別途必要になります。

## プロキシが満たすべき仕様

### エンドポイント

`{METHOD} /proxy/<URLエンコードされた宛先URL>
例: POST /proxy/https%3A%2F%2Fapi.anthropic.com%2Fv1%2Fmessages`

宛先URLのパスは `decodeURIComponent` 相当で復元してください。多くのHTTPサーバーは `//` を `/` に正規化するため、  
正規化前の生URLから `/proxy/` 以降を切り出すのが安全です。

### 転送するリクエストヘッダー（ホワイトリスト）
```
Content-Type
Authorization
x-api-key
anthropic-version
x-goog-api-key
```

それ以外のブラウザ送信ヘッダー（Origin, Referer, Cookie等）は転送不要です。

### レスポンスに付与するCORSヘッダー
```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
Access-Control-Allow-Headers: Content-Type, Authorization, x-api-key, anthropic-version, x-goog-api-key
Access-Control-Max-Age: 86400`
```
OPTIONSプリフライトには上記CORSヘッダー付きで `204 No Content` を返してください。

### ストリーミング（SSE）中継

Claude/OpenAIのストリーミング応答は `text/event-stream` です。  
**上流の応答を受け取り切ってからクライアントに返すと、Cyan Nook側のストリーミング表示が機能しません**。  
上流 `response body` を読みながら逐次クライアントへ流し込む実装（`pipe`、chunked transfer encoding）が必須です。

- nginx: `proxy_buffering off;` を設定
- Caddy: `reverse_proxy` がデフォルトでストリーミング対応
- 自作: Node.jsなら `upstreamRes.pipe(clientRes)` で足りる

## 参考実装

- PowerShell版（Windows同梱）: build/server.ps1
- Node.js版（Mac/Linux同梱、組み込みモジュールのみで約180行）: build/server.js

両実装とも静的ファイル配信と `/proxy/` リバースプロキシを1ファイルで提供しています。  
自作時のリファレンスとしてご利用ください。

## nginx設定例（参考）
**※以下の情報はClaudeによる提案ですが未検証です。**
```
location /proxy/ {
    # /proxy/ 以降を取り出して宛先URLにする処理はLuaやJS moduleが必要
    # シンプルにホスト別にlocationを分けるほうが楽
}
```

# ホスト別に分けるパターン
```
location /claude/ {
    proxy_pass https://api.anthropic.com/;
    proxy_buffering off;
    proxy_http_version 1.1;

    add_header Access-Control-Allow-Origin *;
    add_header Access-Control-Allow-Headers "Content-Type, Authorization, x-api-key, anthropic-version";
    if ($request_method = OPTIONS) { return 204; }
}
```

※ ホスト別に分割する場合は、Unity側の `LLMClient.GetCorsProxyUrl()` または各Provider実装に手を加える必要があります。Cyan Nookの `/proxy/<encoded-url>` 仕様をそのまま使うほうが改修不要で楽です。

## 注意点

- **APIキーの取り扱い**: このプロキシ方式ではブラウザからサーバーへAPIキーがそのまま転送されます。公開サーバーにこのプロキシを置く場合は、認証・レート制限・APIキーのサーバー側注入などを追加してください。localhost限定で個人利用する前提の設計です。
- **OpenAI gpt-4o以降**: リクエストJSONでは `max_tokens` ではなく `max_completion_tokens` を使います（Cyan Nook本体では対応済み）。
- **Anthropic `anthropic-version`**: 必須ヘッダーです。転送漏れに注意してください。

