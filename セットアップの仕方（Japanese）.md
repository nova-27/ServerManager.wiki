# セットアップの仕方
このwikiではセットアップの仕方を解説します。

1. [プラグインのインストール](#プラグインのインストール)
2. [configの編集](#configの編集)
3. [サーバーのテスト](#サーバーのテスト)

## プラグインのインストール
1. プラグインの最新バージョン（[こちら](https://github.com/nova-27/ServerManager/releases)）をダウンロードします。
2. ダウンロードした`ServerManager.jar`をBungeeCordの`plugins`に入れます。**（Spigotなどのプラグインフォルダではありません！）**
3. BungeeCordを起動すると、`plugins`に新しいフォルダが作成されて、その中に`config.yml`が生成されます。 
4. **エラーが出ますが気にせず、** BungeeCordを停止します。

## configの編集
1. 先程作成された`config.yml`を開きます
```yaml
# DiscordBotに関する設定
# Discord bot settings
Token: [BOTのトークン(Bot token)]
ChannelId: [チェンネルID(Channel ID)]
PlayingGame: [BOTがプレイ中のゲーム(The game the bot is playing)]

# 管理コマンドを実行できるユーザーID(Discord)
# User ID that can execute management commands(Discord)
Admin:
- [ユーザーID(User ID)]

# Minecraftサーバーに関する設定
# Minecraft server settings
ServerName: [サーバーの名前(Server name)]

# Discord コマンドに関する設定
# Discord commands settings
FirstString: [BOTコマンドの最初の文字列(First string of BOT commands)]

# Minecraft Discord 相互送信形式
# Minecraft Discord Mutual transmission format
ToDiscord: 【{0}】 {1} ： {2}
ToMinecraft: §1[Discord] §f<{0}> {1}

# 省電力自動サーバー停止機能
# Power saving automatic server stop function
CloseTime: [全プレイヤー退出の何分後に閉じるか(How many minutes after all players leave to close)]

# 各サーバーの設定 (Server Settings)
# [形式(Format)]
# ServerList:
# - {ID}
# Server:
#   {ID}:
#     Name: ...
# {ID}は Bungeecordのconfig.ymlと同じでなければいけません
# ({ID} must be the same as the setting in Bungeecord config.yml)
Server_List:
- Server1
Server:
  Server1:
    Name: [サーバーの名前(ServerName)]
    Dir: [サーバー1のディレクトリ(Server root directory)]
    File: [サーバー1の実行ファイル名(Server jar file name)]
    Args: [引数(-jarは不要) (Arguments [Don't include -jar argument])]
    Use_Remote_Console: true #discordコンソール機能を使用するか(Whether to use the discord console function)
    Console_ChannelId: [コンソールチャンネルID(Remote_Consoleがtrueの場合有効) (Console channel ID[It is allow when "Use_Remote_Console" is true])]
    advanced:
      LogDeleteRegex: \[[0-9]+:[0-9]+:[0-9]+ .+\]:\s+
      LogServerStartingDone: Done \(\d+\.\d+s\)!.*
      LogServerStopped: Saving worlds
      LogListCmd: There are.+of a max.+players online:.+
```
### Token
Discordボットのトークンを入力します。  
トークンの取得についてはググってください...
### ChannelId
マインクラフトとチャットを連携するDiscordチャンネルのIDを入力します。  
そのチャンネルは全員が使えるように権限を設定しておくといいです。
#### チャンネルIDの調べ方
`ユーザー設定`を開き、左メニューから`テーマ`を選択します。    
`詳細設定`の`開発者モード`を有効にします。  
`ユーザー設定`を閉じます。  
![開発者モード](image/developer_mode.png)  
チャンネルIDを取得したいチャンネル上で右クリックをして、`IDをコピー` を選びます。   
![チャンネルIDのコピー](image/copy_channelid.png)  
これでクリップボードにIDがコピーされました。
### PlayingGame
ボットで`プレイ中`と表示する文字を設定します。  
例:「サーバー（をプレイ中）」  
![プレイ中のゲーム](image/playing_game.png)
### Admin
DiscordでAdminコマンドを使えるユーザーのIDを設定します。  
複数人設定できます。
#### ユーザーIDの調べ方
ユーザー上で右クリックをします。  
`IDをコピー`を選択します。  
これでクリップボードにIDがコピーされました。
### ServerName
表示用の **BungeeCordの** サーバー名を設定します。  
![サーバー名](image/servername.png)  
BungeeCordが起動時、この画像のように表示されます。
### FirstString
DiscordBotコマンドの、最初の文字（エイリアス）を設定します。  
`/manager.`というように設定すると、helpコマンドが`/manager.help`というようになります。
### To Discord
MinecraftのチャットメッセージをDiscordへ送信するときのフォーマットを設定します。   
{0}は送信元**Spigotサーバー名**に置き換えられます。    
{1}はMinecraftのユーザー名に置き換えられます。  
{2}はメッセージに置き換えられます。  
![discordへ](image/to_discord.png)
### To Minecraft
DiscordのメッセージをMinecraftへ送信するときのフォーマットを設定します。    
{0}はDiscordのユーザー名に置き換えられます。    
{1}はメッセージに置き換えられます。
### CloseTime
Spigotなどのサーバーにいるプレイヤーが0人になって、何分後にそのサーバーを閉じるかを設定します。  
BungeeCord自体は自動的に閉じません。プラグイン管理下のサーバーのみです。
### Server_List
`Server:`セクションにあるサーバーIDを設定します。  
複数設定可能です。  
`Server:`にあっても`Server_List:`にないサーバーは認識されません。  
BungeeCordと接続されているサーバーでも、少なくともロビーさえ設定されていればすべてを登録しなくても不具合は生じません（そうであるはずです）。  
**ロビーは必ず設定してください**  
**`BungeeCord[ルート]/config.yml`の`listeners.priorities`の一番上にあるサーバーがロビーとして認識されます。**
### Server
`Server_List:`に登録されているサーバーの詳細設定をします。
`Server_List:`同様に複数登録可能です。
#### 書き方
```yaml
Server:
  Server1:
    Name: [サーバーの名前(ServerName)]
    Dir: [サーバー1のディレクトリ(Server root directory)]
    File: [サーバー1の実行ファイル名(Server jar file name)]
    Args: [引数(-jarは不要) (Arguments [Don't include -jar argument])]
    Use_Remote_Console: true #discordコンソール機能を使用するか(Whether to use the discord console function)
    Console_ChannelId: [コンソールチャンネルID(Remote_Consoleがtrueの場合有効) (Console channel ID[It is allow when "Use_Remote_Console" is true])]
    advanced:
      LogDeleteRegex: \[[0-9]+:[0-9]+:[0-9]+ .+\]:\s+
      LogServerStartingDone: Done \(\d+\.\d+s\)!.*
      LogServerStopped: Saving worlds
      LogListCmd: There are.+of a max.+players online:.+
```
(Server1)  
サーバーIDに置き換えます。  
**サーバーIDは、bungeecordの`servers:`に登録されているID、このプラグインconfigの`Server_List:`すべて同じにしてください。**  

(Name:)  
表示用のサーバー名を設定します。  
自由に指定可能です。

(Dir:)  
そのSpigotサーバーのルートディレクトリ（spigot.yml、server.propertiesなどがあるフォルダ）を設定します。  
相対パスでも絶対パスでもどちらでも指定できます。

(File:)  
そのSpigotサーバー本体のファイル名（spigot.jarなど）を指定します。  
パスは指定せずファイル名だけ指定してください。

(Args:)  
その本体を起動するときの引数を指定します。  
`-Xmx 1G -Xms 1G`などを設定します。

(Use_Remote_Console:)  
Discordからそのサーバーのコンソールを操作できるようにするかを設定します。  
trueで使う falseで使わない

(Console_ChannelId:)  
**`Use_Remote_Console:`がtrueのときのみ機能します。falseの場合空白でokです**  
そのサーバーを操作するDiscordチャンネルIDを指定します。  
**設定したチャンネルは管理者のみ使用できるようにしてください**

(advanced:)  
基本的にどのサーバーもサンプルと同じように設定すれば大丈夫です。  
サーバーの開始、停止、人数の取得がうまく行かない場合、これらの値を変更する必要があります。  
それらの問題が発生し、変え方がわからない場合は、開発者に質問してください。  
サンプルconfigはspigotサーバー向けに最適化されています。

## サーバーのテスト
BungeeCordを起動し、コンソールにエラーが出ないか確認してください。  
発生していなければセットアップは完了です。