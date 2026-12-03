# AzisabaAchievements

AzisabaAchievements(略称: AA)はアジ鯖の一部サーバーで使用されている、カスタム実績の作成が可能なプラグインです。(バニラの実績、進捗システムは使いません)

[AzisabaNetwork/AzisabaAchievements (GitHub)](https://github.com/AzisabaNetwork/AzisabaAchievements)

!!! note
    このページはバージョン **2.1.0** 時点の内容です。2.0.0で進行度の仕組みが「実績ごとの進行度」から「共有できるステータス(stat)」に変わったため、1.x系とはコマンドやAPIが大きく異なります。

## 構成

- **Velocity(プロキシ)**: データベース(MariaDB)を管理します。ステータスの作成、期間の設定、実績の設定、報酬の設定などの管理系コマンドはここ(`/vachievements`)で実行します。
- **Spigot(各サーバー)**: 実績メニューの表示、ステータスの更新、報酬コマンドの実行を担当します。コマンドは`/achievements`(`/azisabaachievements`)です。

VelocityとSpigotはRedis経由で通信します。プロトコルが変わるバージョンアップ(2.0.0、2.1.0など)の際は、**Velocityと全てのSpigotサーバーを同時に更新**してください。

## 用語集

### キー (Key)

`名前空間:パス`の形式から成る文字列です。実績とステータスの両方がキーで識別されます。

「名前空間」には小文字英数字と`._-`の文字が使用できます。

「パス」には「名前空間」で使える文字と区切りを表すスラッシュが使用できます。

!!! note
    アジ鯖では実績の「名前空間」には`azisaba`を使用しています。期間限定イベント用のステータスには`event`などを使うこともできます(例: `event:xmas2026/kills`)。

### ステータス (Stat)

![](https://messageviewer.azisaba.net/attachments/u51bb8850a13b6c6a58c5c547a0b1fe93ae/javaw_sZFuiAKBUH.png)

プレイヤーごとにネットワーク全体で共有される値です(例: キル数、最速クリアタイム)。あらかじめ種類(タイプ)を指定して作成しておく必要があります。

実績は「1つのステータス」と「しきい値(threshold)」を参照し、ステータスの値が条件を満たすと解除されます。**複数の実績が同じステータスを共有できる**ので、例えば`azisaba:life/kills`というステータスを1つ作り、しきい値が10・100・1000の実績を3つ作る、といった使い方ができます。

| タイプ | 意味 | 実績の解除条件 |
| --- | --- | --- |
| `COUNTER` | 加算されていく回数 | 値 >= しきい値 |
| `MAX` | 最高記録(大きいほど良い) | 値 >= しきい値 |
| `MIN` | 最高記録(小さいほど良い、タイムなど) | 記録があり、かつ 値 <= しきい値 |
| `FLAG` | オン/オフ | 値がオン(しきい値は無視) |

ステータスに対する操作は次の4種類です。

| 操作 | 対応タイプ | 内容 |
| --- | --- | --- |
| `add` | `COUNTER`のみ | 値を加算する |
| `record` | `MAX` / `MIN` / `FLAG` | `MAX`/`MIN`はより良い記録のときだけ更新、`FLAG`はオンにする |
| `set` | すべて | 無条件で値を上書きする |
| `reset` | すべて | 記録を削除する(未記録の状態に戻す) |

!!! note
    解除済みの実績は永続的に保存され、あとからステータスの値をリセットしたり、しきい値を上げたりしても解除状態は残ります。
    逆にしきい値を下げたりステータスを変更したりした場合、条件を満たすようになったプレイヤーは次回の同期時(ステータス更新、参加時、メニューを開いた時)に解除されます。

ステータスを持たない実績も作成できます。その場合はコマンドやAPIで直接解除する必要があります。

### 実績ポイント (Point)

![](https://messageviewer.azisaba.net/attachments/u5d0551c733878b0245306658d482170012/javaw_oW3BcqIuVN.png)

実績プラグイン本体では使い道がありませんが、実績ポイントという概念があります。解除した実績のポイントは合計されて実績メニューの自分の頭やカテゴリにカーソルを当てた際に表示されます。

### 言語キー

一部のコマンドには言語キーという引数が必要になる場合があります。

| 言語 | 言語キー |
| --- | -------- |
| 英語 | en |
| 日本語 | ja |

!!! todo
    英語と日本語以外の言語も追加

### カテゴリ

![](https://messageviewer.azisaba.net/attachments/u781606a90067f7c3db8a272c5267b8e847/javaw_dkAdhuFLOi.png)

実績の種類の一つとしてカテゴリがあり、カテゴリの中に複数の実績をまとめることができます。

カテゴリはコマンド(`/vachievements achievement <キー> flags add category`)で手動で設定する必要があり、カテゴリ自体は実績の達成度には含まれません。

### フラグ

`/vachievements achievement <キー> flags add|remove <フラグ>`で設定します。`/vachievements achievement <キー> flags info`で現在のフラグを確認できます。

| フラグ | 内容 |
| --- | --- |
| `category` | カテゴリとして扱う |
| `unobtainable` | 解除不可能な実績にする(合計ポイントの母数に含まれず、メニューの「古い実績」に表示される) |

!!! warning
    2.0.x以前の`seasonal`フラグは2.1.0で廃止されました。シーズン・期間限定の実績はステータスの期間(後述の「期間限定の実績(イベント)」)で設定してください。

### 非表示設定

`/vachievements achievement <キー> set hidden <設定>`で、実績メニューでの表示条件を変更できます。

| 設定 | 内容 |
| --- | --- |
| `never` | 常に表示(デフォルト) |
| `unless_progress` | ステータスに一度でも進捗があるまで非表示 |
| `unless_unlocked` | 解除するまで非表示 |
| `always` | 常に非表示(解除しても通知されない) |

## 実績の作成

### 実績のID(キー)を考える

まず実績を作ったり編集したりするにはそれを識別するための名前(以下[キー](#key))が必要になります。

キーの先頭につける文字はサーバーによって異なります。実績メニューの各ボタンは、`gui.yml`で設定されたカテゴリ名を使って`azisaba:<カテゴリ>/`から始まる実績を表示します。

| サーバー | 接頭辞 |
| --- | --- |
| 全般 | `azisaba:general/` |
| Life | `azisaba:life/` |
| Leon Gun War | `azisaba:lgw/` |
| Frontier | `azisaba:frontier/` |
| DIVERSE | `azisaba:diverse/` |
| Sclat | `azisaba:sclat/` |
| アジどうくつ | `azisaba:azicave/` |
| Kizmet | `azisaba:kizmet/` |
| ばにらいふ！ | `azisaba:vanilife/` |
| Despawn | `azisaba:despawn/` |

名前はなんでもいいですが、カテゴリ分けをするのが望ましいです。

たとえばLifeサーバーのPvEのコンテンツの一つであるFFをターゲットにする場合、カテゴリのキーは`azisaba:life/pve/ff`となり、その下にある実績のキーは例えば`azisaba:life/pve/ff/foo`となります。

### ステータスを作る

進行度で解除される実績を作る場合は、先にステータスを作成します。既に使いたいステータスがある場合は作成不要です(`/vachievements stat list`で一覧を確認できます)。

```text
/vachievements stat create <ステータスのキー> <COUNTER|MAX|MIN|FLAG>
```

### 実績を作る

```text
/achievements create <キー> <実績ポイント> [<ステータスのキー> [しきい値]]
```

- ステータスを指定しない場合、直接解除(コマンド・API)でしか解除できない実績になります。
- しきい値を省略した場合は`1`になります。
- 存在しないステータスを指定すると作成に失敗します。

作成後にステータスやしきい値を変更する場合はVelocityで次のコマンドを使います。

```text
/vachievements achievement <キー> set stat <ステータスのキー> [しきい値]
/vachievements achievement <キー> set stat none
```

実績の設定は`/vachievements achievement <キー> info`で確認できます。

例: Lifeのキル数で解除される実績を3つ作る

```text
/vachievements stat create azisaba:life/kills COUNTER
/achievements create azisaba:life/pvp/kills_10 5 azisaba:life/kills 10
/achievements create azisaba:life/pvp/kills_100 10 azisaba:life/kills 100
/achievements create azisaba:life/pvp/kills_1000 30 azisaba:life/kills 1000
```

### カテゴリを作る

1. `/achievements create <キー> 0`を実行して実績データを作成(この地点ではまだ「実績」として扱われています)
2. `/vachievements achievement <キー> flags add category`を実行してカテゴリとして設定する(コマンドの先端の`v`に注意)

### 名前と説明を追加

`/achievements addTranslation <キー> <言語キー> "<名前>" "<説明>"`で実績もしくはカテゴリに言語別の名前・説明を追加できます。

名前と説明はダブルクォートで囲むことでスペースを含んだ文字列を使うことができます。

## 進行度を上昇させる

デフォルトでは実績には進行度を上昇させるトリガーがないので、コマンドもしくはAPIで自分自身で実装する必要があります。

コマンドでは次のようにステータスを更新します。ステータスを更新すると、そのステータスを参照している実績がまとめて判定されます。

```text
/achievements stat <add|record|set|reset> <プレイヤー> <ステータスのキー> [値]
```

例:

```text
# キル数を1増やす
/achievements stat add Dinnerbone azisaba:life/kills 1
# クリアタイム(ミリ秒)を記録する(MINなので、より短い場合だけ更新される)
/achievements stat record Dinnerbone azisaba:life/pve/ff/clear_time 183000
# フラグをオンにする
/achievements stat record Dinnerbone azisaba:general/joined_discord 1
# 記録を削除する
/achievements stat reset Dinnerbone azisaba:life/kills
```

ステータスを使わずに、実績を直接解除・剥奪することもできます。

```text
/achievements unlock <プレイヤー> <実績のキー>
/vachievements player <プレイヤー> unlock <実績のキー>
/vachievements player <プレイヤー> revoke <実績のキー>
```

プレイヤーのステータスと解除済み実績は`/vachievements player <プレイヤー> info`で確認できます。

## 期間限定の実績(イベント)

ステータスに期間を設定すると、そのステータスを参照する実績は期間限定の実績になります。

```text
/vachievements stat period <ステータスのキー> set <開始|-> <終了|->
/vachievements stat period <ステータスのキー> clear
```

例: クリスマスイベント

```text
/vachievements stat create event:xmas2026/kills COUNTER
/vachievements stat period event:xmas2026/kills set 2026-12-24T18:00 2026-12-26
/achievements create azisaba:event/xmas2026_kills_100 10 event:xmas2026/kills 100
```

- 開始は「その時刻を含む」、終了は「その時刻を含まない」です。`-`を指定するとその側は無制限になります。
- オフセットのない日時はVelocityの設定`timezone`(デフォルト`Asia/Tokyo`)で解釈されます。`2026-12-24`はその日の0時を意味し、`2026-12-24T18:00+09:00`のようなオフセット付きの指定も可能です。
- 期間外はステータスの更新が失敗し、そのステータスから実績が解除されることもありません。期間中に解除された実績と保存された値は期間終了後も残ります。
- 実績メニューでの表示:
    - 開始前: 非表示(直接解除済みのものを除く)
    - 期間中: 説明欄に終了日時と残り時間が表示される
    - 終了後: 未解除のものは「終了」として表示される
    - 期間外の実績は、解除していない限り合計ポイントの母数に含まれません。表示に使うタイムゾーンはSpigotの設定`timezone`で変更できます。
- 1つのステータスに設定できる期間は1つだけです。毎年開催するようなイベントでは、開催ごとに新しいステータスを作成してください(例: `event:xmas2027/kills`)。
- 期間が始まったステータスは、各プレイヤーの次回の同期時(ステータス更新、参加時、メニューを開いた時)に判定されます。

## 実績報酬

実績を解除したときに、コンソールからコマンドを実行させることができます。報酬はデータベースに保存され、プレイヤーがオンラインのSpigotサーバーで実行されます。

各Spigotサーバーの`config.yml`で、論理的なサーバーIDを設定してください(同じシリーズで報酬を共有するサーバーは同じIDにします)。

```yaml
rewards:
  server-id: server-a
```

報酬はVelocityで設定します。

```text
/vachievements achievement <キー> reward add <対象> <コマンド...>
/vachievements achievement <キー> reward list
/vachievements achievement <キー> reward remove <報酬ID>
/vachievements achievement <キー> reward set-enabled <報酬ID> <true|false>
/vachievements achievement <キー> reward set-targets <報酬ID> <対象>
```

- `<対象>`には`@origin`(実績を解除したサーバー)か、カンマ区切りのサーバーID(例: `server-a,server-b`)を指定します。
- `/vachievements player ... unlock`のようにVelocityから直接解除した場合、解除元のサーバーがないため`@origin`の報酬は実行されません。
- コマンド内では`{player}`、`{uuid}`、`{achievement}`、`{server}`のプレースホルダーが使えます。
- 報酬の実行は「最大1回」です。コマンドを実行する前にデータベース上で受け取り済みにするため、実行に失敗しても自動では再実行されません。

報酬の配送状況の確認・再配送:

```text
/vachievements reward delivery list <プレイヤー>
/vachievements reward delivery requeue <配送ID>
```

## 実績を削除する

間違って作成したなどの理由で実績を削除したいときは`/vachievements achievement <キー> delete`で実績データの削除が可能です。解除データ・翻訳・報酬も一緒に削除されます。

ステータスは`/vachievements stat delete <キー>`で削除できますが、そのステータスを参照している実績がある間は削除できません。

## 実績メニュー

`/achievements`を引数なしで実行すると実績メニューが開きます。

メインメニューのレイアウトは各Spigotサーバーの`plugins/AzisabaAchievements/gui.yml`で設定でき、`/achievements reloadgui`で再読み込みできます。

- `type: category`: キーが`azisaba:<category>/`で始まる実績を表示するボタン
- `type: legacy`: `unobtainable`フラグ付きの実績を表示するボタン

!!! warning
    2.0.x以前の`type: seasonal`ボタンは2.1.0で廃止されました。設定に残っている場合は警告が出て無視されます。

## コマンド一覧

### Velocity (`/vachievements`)

権限: `azisabaachievements.command.vachievements`

| コマンド | 内容 |
| --- | --- |
| `stat create <キー> <タイプ>` | ステータスを作成 |
| `stat delete <キー>` | ステータスを削除(参照している実績がある場合は不可) |
| `stat list` | ステータスの一覧 |
| `stat info <キー>` | ステータスの情報 |
| `stat period <キー> set <開始\|-> <終了\|->` | ステータスの期間を設定 |
| `stat period <キー> clear` | ステータスの期間を解除 |
| `achievement <キー> info` | 実績の情報 |
| `achievement <キー> delete` | 実績を削除 |
| `achievement <キー> set stat none\|<ステータス> [しきい値]` | 実績のステータス・しきい値を変更 |
| `achievement <キー> set hidden <設定>` | 非表示設定を変更 |
| `achievement <キー> flags info\|add\|remove [フラグ]` | フラグの確認・追加・削除 |
| `achievement <キー> reward ...` | 報酬の設定(「実績報酬」を参照) |
| `player <プレイヤー> info` | プレイヤーのステータス・解除済み実績 |
| `player <プレイヤー> unlock <実績>` | 実績を直接解除 |
| `player <プレイヤー> revoke <実績>` | 実績を剥奪 |
| `reward delivery list <プレイヤー>` | 報酬の配送一覧 |
| `reward delivery requeue <配送ID>` | 報酬を再配送 |

### Spigot (`/achievements`)

権限: `azisabaachievements.command.azisabaachievements` (サブコマンドは`azisabaachievements.command.azisabaachievements.<サブコマンド名>`)

| コマンド | 内容 |
| --- | --- |
| (引数なし) | 実績メニューを開く |
| `create <キー> <ポイント> [<ステータス> [しきい値]]` | 実績を作成 |
| `addTranslation <キー> <言語キー> <名前> <説明>` | 名前・説明を追加・更新 |
| `stat <add\|record\|set\|reset> <プレイヤー> <ステータス> [値]` | プレイヤーのステータスを更新 |
| `unlock <プレイヤー> <実績>` | 実績を直接解除 |
| `sync` | 実績データのキャッシュをデータベースと同期 |
| `reloadgui` | `gui.yml`を再読み込み |
| `dumpProtocol` | 登録されているパケットの一覧(デバッグ用) |
| `help` | ヘルプ |

## アップデート時の注意

### 2.0.x → 2.1.0

- ネットワークプロトコルが変わるため、Velocityと全てのSpigotサーバーを同時に更新してください。
- 初回起動時にVelocityが`stats`テーブルに`starts_at` / `ends_at`カラムを追加します。
- `seasonal`フラグと`gui.yml`の`seasonal`ボタンは廃止されました(フラグはデータベースから自動で消去されます)。代わりにステータスの期間を使ってください。

### 1.x → 2.0.0

- ネットワークプロトコルとデータベース構造が変わるため、Velocityと全てのSpigotサーバーを同時に更新してください。
- 初回起動時にVelocityが既存データを自動で移行します。
    - 進行度(count)を持つ実績ごとに、同じキーの`COUNTER`ステータスが作られ、しきい値は旧countになります。
    - `player_achievements`の内容は`player_stats`(値)と`player_unlocks`(解除済み)にコピーされ、旧テーブルと`achievements.count`カラムは削除されます。
- `/achievements progress`は`/achievements stat add`に、`/achievements create <キー> <進行度の最大> <ポイント>`は`/achievements create <キー> <ポイント> [<ステータス> [しきい値]]`に変わりました。
- APIの`ProgressProvider`は`StatProvider`に置き換えられました。

## データベース構造

[DB構造 (tbls)](dbdoc_AzisabaAchievements/README.md)を参照してください。

| テーブル | 内容 |
| --- | --- |
| `players` | プレイヤーのUUIDと名前 |
| `stats` | ステータスの定義(キー、タイプ、期間) |
| `achievements` | 実績の定義(キー、参照するステータス、しきい値、ポイント、非表示設定、フラグ) |
| `achievement_translations` | 実績の言語別の名前・説明 |
| `player_stats` | プレイヤーごとのステータスの値(行がない = 未記録) |
| `player_unlocks` | プレイヤーごとの解除済み実績 |
| `achievement_rewards` | 実績報酬のコマンド |
| `achievement_reward_targets` | 実績報酬の実行対象サーバー |
| `achievement_reward_deliveries` | 実績報酬の配送履歴・状態 |

## 開発者API

### Artifactの場所

リポジトリURL: `https://repo.azisaba.net/repository/maven-public/`

Group ID: `net.azisaba.azisabaachievements`

Artifact ID: `api`, `common`, `spigot`, `velocity`, `cli`のいずれか(api以外のすべてのものはapiを含み、apiとcommon以外のすべてのものはcommonを含みます)

### API: インスタンスの取得

```java
AzisabaAchievements api = AzisabaAchievementsProvider.get();
```

### API: ステータスと実績の作成

```java
AchievementManager achievementManager = AzisabaAchievementsProvider.get().getAchievementManager();
Key kills = Key.key("azisaba", "life/kills");
// Create a counter stat
achievementManager.createStat(kills, StatType.COUNTER).join();
// Create an achievement that is unlocked when azisaba:life/kills reaches 100 (5 points)
achievementManager.createAchievement(Key.key("azisaba", "life/pvp/kills_100"), kills, 100, 5).join();
// Create an achievement without a stat (can only be unlocked directly)
achievementManager.createAchievement(Key.key("azisaba", "general/happy_new_year"), 5).join();
```

### API: ステータスを更新する

```java
UUID playerUuid = player.getUniqueId();
AchievementManager achievementManager = AzisabaAchievementsProvider.get().getAchievementManager();
// COUNTER: add 1
achievementManager.addStat(playerUuid, Key.key("azisaba", "life/kills"), 1).join();
// MAX / MIN / FLAG: submit a record (only the better value is kept)
achievementManager.recordStat(playerUuid, Key.key("azisaba", "life/pve/ff/clear_time"), 183000).join();
// Any type: overwrite / remove the record
achievementManager.setStat(playerUuid, Key.key("azisaba", "life/kills"), 0).join();
achievementManager.resetStat(playerUuid, Key.key("azisaba", "life/kills")).join();
```

ステータスが存在しない、期間外である、操作がタイプに対応していない場合などは、Futureが例外で完了します。

### API: 実績を直接解除する

```java
// true if newly unlocked, false if already unlocked
boolean unlocked = achievementManager.unlockAchievement(playerUuid, Key.key("azisaba", "general/happy_new_year")).join();
```

### API: 独自のStatProvider

デフォルトでは、ステータスの値はプラグイン内蔵のプロバイダーによって(プロキシ経由で)`player_stats`テーブルに保存されます。このプロバイダーは`ServicePriority.Lowest`で登録されています。

値を別の場所で管理したい場合は、Spigotで独自の`StatProvider`を登録します。

```java
Bukkit.getServicesManager().register(
        StatProvider.class, impl, plugin, ServicePriority.Normal);
```

各ステータスは、`provides(stat)`が`true`を返すプロバイダーのうち優先度が最も高いものが担当します(デフォルトは全てのステータスで`true`)。一部のステータスだけを担当させ、残りはデータベースに任せたい場合はオーバーライドしてください。

```java
@Override
public boolean provides(@NotNull StatData stat) {
    return stat.getKey().namespace().equals("event");
}
```

- `getStats(uuid)`はステータスのキー(例: `azisaba:kills`)をキーにした値を返し、記録がないステータスは含めないでください。担当外のステータスの値は無視されます。
- 解除判定(期間のチェックを含む)は常にAzisabaAchievements側で行われます。
- `updateStat(uuid, stat, operation, value)`をオーバーライドすると、`AchievementManager#updateStat`や上記のコマンドからの書き込みを受け付けられます。期間外には呼ばれません。

値を変更した後は`ProgressUpdatedEvent`を発火すると、再参加なしで解除判定とメニューが更新されます。

```java
new ProgressUpdatedEvent(player.getUniqueId()).callEvent();
```
