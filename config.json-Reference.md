このページでは, `config.json`の設定値について詳細しています.  
インストール直後は `sample.config.json`をベースに作成すると便利です.

## 注意
- 間違ったJSONフォーマット(例えば 項目末尾のカンマ)ではPyChronerを実行できません. 必ず正しい文法で`config.json`を記述してください.

## 設定値一覧
デフォルト値は, その設定が与えられなかったときに代用される値です. `null`が設定値の場合でもデフォルト値が代用されることがあります.

### 全体
設定名|型|デフォルト値|必須?|説明
-----|----|----------|----|---------
**services**|_Services_|_{"twitter": {}, "discord": {}}_|-|プラグインが使用するサービスアカウント
**database**|_Database_|_{"mongodb": {}}_|-|プラグインが接続するデータベース
**webui**|_WebUI_|_{"enabled": true, "host": "127.0.0.1", "port": 5000}_|-|PyChronerがホストするWebUI
**secret**|_Secret_|_{}_|-|プラグインが使用する鍵情報
**logging**|_Logging_|_{"level": "error", "slack": {"enabled": false}}_|-|PyChronerが初期化するロガー

### _Services_ 型
設定名|型|デフォルト値|必須?|説明
-----|----|----------|----|---------
**twitter**|_ServiceTwitter_|_{}_|-|サービスアカウントのうちTwitterアカウントについて記述します
**discord**|_ServiceDiscord_|_{}_|-|サービスアカウントのうちDiscordアカウントについて記述します

### _ServiceTwitter_ 型
```json
{
  "applications": {
    "ExampleApp1": {
      "ck": "xxx",
      "cs": "yyy"
    },
    "ExampleApp2": {
      "ck": "XXX",
      "cs": "YYY"
    }
  },
  "accounts": {
    "ExampleBot1": {
      "application": "ExampleApp1",
      "at": "xxx",
      "ats": "yyy",
      "id": 100000000,
      "sn": "AwesomeBot001"
    },
    "ExampleBot2": {
      "application": "ExampleApp2",
      "at": "XXX",
      "ats": "YYY",
      "id": 200000000,
      "sn": "AwesomeBot002"
    }
  }
}
```

設定名|型|デフォルト値|必須?|説明
-----|----|----------|----|---------
**applications**|_ServiceTwitterApplications_|-|Yes|Twitterアカウントで使用しているConsumer Key&Secret情報を記述します. 例の通り複数個記述できます.
**accounts**|_ServiceTwitterAccounts_|-|Yes|Twitterアカウントを記述します. 例の通り複数個記述できます.