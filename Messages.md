```

[Messages]

onlyplayercommand = "&cYou can only use this command as a player!"
onlyconsolecommand = "&cYou can only use this command from the console!"
notenounghpermissions = "&cYou don't have enough permissions to use this command!"

idnotfound = "&cThe ID you entered was not found!"
playernotfound = "&c%player% could not be found!"

banbypass = "&cYou can´t ban %player% because he has the Permissions: bansystem.bypass"
bannotify = "&7%player% has been banned by %by% for %reason% until %time% with type: %type%"
unbannotify = "&7%player% was unbanned by %by% type: %type%"

bannedscreen = "&cYou are banned from this Server!\n\n&7Reason: &c%reason% \n&7Banned by: &c%by% \n&7Banned until: &c%time%"

```
<br/>
Currently you can only edit this messages planing on changing this in later version.<br/>
<br/>
Current Placeholders are:<br/>
<br/>
%player% is replaced with the Target Playername.<br/>
%by% is replaced with the Playername who used the Command.<br/>
%reason% is replaced with the Reason for the Ban.<br/>
%type% is replaced with global/server changing with what type the player get banned. ( Global - Networkban, Server - Single/Multiple Server Ban )<br/>
%time% is replaced with the time until what date/time the Player is unbanned. ( Replaced with "PERMANENT" when time is "0" )<br/>
<br/>
Please use the placeholders only in the named Messages:<br/>
<br/>
%player% - playernotfound, bannotify, unbannotify<br/>
%by% - bannedscreen, bannotify, unbannotify<br/>
%reason% - bannedscreen, bannotify<br/>
%type% - bannofity, unbannotify<br/>
%time% - bannotify, bannedscreen<br/>