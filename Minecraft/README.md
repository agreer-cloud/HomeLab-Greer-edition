# How to get a Minecraft server Running on our server

## Steps
Step 1 — Update Ubuntu
1. sudo apt update && sudo apt upgrade -y
Step 2 — Install Java
2. sudo apt install openjdk-25-jdk -y
Verify that Java is installed:
3. java -version
Step 4 — Install supporting software
4. sudo apt install screen wget curl nano ufw -y
Step 5 — Create your Minecraft server folder
5. mkdir -p ~/minecraft-server
Enter the folder:
6. cd ~/minecraft-server

7. 

## Helpful links 

- [Crafty install](https://docs.craftycontrol.com/pages/getting-started/installation/docker/#expose-crafty-on-different-ports)
- ~/homelab/minecraft-server$


## Crafty Steps

1. Creating directory *mkdir -p ~/homelab/crafty* and enter it *cd ~/homelab/crafty*
2. Create a yml file *nano [docker-compose.yml](minecraft-docker-compose.yml)* then load it *docker compose up -d*
3. To check things had loaded *docker logs crafty_container*
4. To find default login *cat ~/homelab/crafty/docker/config/default-creds.txt*
5. Then added new domain with Nginx Proxy Manager using the setting below 

<img src="../Docs/Images/Proxy_crafty_setup.png" width="300">
   
7. Adding it to the Pi hole under DNS Records putting Domain: greerfam.minecraft	IP:10.x.x.xx
8. Then login in the crafty with the new domain made from proxy which is https://greerfam.minecraft/panel/dashboard (may need to change wifi setting)
   
