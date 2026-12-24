# Making the PC to a Server

## Steps:

1. Clean out old PC 
2. Download [Rufus](https://rufus.ie/en/) for USB bootable drive
3. Download the [Ubuntu Server iso](https://ubuntu.com/download/server#how-to-install-tab-lts) 
4. Plug in USB and double click on the application when downloaded to open the app
5. Then we configure the bootable USB to the photo below
<img src="../Docs/Images/Rufus_setup.png" width="300">

6. Connect USB to the PC with Power, Keyboard and Ethernet when it's power off  
7. Following the [Installation Instruction](https://ubuntu.com/server/docs/tutorial/basic-installation/)
   
    - Network setting to DHCP select Edit IPv4, and change the method to Automatic (DHCP)
    - Keep the default LVM for storage
    - User: Tony&Alycia, Server Name: greerfam, Username: greerproject, Pass: Basic
    - Open SSH and skip snap
    
8. After resetting the PC and login we install [Docker](https://docs.docker.com/engine/install/ubuntu/) by signed in by laptop using *sudo ssh greerproject@myipadress* can get IP to server by using this *hostname -I* in the termaial or the server

    - *sudo apt update && sudo apt upgrade -y* and *sudo apt install ca-certificates curl -y*
    - *sudo install -m 0755 -d /etc/apt/keyrings* and *sudo curl -fsSL https://docker.com -o /etc/apt/keyrings/docker.asc*
    - *sudo chmod a+r /etc/apt/keyrings/docker.asc*
      
which wasn't finds docker so we continue with the following commands

  - *curl -fsSL https://get.docker.com -o get-docker.sh* and *sudo sh get-docker.sh*
    - *sudo usermod -aG docker $USER* and *newgrp docker*
    - check if work really install use these command *docker run hello-world* and *docker compose version*

9. Next is making a Homepage
   
   - Creating directory *mkdir -p ~/homelab/homepage/config* and to enter it *cd ~/homelab/homepage*
   - Create a yml file *nano [docker-compose.yml](./docker-compose.yml)* then load it *docker compose up -d*
   - Now have a website that can be asscess any where *http://ip:3000*
   - To edit the Homepage from default go to *./homelab/homepage/config*

10. Securing the server [Nginx Proxy Manager](https://nginxproxymanager.com/)

    - reverse poxy *docker network create proxy_net*
    - Creating directory *mkdir -p ~/homelab/nginx-proxy-manager* and enter it *cd ~/homelab/nginx-proxy-manager*
    - Create a yml file *nano [docker-compose.yml](./reverse-docker-compose.yml)* then load it *docker compose up -d*
    - Then update the [docker-compose.yml](./update1docker-compose.yml)
    - Next load it by *docker compose down && docker compose up -d --force-recreate*
    - Now have a website that can be asscess any where *http://ip:81*
    - Making a new Proxy Hosts, which we configure to the photo below
    - Then to find the proxy we need to add *10.x.x.xx   greerfam.local* to C:\Windows\System32\drivers\etc\hosts using the notepad (Run as administrator)
    - Finally we can load the website http://greerfam.local/ instead of using the ip of the server
      
    <img src="../Docs/Images/Proxy_setup.png" width="300">

12. Adding [Pi-hole](https://pi-hole.net/)
    
- Free up Port 53 on the server using the following three commands
    - *sudo sed -r -i.orig 's/#?DNSStubListener=yes/DNSStubListener=no/g' /etc/systemd/resolved.conf*
    - *sudo sh -c 'rm /etc/resolv.conf && ln -s /run/systemd/resolve/resolv.conf /etc/resolv.conf'*
    - *sudo systemctl restart systemd-resolved*
  
- Creating directory *mkdir -p ~/homelab/pihole* and enter it *cd ~/homelab/pihole*
    - Create a yml file *nano [docker-compose.yml](./piHole-docker-compose.yml)* then load it *docker compose up -d*
- Then to open the Pi-hole dashboard we type in http://10.x.x.xx:8080/admin
   - Under Local DNS Records we added a new domain: Domain: greerfam.local and IP Address: 10.x.x.xx
   - Single-Device Test: Open Settings -> Network & internet -> Wi-Fi (or Ethernet) -> Hardware properties -> Edit next to DNS server assignment -> switch to Manual, turn on IPv4, and enter 10.x.x.xx as the Preferred DNS.
   - Go back to Proxy Manager dashboard *http://ip:81* and change the proxy hosts Forward Hostname / IP to homepage instead of IP Address

13. Then we started adding all the apps we want (we made folder for each app we added)

    - Creating directory *mkdir -p ~/homelab/app-namer* and enter it *cd ~/homelab/app-name*
    - Create a yml file *nano docker-compose.yml* then load it *docker compose up -d*
    - Added to pi-hole *<app-name>.greerfam.local* in the DNS Records
    - Then edit the dashboard *~/homelab/homepage/config/services.yaml* then add *http://<app-name>.greerfam.local*

## Helpful Links:

- [Rufus - Window only bootable app](https://rufus.ie/en/)
- [Ubuntu download iso](https://ubuntu.com/download/server#how-to-install-tab-lts)
- [Installation Instruction](https://ubuntu.com/server/docs/tutorial/basic-installation/)
- [Installation Docker to server](https://docs.docker.com/engine/install/ubuntu/)
- [Nginx Proxy Manager](https://nginxproxymanager.com/)
