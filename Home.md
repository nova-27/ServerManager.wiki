# Attention!!
_**This wiki is editing now.  **_
_**Please read the [Japanese wiki](https://github.com/nova-27/ServerManager/wiki/%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97%E3%81%AE%E4%BB%95%E6%96%B9%EF%BC%88Japanese%EF%BC%89) instead.**_

# How to setup
This section describes how to set it up.

1. [Install plugin](#Install-plugin)
2. [Edit config](#Edit-config)

## Install plugin
1. Download the latest version of the plugin [here](https://github.com/nova-27/ServerManager/releases).
2. Put the downloaded `ServerManager.jar` in the **`bungeecord/plugins` folder**.
3. When you start BungeeCord, a new folder is created in `plugins` and `config.yml` is created in it.
4. **You will get an error, but don't worry,** stop the BungeeCord server.

## Edit config
1. Open `plugins\ServerManagerForBungeeCord\config.yml`.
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
Enter the discord bot token.  
To find out how to get a bot token, search for it on [a search engine](https://www.google.com/search?q=discord+how+to+make+a+bot).
### ChannelId
Enter the ID of the Discord channel that links Minecraft to chat.  
You should make it accessible to everyone.  
#### How to copy the ChannelId
Open `User Settings`->`Appearance`.  
Enable `ADVANCED`-> `Developer Mode`.  
Close `User Settings`.  
![developer_mode](image/developer_mode.png)
Right-click on a channel.  
Select `Copy ID`.  
![copy_channelid](image/copy_channelid.png)
### PlayingGame
Enter the bot custom status.  
![playingGame](image/playing_game.png)
### Admin
Enter the ID of the user who can use the Admin command in Discord.
#### How to copy the ID of the user
Right-click on a user.  
Select `Copy ID`.
### ServerName
Enter the name of the **BungeeCord server** used to display on Discord.
![server_name](image/servername.png)
### FirstString
Enter the first string of the Discord Bot command.  
If that is `/manager.`, help command become `/manager.help`.
### To Discord
Enter the format in which you want to transfer Minecraft messages to Discord.  
{0} is replaced to the server name **such as Spigot**.  
{1} is replaced to the user name.  
{2} is replaced to the messages.  
![to_discord](image/to_discord.png)
### To Minecraft
Enter the format in which you want to transfer Discord messages to Minecraft.  
{0} is replaced to the user name.  
{1} is replaced to the messages.  
### CloseTime
Enter the number of minutes after which a server managed by BungeeCord will close when no one is present.  
This does not close BungeeCord itself.
### Server_List
Enter a list of servers that exist in the `Server:` section.  
You should include all servers present in `bungeecord/config.yml`.  
**If no lobby server is described, the plugin will output an error.**  
**Only one server with the highest priority in `listeners.priorities` in `bungeecord/config.yml` will be recognized.**
### Server

_I'm editing... Last updated : JST 01/28_