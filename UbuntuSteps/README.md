# Making the PC to a Server

## Steps:

1. Clean out old PC 
2. Download [Rufus](https://rufus.ie/en/) for USB bootable drive
3. Plug in USB and double click on the application when downloaded to open the
4. Then we configure the bootable USB to the photo below
<img src="../Docs/Images/Rufus_setup.png" width="300">

5. Connnect USB to PC with Power, Keyboard and Ethernet   
6. Following the [Installation Instruction](https://ubuntu.com/server/docs/tutorial/basic-installation/)

  - Network setting to DHCP select Edit IPv4, and change the method to Automatic (DHCP)
  - Keep the default LVM for storage
  - User: Tony&Alycia, Server Name: greerfam, Username: greerproject, Pass: Basic
  - Open SSH and skip snap
7. After resetting the PC and login we install [Docker](https://docs.docker.com/engine/install/ubuntu/) by signed in by laptop using *sudo ssh greerproject@myipadress* can get IP to server by using this *hostname -I* in the termaial or the server

- *sudo apt update && sudo apt upgrade -y* and *sudo apt install ca-certificates curl -y*
- *sudo install -m 0755 -d /etc/apt/keyrings* and *sudo curl -fsSL https://docker.com -o /etc/apt/keyrings/docker.asc*
- *sudo chmod a+r /etc/apt/keyrings/docker.asc*
which wasn't finds docker so we continue with the following commands

- *curl -fsSL https://get.docker.com -o get-docker.sh* and *sudo sh get-docker.sh*
- *sudo usermod -aG docker $USER* and *newgrp docker*
- check if work really install use these command *docker run hello-world* and *docker compose version*

8. Next is making a Homepage
   
- Creating directory *mkdir -p ~/homelab/homepage/config* and to enter it *cd ~/homelab/homepage*
- 

9. 
   

## Links:

- [Rufus - Window only bootable app](https://rufus.ie/en/)
- [Ubuntu download iso](https://ubuntu.com/download/server#how-to-install-tab-lts)
- [Installation Instruction](https://ubuntu.com/server/docs/tutorial/basic-installation/)
- [Installation Docker to server](https://docs.docker.com/engine/install/ubuntu/)
