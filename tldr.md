# How to launch the Server - tl;dr 

All you need to know for the quick launch!   
If you just wanna run the Server without reading the whole [documentaion](https://github.com/SnickCH/InsurgencySandstormDedicatedServer/wiki/) it's okay. (Read it another day)


## 1. You need a Linux Host for the docker container

For this example the Linux-user ist _gameadmin_ and the game-root-folder is _/home/gameadmin/insurgeny/_   
[requirements](https://github.com/SnickCH/InsurgencySandstormDedicatedServer/wiki/requirements#server)   


## 2. Copy example files
 
Copy all files from the [Example](https://github.com/SnickCH/InsurgencySandstormDedicatedServer/tree/master/Examples/Survival_Mods) in your home folder.

_/home/gameadmin/insurgeny/_

## 3. make the _start_survival.sh_ executable 

Use  ```chmod +x``` on _start_survival.sh_ 

## 4. Change permissions

You will need to adjust the Permissions 

``` chown gameadmin:gameadmin Game.ini Mods Engine.ini Admins.txt Mods.txt MapCycle.txt ```


```chmod +x start_survival.sh```

So you can just run the script with ```./start_survival.sh.sh``` in your linux console


## 6. Change the values of the variables

in _start_survival.sh_   
```GAMEPORT```  
```QUERRYPORT```

in _[Engine.ini](https://github.com/SnickCH/InsurgencySandstormDedicatedServer/blob/master/Examples/Survival_Mods/Engine.ini)_   
mod.io API-Key https://mod.io/apikey/

in _[Game.ini](https://github.com/SnickCH/InsurgencySandstormDedicatedServer/blob/master/Examples/Survival_Mods/Game.ini)_   
```Password``` for Rcon   
```ServerHostname```

## 7. make a Port Fowarding

https://github.com/SnickCH/InsurgencySandstormDedicatedServer/wiki/requirements#port-forwarding   
```GAMEPORT```  
```QUERRYPORT```

## 8. Start the Server

Type _start_survival.sh_ in your linux console
