# BackendSupport

MetsChat において、Velocity では扱えない情報をバックエンドのサーバーから取得するための機能を  
バックエンドサポート (BackendSupport) といいます。  
以下にセットアップの手順を記載します。

## 1. プロキシ側のバックエンドサポートサーバーの設定

MetsChat は Velocity 向けに作られたプラグインであり、 Velocity 上で集中的な情報の取得や処理を行います。  
バックエンドサポートでは、バックエンドのサーバーからイベントを取得するためにTCPをベースにした、 BackendSupport Protocol での通信を行います。
Velocity 上での BackendSupport サーバーを設定します。  

### `config.toml`

```toml
[general]
[general.backend-support]
enabled = true
[general.backend-support.server]
port = 50005
secret = "default"
```

BackenSupport サーバーはデフォルトで有効になっており、最初にポートを必要に応じて変更します。  
secret はセキュリティ面で重要な要素となるため、UUIDなどを適切に割り当てることを推奨します。

## 2. バックエンドにクライアントを設置

[Crab55e/MetsChatBackendSupport](https://github.com/Crab55e/MetsChatBackendSupport) (未公開)  
を Velocity 下の各バックエンドサーバーに導入します。  
こちらのプラグインを設置することで、プラグインが Velocity の MetsChat へと様々な情報を送ることが出来るようになります。  

## 3. バックエンドサポートクライアントを設定
デフォルトでは以下のような設定になっています

### `config.yml`

```yaml
server_id: "main" # cant duplicate any servers in proxy
proxy-server:
    port: 50005
    host: "localhost"
    secret: "default"

translation_resource_language: "ja_jp"
```

手順 1 で設定したものと合うように、ポートとホストを設定します。  
`server_id` は内部で、イベントデータの送信元がどのサーバーであるかを識別するために使われます。  
`velocity.toml` の `[servers]`で指定したキーをそのまま設定することを推奨します。

`translation_resource_language` は死亡ログや実績解除時などの、各種メッセージを Discord などの表示部分で使用する際  
どのような言語を表示するか設定できます。
