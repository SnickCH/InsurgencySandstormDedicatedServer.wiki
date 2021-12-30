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