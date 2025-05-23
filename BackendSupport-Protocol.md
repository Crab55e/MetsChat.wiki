# BackendSupport Protocol

BackendSupport Protocol とは MetsChat(Velocity) の MetsChatBackendSupport(Paper) との通信の際守られるべき JSON の記述ルールです。  
MetsChat および BackendSupport( クライアントに導入された状態の MetsChatBackendSupport) は MetsChat が正常にバックエンドからのイベント情報を処理するために以下の規則を守って通信しなければなりません。

## サンプル

BackendSupport は 例として以下のような通信を TCP で MetsChat へ送信します。

```json
{
    "event": "plugin_enabled",
    "server_id": "main",
    "timestamp": "2025-05-23T08:41:20.428Z",
    "data": { "name": "MetsChatBackendSupport" },
    "json_component": ""
}
```

## 署名について

BackendSupport は MetsChat と共有された secret を使って、 `message` フィールドの値のシグネチャを生成します。  
生成したシグネチャは `signature` フィールドの値に文字列として代入します

message フィールドは、 MetsChat と BackendSupport の両方で、 Gson(toJson メソッド ) を使用して文字列化した物をシグネチャとして使用します。  
HMAC の生成には `HmacSHA256` をアルゴリズムとして使用します。

## `message` フィールドについて

`message` フィールドには以下の内容が含まれます

| 名前                                | 説明                             | 例                         |
| ----------------------------------- | -------------------------------- | -------------------------- |
| [`event`](#event)                   | イベント名                       | `plugin_enabled`           |
| [`server_id`](#server_id)           | バックエンドサーバーの ID        | `main`                     |
| [`timestamp`](#timestamp)      | メッセージ送信時のタイムスタンプ | `2025-05-21T08:37:37.084Z` |
| [`data`](#data)                     | イベントのデータ                 | `...`                      |
| [`json_component`](#json_component) | イベントのチャットメッセージ     | `""`                       |

### `event`

`event` は BackendSupport が MetsChat にメッセージを送信する際のイベント名です。  
イベント名の一覧は [こちら](#event-について) から参照できます。

### `server_id`

`server_id` は BackendSupport の `config.yml` で設定した文字列が適用されます。  
`server_id` はイベントデータがどのバックエンドサーバーから送信された物か識別するために使用されます。  
複数のサーバーで同じ ID を使用するべきではありません。  

### `timestamp`

`timestamp` は BackendSupport のメッセージ送信時の時刻です。  
ISO 8601 形式で表される文字列として送信されます。

### `data`

`data` にはイベント事にその内容や詳細情報が含まれます。  
`data` 内でイベントの処理に関する指定や制御を行ってはいけません。

### `json_component`

`json_component` はプレイヤー死亡時や実績解除時など、イベントにメッセージが含まれる場合。  
そのメッセージをJSONコンポーネントとして返します。  
イベントにメッセージが含まれない場合空の文字列 (`""`) が代入されます。

## `event` について

### イベント一覧と発火条件

| イベントID                      | 発火条件                                               |
| ------------------------------- | ------------------------------------------------------ |
| `plugin_enabled`                | MetsChatBackendSupport プラグインの有効化時            |
| `plugin_disabled`               | MetsChatBackendSupport プラグインの無効化時            |
| `player_death_event`            | バックエンドサーバー内で、プレイヤーが死亡した時       |
| `player_advancement_done_event` | バックエンドサーバー内で、プレイヤーが実績を解除した時 |
