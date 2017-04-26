## プラグインの仕様について

### 種類
プラグインの種類は6種類あります。適宜、使い分けてください。<br>
<br>
[1] リプライ プラグイン<br>
> リプライに対応します。

[2] タイムライン プラグイン<br>
> ツイートのうち、リプライではないものに対応します。

[3] イベント プラグイン<br>
> ストリーミングで受信するデータのうち、イベントであるものに対応します。

[4] その他ストリーミング プラグイン<br>
> ストリーミングで受信するデータのうち、ツイートでもイベントでもないものに対応します。

[5] 定期実行プラグイン<br>
> 上記3つのプラグインとは独立して動作します。任意の時間に対応します。

[6] スレッドプラグイン<br>
> 上記3つのプラグインとは独立して動作します。メインスレッドとは別スレッドで動作します。

以下、6つのプラグインを1~6の番号で略記します。

***

### オプション
|対応プラグイン|オプション名|説明|必須?|デフォルト値|
|:-----------:|:-----------:|:------------:|:-----------:|:------------:|
|すべて|TARGET|プラグインの種類を`str`型で指定します。これらの値は`TBFW.constant`にも格納されています。利用可能な値は`REPLY, TIMELINE, EVENT, REGULAR, THREAD`です。|Yes|-|
|1,2,3,4|PRIORITY|実行優先順位を`int`型で指定します。値が大きいほど先に実行されます。|No|0|
|1,2,3,4|ACCOUNT|紐つけるアカウントのインデックスを`int`型で指定します。`config.json`の`accounts`でのインデックスを指定します。|No|0|
|1,2,3,4,5|RATIO|実行する確率を`int`型で指定します。`N`ならば`1/N`の確率で実行されます。|No|1|
|5|HOUR|実行する"時"を`int`型で指定します。|No|-|
|5|MULTIPLE_HOUR|実行する"時"の約数を指定します。`N`ならば`N時``2N時`...に実行されます。|No|-|
|5|MINUTE|実行する"分"を`int`型で指定します。|No|-|
|5|MULTIPLE_MINUTE|実行する"分"の約数を指定します。`N`ならば`N分``2N分`...に実行されます。|No|-|

***

### do関数
すべてのプラグインで必要です。実際にプラグインが実行される際はこの関数がコールされます。<br>
また、1,2,3,4のプラグインでは第一引数に UserStreamから受信したJSONを`dict`型に変換したものを受け取ります。<br>

この`dict`型の中身のサンプルです。
```javascript
{
  "coordinates": null,
  "favorited": false, #あなたがお気に入りに登録済ならtrue
  "truncated": false,
  "created_at": "Wed Jun 06 20:07:10 +0000 2012", #ツイートの投稿時間(UTC)
  "id_str": "210462857140252672", #ツイートID（文字列)
  "entities": {
    "urls": [
      {
        "expanded_url": "https://dev.twitter.com/terms/display-guidelines", #展開済のURL
        "url": "https://t.co/Ed4omjYs", #短縮時のURL
        "indices": [
          76, #短縮URLはツイートで、どこから始まるかのインデックス (0開始)
          97 #どこで終わるか
        ],
        "display_url": "dev.twitter.com/terms/display-\u2026" #ツイートで見かけ上表示されるURL
      }
    ],
    "hashtags": [
      {
        "text": "Twitterbird", #ハッシュタグ
        "indices": [
          19, #ハッシュタグはツイートで、どこから始まるかのインデックス (0開始)
          31 #どこで終わるか
        ]
      }
    ],
    "user_mentions": [
 
    ]
  },
  "in_reply_to_user_id_str": null, #返信先のユーザーID(文字列)
  "contributors": [
    14927800
  ],
  "text": "Along with our new #Twitterbird, we've also updated our Display Guidelines: https://t.co/Ed4omjYs  ^JC", #ツイート本文
  "retweet_count": 66, #リツイートされ数
  "in_reply_to_status_id_str": null, #返信先のツイートID(文字列)
  "id": 210462857140252672, #ツイートID(整数)
  "geo": null,
  "retweeted": true, #あなたがリツイート済ならtrue
  "possibly_sensitive": false, #閲覧注意の設定を有効にしているならtrue
  "in_reply_to_user_id": null, 返信先のユーザーID(整数)
  "place": null,
  "user": {
    "profile_sidebar_fill_color": "DDEEF6", #ユーザーのプロフィールのサイドバーの基調色コード
    "profile_sidebar_border_color": "C0DEED", #ユーザーのプロフィールのサイドバーのボーダー色コード
    "profile_background_tile": false, #ユーザーのプロフィールが背景をタイル（繰り返し）していればtrue
    "name": "Twitter API", #Twitterの表示名
    "profile_image_url": "http://a0.twimg.com/profile_images/2284174872/7df3h38zabcvjylnyfe3_normal.png", #アイコンのURL
    "created_at": "Wed May 23 06:01:13 +0000 2007", #アカウント作成日時(UTC)
    "location": "San Francisco, CA", #プロフィールの位置情報
    "follow_request_sent": false, #あなたがフォローリクエストを送ったらtrue
    "profile_link_color": "0084B4", #プロフィールのリンク色コード
    "is_translator": false, #Twitter翻訳プロジェクトに参加しているならtrue
    "id_str": "6253282", #ユーザーID(文字列)
    "entities": {
      "url": {
        "urls": [
          {
            "expanded_url": null, #前述のとおりなのでスキップ
            "url": "http://dev.twitter.com",
            "indices": [
              0,
              22
            ]
          }
        ]
      },
      "description": {
        "urls": [
 
        ]
      }
    },
    "default_profile": true, #デフォルトのプロフィールならtrue
    "contributors_enabled": true,
    "favourites_count": 24, #お気に入り登録数
    "url": "http://dev.twitter.com", #プロフィールのURL
    "profile_image_url_https": "https://si0.twimg.com/profile_images/2284174872/7df3h38zabcvjylnyfe3_normal.png", #アイコンのURL(SSL)
    "utc_offset": -28800, #UTCとの時差(秒)
    "id": 6253282, #ユーザーID(整数)
    "profile_use_background_image": true, #ユーザーが背景画像を使っていればtrue
    "listed_count": 10774, #リストに登録されている数
    "profile_text_color": "333333", #ユーザーのプロフィールの文字色コード
    "lang": "en", #言語
    "followers_count": 1212963, #フォロワー数
    "protected": false, #鍵垢ならtrue
    "notifications": null,
    "profile_background_image_url_https": "https://si0.twimg.com/images/themes/theme1/bg.png", #背景画像のURL(SSL)
    "profile_background_color": "C0DEED", #ユーザーのプロフィールの背景色コード
    "verified": true, #公式アカウントならtrue
    "geo_enabled": true, #位置情報を有効にしているならtrue
    "time_zone": "Pacific Time (US & Canada)", #タイムゾーン
    "description": "The Real Twitter API. I tweet about API changes, service issues and happily answer questions about Twitter and our API. Don't get an answer? It's on my website.", #自己紹介欄
    "default_profile_image": false, #デフォルトのアイコンならtrue
    "profile_background_image_url": "http://a0.twimg.com/images/themes/theme1/bg.png", #背景画像のURL
    "statuses_count": 3333, #ツイート数
    "friends_count": 31, #フォロー数
    "following": true, #あなたがフォローしていればtrue
    "show_all_inline_media": false, #動画を自動再生していればtrue
    "screen_name": "twitterapi" #スクリーンネーム(@)
  },
  "in_reply_to_screen_name": null, #返信先のスクリーンネーム
  "source": "web", #送信元クライアント
  "in_reply_to_status_id": null #返信先のツイートID(整数)
}
```

