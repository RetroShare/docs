# Standard Plugins
The following plugins are generally part of downloaded/installed packages and are included with the standard source code downloads. You may need to download and install additional development libraries to compile.

## VOIP

VOIP provides video and voice communications with other friends who have the facilities. 

To compile and use (for GNU/Linux):

    cd [your retroshare source folder]/plugins/VOIP
    qmake && make clean && make
    cp lib*.so ~/.retroshare/extensions6

Restart RetroShare, enabling the plugin when asked. You can change settings in Options->VOIP.

## FeedReader

FeedReader acts as an RSS feed collector for RetroShare, gathering selected news feeds into RetroShare.

To compile and use (for GNU/Linux):

    cd [your retroshare source folder]/plugins/FeedReader
    qmake && make clean && make
    cp lib*.so ~/.retroshare/extensions6

Restart RetroShare, enabling the plugin when asked. You can change settings in Options->FeedReader.


## RetroChess

RetroChess lets you play chess with friends, contacts, or identities. It also includes [Backgammon](#backgammon).

Source: <https://github.com/RetroShare/RetroChess>

<a href="../img/tutorial/plugins/retrochess.png" target="_blank">![RetroChess screenshot](../img/tutorial/plugins/retrochess.png "RetroChess")</a>


## Additional Plugins

## RetroGit
RetroGit is a decentralized Git collaboration plugin for RetroShare.

From <https://github.com/defnax/retroGit>

<a href="../img/tutorial/plugins/retrogit.png" target="_blank">![RetroGit screenshot](../img/tutorial/plugins/retrogit.png "RetroGit")</a>

## BugShare

BugShare is a bug tracker for RetroShare. Collect bugs, tasks and ideas in projects, and work on them together with your friends, without a server. Together with [RetroGit](#retrogit), it also shows the commits that belong to an issue.

From <https://github.com/RetroShare/BugShare>

## RsWiki

RsWiki lets you create and share collaborative wiki pages with your RetroShare contacts.

From <https://github.com/defnax/RsWiki>

<a href="../img/tutorial/plugins/rswiki.png" target="_blank">![RsWiki screenshot](../img/tutorial/plugins/rswiki.png "RsWiki")</a>


## retroGames

retroGames lets you play multiplayer card games with your RetroShare contacts.

From <https://github.com/defnax/retroGames>

<a href="../img/tutorial/plugins/retrogames.png" target="_blank">![retroGames screenshot](../img/tutorial/plugins/retrogames.png "retroGames")</a>


## Lua4RS
Run Lua scripts inside RetroShare to do different tasks.

From <https://github.com/sehraf/Lua4RS>

<a href="../img/tutorial/plugins/lua4rs.png" target="_blank">![Lua4RS screenshot](../img/tutorial/plugins/lua4rs.png "Lua4RS")</a>


## BlueChat
BlueChat is a RetroShare plugin for secure group chat between distant identities.

From <https://github.com/defnax/BlueChat>

<a href="../img/tutorial/plugins/bluechat.png" target="_blank">![BlueChat screenshot](../img/tutorial/plugins/bluechat.png "BlueChat")</a>


## CumulativeStats
The CumulativeStats plugin adds a graphical page for viewing RetroShare traffic statistics.

From <https://github.com/RetroShare/CumululativeStats>

<a href="../img/tutorial/plugins/cumulativestats.png" target="_blank">![CumulativeStats screenshot](../img/tutorial/plugins/cumulativestats.png "CumulativeStats")</a>


## Backgammon

Backgammon lets you play the classic board game with your RetroShare contacts.

**Note:** Backgammon is now also included in [RetroChess](#retrochess), so if you have RetroChess installed you don't need this plugin separately.

From <https://github.com/defnax/backgammon>

<a href="../img/tutorial/plugins/Backagammon.png" target="_blank">![Backgammon screenshot](../img/tutorial/plugins/Backagammon.png "Backgammon")</a>


## FriendsMap
FriendMap for RetroShare using a local GeoIP database. Displays a globe with the location of your friends on it.

From <https://github.com/RetroShare/FriendsMap>


## RetroPaint
RetroPaint (formerly QtPaint) adds a paint button to the chat bar of RetroShare chat rooms, so you can draw or edit a picture and send it to the room.

From <https://github.com/RetroShare/RetroPaint>

<a href="../../img/tutorial/plugins/retropaint.png" target="_blank">![RetroPaint screenshot](../img/tutorial/plugins/retropaint.png "RetroPaint")</a>

**Note:** If you used the plugin under its old name, delete the old QtPaint file (`QtPaint.dll`, `libQtPaint.dll` or `libQtPaint.so`) from your `extensions6` folder.


## Discord Bridge
Bridges RetroShare and Discord.

From <https://github.com/defnax/discord>

## RetroAI
A RetroShare plugin that answers chat messages using a language model running on your own computer (Ollama).

From <https://github.com/defnax/RetroAI>

## FileInfoTaskbar
RetroShare plugin for displaying file download status on the Windows Taskbar

Works with 0.6.6 and Qt5, from <https://github.com/hunbernd/FileInfoTaskbar>
