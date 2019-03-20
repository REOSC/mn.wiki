# REOSC-Masternode Install Made Easy.

* **Quick And Easy Just Copy And Paste Line By Line Editing Anything Within Brackets <---> Replacing With Your Personal Required Information ***** Remember To Remove The Brackets.** 

* **NOTE! VPS Providers Have Additional Firewalls That Must Have Ports Opened In Addition To The UFW Firewall. Edit The Settings On Your VPS Providers Web Interface Most Times It Is Where You View Your Contracts.**

* **Everything With $ Before It Is A line You Must Copy And Paste Into Terminal.**

* *** **Indicates Special Comment.**

***
## As The Root User. Create User For the Node, **DO NOT RUN NODE AS ROOT**

    $ adduser reosc
***
## Give sudo Permissions To reosc

    $ usermod -aG sudo reosc


***
## Switch To User reosc

    $ su reosc

***
## Navigate To The reosc Home Folder By:

    $ cd ~/


***
## Now Installing Firewall And Opening The Required Ports:

    $ sudo apt-get update

    $ sudo apt install fail2ban ufw -y

    $ sudo systemctl enable fail2ban && sudo systemctl start fail2ban

    $ sudo ufw allow ssh/tcp

    $ sudo ufw limit ssh/tcp

    $ sudo ufw allow 30303/tcp

    $ sudo ufw allow 30303/udp

    $ sudo ufw allow 8545/tcp

    $ sudo ufw logging on

    $ sudo ufw enable

    $ sudo ufw status

## ***You Will See The List Of Allowed Ports Listed That Also ***MUST*** Be Opened At Your VPS Providers Firewall As Well.



***

## Downloading And Placing Required Node.

    $ sudo apt-get update

    $ wget https://github.com/REOSC/reosc-node/releases/download/2.2.2/reosc-node

    $ chmod +x reosc-node

    $ sudo cp reosc-node /usr/bin/reosc-node



***

## Installing Nano For Editing

    $ sudo apt-get update

    $ sudo apt-get install nano



***

## Create The Required File To Run The Node:

    $ sudo nano /etc/systemd/system/reosc.service

## Copy And Paste The Text Below ***** Adding our <Your External IP address> Inside The Section Below: *** Be Sure To Remove The < 2 Brackets As Well >



***


    [Unit]
    Description=REOSC Node -- MasterNode service
    After=network.target
    
    [Service]
    Type=simple
    Restart=always
    RestartSec=30s
    ExecStart=/usr/bin/reosc-node --chain=reosc --jsonrpc-interface <Your 
    External IP address> 
    
    [Install]
    WantedBy=default.target



***
## To Save And Exit Combine Control key And x Then Follow Instructions To Save And Exit

***

## Start Service

    $ sudo systemctl start reosc.service



## Enable Node Service At Reboot Of VPS

    $ sudo systemctl enable reosc.service 



## Show First 50 Lines Of Status Of Node Service This Will Tell You Active Or Failed Then Hit "Q" To Exit

    $ sudo systemctl status -n50 reosc.service 


## _***Only If You Need To Stop Node Service Use:***_ 

    $ sudo systemctl stop reosc.service



***
## Enter Command Below Removing Brackets And Adding < Your Public IP Address > 

    $ curl --data '{"method":"parity_enode","params":[],"id":1,"jsonrpc":"2.0"}' -H "Content-Type: application/json" -X POST <public ip Address>:8545

## You Will Get Result That Looks Something Like This 

> Public node URL: enode://  36468cebc2xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx@Your-IP-Showing:30303

## Make a New Wallet for the Masternode funds send the required Funds to it but include the required information.  Copy The First 10 Characters Adding "0x" In Front On The +Advanced: Add Data Section Within MEW As You Make The Transaction Exact Amount Of Either 250,000 or 2,500,000 REOSC To the Newly created MyEtherWallet Wallet. ****Reminder There are only 2 types of Nodes small or large.


    Example 0x36468cebc2

## Refer To Photo Below As An Example


![](https://github.com/My-Kings/REOSC-Master-Node-Steps/blob/master/apply%20the%20extra%20data.JPG?raw=true)



***

## After You Send Make Sure To Copy The Transaction # And Fill In All 5 Pieces Of Required Information Example Below. 

    CheckList: (as Example)

    1-External IP address: <Your-External-IP-Here>
    
    2-Open RPC port: 8545

    3-MN enode://36468cebc2xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

    4-Tx number: 0x9d0xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx22c8e

    5-Wallet address: < Your Wallet You Sent the MN Funds To >



***


## Now You Need To Register Your Hot & Fresh Master-Node with REOSC Service.

## Unfortunately, Self-Registration Is Not Yet Available But Contact @Le_Gift On Telegram Channel ( https://t.me/reosc_rus ) In A Private Chat Send Him The Required Information And He Will Add The Master-Node To A VPS  Service For You If You Send Him The Required Items From Checklist Example Above.



# All Done :)  
# Sit Back And Collect Daily Payments 
![](http://explorer.reosc.io/img/explorer-logo.png)
