### MasterNode setup guide.

under construction

**Node setting.**
REOSC Node and MasterNode:

First of all you need Ubuntu 16.04 64 bit as operation system for your new node if you don't have it already.
1. **Rent a vps** with pre-installed Ubuntu 16.04 64 bit or **install** [Ubuntu 16.04 Server](https://www.ubuntu.com/download/server) at your computer for node.

2. Please do not run node as root, so **create new user** mnuser as an example:

    `adduser mnuser`

* **Add permission** to use sudo and to read systemd journal:

    `usermod -aG sudo mnuser`

* **Switch** to created user:

    `su mnuser`

3. Now **install a firewall and fail2ban**. We’ll lock down all the ports except the one needed by SSH and for REOSC node port - 30303.  

    `sudo apt install -y ufw fail2ban`

    `sudo systemctl enable fail2ban && sudo systemctl start fail2ban`

    `sudo ufw allow ssh/tcp`

    `sudo ufw limit ssh/tcp`

    `sudo ufw allow 30303/tcp`

    `sudo ufw logging on`

    `sudo ufw enable`

    `sudo ufw status`


1. **Download node** file:

    `wget https://github.com/REOSC/mn/releases/download/2.1.4/reosc-node`

2. **Mark it** as a program:

    `chmod +x reosc-node`

3. **Run** it:

    `./reosc-node --chain=reosc`

***

Or **use as service** create a service file reosc.service in /etc/systemd/system directory:

    `[Unit]`

    `Description=REOSC Node -- MasterNode service`

    `After=network.target`


    `[Service]`

    `Type=simple`

    `Restart=always`

    `RestartSec=30s`

    `ExecStart=/usr/bin/reosc --chain=reosc `


    `[Install]`

    `WantedBy=default.target`

**Next **

    `sudo systemctl stop reosc.service` # stop service if it is already running

    `sudo cp reosc-node  /usr/bin/reosc`

    `sudo systemctl start reosc.service` # Start Node service

    `sudo systemctl enable reosc.service` # Enable Node service at boot of computer

    `sudo systemctl status -n50 reosc.service` # Show first 50 lines of status of Node service

***

For use node **for pool** run as:

    `./reosc-node --chain=reosc --jsonrpc-interface 127.0.0.1 --author 0x270b2898e97fcb939106490921080eeda97baeb7 --unlock 0x270b2898e97fcb939106490921080eeda97baeb7 --passwod /home/me/password.txt`

**Now you have the REOSC Node**.

Next - MasterNode setup.

...