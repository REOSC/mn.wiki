### Hi! 
## We would love to see your node working on [REOSC-Net-STATS](http://stats.reosc.io/) Webpage ( http://stats.reosc.io )

REOSC Network Intelligence API
============
This is the backend service which runs along with reosc-node and tracks the network status, fetches information through JSON-RPC and connects through WebSockets to [reosc-netstats](http://stats.reosc.io) to feed information. For full Masternode install instructions please read the [wiki](https://github.com/REOSC/mn/wiki). Everything with a $ is a command so you can ( copy and paste), Everything else is just instruction.


## Prerequisite Needed to work.
* reosc-node ( Install by following [Quick VPS](https://github.com/REOSC/mn/wiki/REOSC-Quick-Setup-Guide-Line-By-Line-For-VPS-Master-Node) )
* npm ( To install see install api software section below )
* nodejs ( To install see install api software section below )
* git ( To install see install api software section below )
* REOSC-API ( To install see install api software section below ) 

## Install api software    

    $ cd ~/

    $ sudo apt-get update

    $ sudo apt install npm nodejs-legacy git

    $ git clone https://github.com/REOSC/reosc-api

    $ cd reosc-api

    $ npm install

## Modify node.js file LINE25: to update your Masternodes Name that will show up on the stats web page. Also Modify LINE138: 'localhost' to 'Your-Public-IP-Address'.


    $ cd ~/reosc-api

    $ cd lib && nano node.js

    *Using control+w ( Search for "REOSC_Masternode"; ) Edit to the Name You want to call Your MN

    Otherwise, Find it at LINE25 : var INSTANCE_NAME = "REOSC_Masternode";

    *Using control+w again ( Search 'localhost' Change to 'Your Public IP Address' ) 

    Otherwise, Find it at LINE138 : (process.env.RPC_HOST || 'Your Public IP Address') + ':' + 

    Control+x ( Save and Exit )

## Now To Run The Process:

    $ tmux new -s node

    $ cd ~/reosc-api

##  Make a batch start.bash

    $ nano start.bash

        #!/bin/bash

        while true; do
        npm start
        done

##  Save it ( control x ) Then Run command

    $ chmod +x start.bash

##  Run the .bash

    $ ./start.bash

    And it will connect automatically.

    Binaries for Linux Ubuntu 16.04 64bit

    to exit without stopping the process 

    control+b, Then tap d

    To re-attach

    $ tmux attach -t node

## If you would like to Have your Node's Version information to populate:

    You Must Modify This File adding an --author to it,
    any REOSC based address will work does NOT affect the MN function or your payouts.
    ( See Example below )

    $ sudo nano /etc/systemd/system/reosc.service

***


    [Unit]
    Description=REOSC Node -- MasterNode service
    After=network.target
    
    [Service]
    Type=simple
    Restart=always
    RestartSec=30s
    ExecStart=/usr/bin/reosc-node --chain=reosc --jsonrpc-interface <Your External IP address> --author "0x34faaa028162c4d4e92db6abfa236a8e90ff2fc3"
    
    [Install]
    WantedBy=default.target



***

## Restart the Master Node:

    $ sudo systemctl daemon-reload 

    $ sudo systemctl restart reosc.service

## Access TMUX then stop and restart the api:

    $ cd ~/

    $ tmux attach -t node

    $ control+c ( To stop the process )

    $ npm start ( To start api again )

    Again then to exit without stopping the process 

    control+b, Then tap d


## All Done Check Stats On Webpage. [REOSC-Net-STATS](http://stats.reosc.io/)

### Thank-You