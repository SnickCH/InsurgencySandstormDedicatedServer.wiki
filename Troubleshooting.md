# Troubleshooting and common issues

## File and Folder permissions

If your server doesn't start with Mods or without settings, make sure that all the files (```Game.ini``` etc.) and the "Mods" Folder have the correct user permission. You can change the permissions with the ```chwon``` command. Make sure you replace USER and GROUP with your information.

```
chown USER:GROUP Game.ini Mods Engine.ini Admins.txt Mods.txt MapCycle.txt
```

Example how it should look, if your user is debian with the group debian

```
-rw-r--r-- 1 debian debian   87 Dec 13 17:10 Admins.txt
-rw-r--r-- 1 debian debian 1.8K Dec 14 15:20 Engine.ini
-rw-r--r-- 1 debian debian  22K Dec 21 19:12 Game.ini
-rw-r--r-- 1 debian debian 5.5K Dec 14 17:22 MapCycle.txt
-rw-r--r-- 1 debian debian   82 Dec 14 17:22 Mods.txt
```

How it looked when it was wrong, because I created the Admins.txt with root
```
-rw-r--r-- 1 root   root     87 Dec 13 17:10 Admins.txt
-rw-r--r-- 1 debian debian 1.8K Dec 14 15:20 Engine.ini
-rw-r--r-- 1 debian debian  22K Dec 21 19:12 Game.ini
-rw-r--r-- 1 debian debian 5.5K Dec 14 17:22 MapCycle.txt
-rw-r--r-- 1 debian debian   82 Dec 14 17:22 Mods.txt
```
## Startparameter in ```Game.ini```

### Hostname of the Server
If you define the Servername in ```Game.ini```, you should remove the following command from the script
```
-Hostname="$HNAME" \
```
Add this to your ```Game.ini``` 
```
[/Script/Insurgency.INSGameMode]
;Server Hostname (If you don't want to use -hostname param)
ServerHostname="[sn!ck[CH]] my first Insurgency Server"
Rulesets = ""
```
### MaxPlayers for the Server

If you define the Maxplayers in the ```Game.ini```, you have to change the following variable
```
MODTRAVEL=$MAP$TMP$MAXPlayers
```
to 
```
MODTRAVEL=$MAP
```
Add this to your ```Game.ini``` 
```
[/Script/Engine.GameSession]
MaxPlayers=20
MaxSpectators=0
```