スレッドプラグインは、他のプラグインとは独立して動作するため、実用上は関数内にwhileループを用いたり、try-exceptを使って例外処理を行ったりする必要があります。TBFWでは万が一、スレッドが不測の事態で終了しても再開する設計になっています。

***

### 各プラグインの例

#### リプライ プラグイン
```python
# coding=utf-8
from TBFW.constant import *
from TBFW.twitterapi import TwitterAPI

TARGET = Reply
ACCOUNT = 0

def do(stream):
	# 334が含まれるリプライのときの条件分岐
	if "334" in stream["text"]:
		# textは返信するツイート本文
		text = "@{0} なんでや、阪神関係ないやろ！".format(stream["user"]["screen_name"])
		api = TwitterAPI(accountId=ACCOUNT)
		api.update_status(text)
```

#### タイムライン プラグイン
```python
# coding=utf-8
from TBFW.constant import *
from TBFW.twitterapi import TwitterAPI

TARGET = Timeline
ACCOUNT = 0

def do(stream):
	# こころぴょんぴょんが含まれるリプライのときの条件分岐
	if "こころぴょんぴょん" in stream["text"]:
		# textは返信するツイート本文
		text = "@{0} こころぴょんぴょん待ち？✧ヾ(❀╹◡╹)ﾉﾞ考えるふりして(*≧o≦)b❤もうちょっと♡近づいちゃえ！☆♡ヾ(*'∀`*)ﾉ♡簡単には教えない(／≧∇)／＼(∇≦＼)／♪♡こんなに好きなことは✧:.ﾟ٩(๑>◡<๑)۶:.｡♡内緒なの～！((ヾ(๑ゝ･)ﾉ♡"
			.format(stream["user"]["screen_name"])
		api = TwitterAPI(accountId=ACCOUNT)
		api.update_status(text)
```

#### イベント プラグイン
```python
# coding=utf-8
import logging

from TBFW.constant import *

TARGET = Event
ACCOUNT = 0

logger = logging.getLogger(__name__)

def do(stream):
	# ふぁぼのイベントのときの条件分岐
	if stream["event"] == "favorite":
		# ターゲットが@AbeShinzoのときの条件分岐
		if stream["target"]["screen_name"] == "AbeShinzo":
			logger.info("{0}さんがふぁぼられました。".format(stream["target"]["screen_name"]))
```

#### その他ストリーミング プラグイン
```python
# coding=utf-8
import logging

from TBFW.constant import *

TARGET = Other
ACCOUNT = 0

logger = logging.getLogger(__name__)

def do(stream):
	# ツイ消しのときの条件分岐
	if "delete" in stream:
		logger.info("ツイートID: {0}が削除されました。".format(stream["delete"]["status_id"]))
```

#### 定期実行 プラグイン
```python
# -*- coding: utf-8 -*-
import subprocess

TARGET = Regular
# 4時00分に実行
HOUR = 4
MINUTE = 0
# 12時, 15時にも実行
MULTIPLE_HOUR = 12
# 0分, 15分, 30分, 45分にも実行
MULTIPLE_MINUTE = 15

def do():
	subprocess.getoutput("sudo reboot")
```

#### スレッド プラグイン
```python
# -*- coding: utf-8 -*-
import urllib.request
import time

TARGET = Thread

def do():
	while True:
		urllib.request.urlopen("https://www.google.co.jp")
		# 60秒毎にGoogleにアクセスします。
		time.sleep(60)
```