# Where to run the Docker Container

## Server
You can run a VM with Ubuntu Server https://ubuntu.com/download/server

This server comes with pre-installed Docker runtime (you need to select it in the installation wizard).  
Give your Server at least 30GB Storage and 4-8GB Memory.

## Port Forwarding
Don't forget to setup a Port forwarding on you local Router / Firewall. You need to set it up for ```QUERRYPORT``` ```GAMEPORT```. Maybe this site help you https://portforward.com/router.htm
(If you run more than one Container you need to add those Ports as well.)
You don't need to forward the ```RCONPORT``` Port if you don't have a static IP of any DynDNS service. 
We recommend to operate Rock only in your local Network.

## docker image
Run this command to download the image. The script we provide will download it anyway if it's not exist.

``` docker pull snickch/insurgencysandstormdedicatedserver ```
