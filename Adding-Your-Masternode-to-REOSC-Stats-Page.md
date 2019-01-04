REOSC Network Intelligence API
============
This is the backend service which runs along with reosc-node and tracks the network status, fetches information through JSON-RPC and connects through WebSockets to [reosc-netstats](http://stats.reosc.io) to feed information. For full install instructions please read the [wiki](https://github.com/REOSC/mn/wiki).

## Prerequisite Needed to work.
* reosc-node ( Install by following [Quick VPS](https://github.com/REOSC/mn/wiki/REOSC-Quick-Setup-Guide-Line-By-Line-For-VPS-Master-Node) )
* npm (Install by typing $ sudo apt install npm )
* nodejs ( Install by typing $ sudo apt install nodejs-legacy )
### Hi! 
## We would love to see your node working on [REOSC-Net-STATS](http://stats.reosc.io/) Page
    http://stats.reosc.io

    $ cd ~/

    $ git clone https://github.com/REOSC/reosc-api

    $ cd reosc-api

    $ npm install

## now run:

    $ tmux new

    $ cd ~/reosc-api

    $ npm start

    to exit without stopping the process 
    $ control+b, Then tap d

## If you want you can modify node.js file LINE25: to update your Masternodes Name that will show up on the stats web page.

    $ cd lib

    $ nano node.js

    LINE25 : var INSTANCE_NAME = "REOSC_Masternode";

    Following the edit, you must Open the tmux window again and restart npm

    $ tmux attach

    $ control+c will stop the process

    $ npm start