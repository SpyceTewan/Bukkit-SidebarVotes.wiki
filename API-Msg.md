You can use this class to automatically add the [SidebarVotes] prefix with colors to your strings.

### filter(String text)
returns the same text, but filtered.

**What it does:** <br>
Replace **%votename** with the currents vote's name
Replace **%votedescription** with the current vote's description
Replace **%voteorigin** with the current vote's player origin name

Add the chat prefix to the text, so if you have not changed the config, the String "Hello world!" will come out as "§4[§cSidebarVotes§4] §7Hello world!"

**Example:**<br>
*Input:* "Player %voteorigin started the vote: %votename"<br>
*Output:* "§4[§cSidebarVotes§4] §7Player *exampleplayer* started the vote: *examplevote*"


### sendJsonText(Player p, String text)
Sends a json text package to the player. Json text can be used, to create clickable chat messages.

[Minecraft wiki JSON Text](https://minecraft-de.gamepedia.com/JSON-Text)