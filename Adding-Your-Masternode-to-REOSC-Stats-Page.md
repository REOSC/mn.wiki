REOSC Network Intelligence API
============
This is the backend service which runs along with reosc-node and tracks the network status, fetches information through JSON-RPC and connects through WebSockets to [reosc-netstats](http://stats.reosc.io) to feed information. For full install instructions please read the [wiki](https://github.com/REOSC/mn/wiki).

## Prerequisite Needed to work.
* reosc-node ( Install by following [Quick VPS](https://github.com/REOSC/mn/wiki/REOSC-Quick-Setup-Guide-Line-By-Line-For-VPS-Master-Node) )
* npm (Install by typing $ sudo apt install npm )
* nodejs ( Install by typing $ sudo apt install nodejs-legacy )
### Hi! 
## We would love to see your node working on [REOSC-Net-STATS](http://stats.reosc.io/) Page ( http://stats.reosc.io )
## Install api software    

    $ cd ~/

    $ sudo apt-get update

    $ sudo apt install npm

    $ sudo apt install nodejs-legacy

    $ git clone https://github.com/REOSC/reosc-api

    $ cd reosc-api

    $ npm install

## If you want you can modify node.js file LINE25: to update your Masternodes Name that will show up on the stats web page.

    $ cd ~/reosc-api

    $ cd lib && nano node.js

    $ nano node.js

    LINE25 : var INSTANCE_NAME = "REOSC_Masternode";

    Controle + x ( Save and Exit )

## now run:

    $ tmux new -s node

    $ cd ~/reosc-api

    $ npm start

    to exit without stopping the process 
    $ control+b, Then tap d
    To re-attach
    $ tmux attach -t node
