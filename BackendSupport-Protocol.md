# BackendSupport Protocol
BackendSupport Protocol とは MetsChat(Velocity) の MetsChatBackendSupport(Paper) との通信の際守られるべき JSON の記述ルールです。  
MetsChat および BackendSupport は MetsChat が正常にバックエンドからのイベント情報を処理するために以下の規則を守って通信しなければなりません。

# サンプル
BackendSupport は 例として以下のような通信を TCP で MetsChatへ送信します。
```json