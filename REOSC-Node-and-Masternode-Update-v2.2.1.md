# REOSC-Node and Masternode Update v2.2.1 Made Easy.

* **Quick And Easy Just Copy And Paste Line By Line 

* **Everything With $ Before It Is A-line You Must Copy And Paste Into Terminal without the $ symbol.**


## Make Temporary Folder and navigate into the dir:

    $ mkdir temp && cd temp



## Get the New Latest Update from Our Github Release Page

    $ sudo apt-get update

    $ sudo wget https://github.com/REOSC/reosc-node/releases/download/2.2.1/reosc-node && sudo chmod +x reosc-node
    


## You Need To Stop Node Service Use:

    $ sudo systemctl stop reosc.service



## Replace the old REOSC-Node

    $ sudo mv reosc-node /usr/bin/reosc-node



## Start Service

    $ sudo systemctl start reosc.service



## Show First 50 Lines Of Status Of Node Service This Will Tell You Active Or Failed Then Hit "Q" To Exit

    $ sudo systemctl status -n50 reosc.service 


## If you are running the NPM for our reosc-stats page using TMUX you must restart it:

    $ tmux att

    $ npm start


## Then exit TMUX without terminating the process 

    $ Combine ( Control + b ) Then tap ( d ) 


## Now you can verify that your Masternode is again showing at our REOSC stats page at: http://stats.reosc.io/

    

# All Done :)  
![](http://explorer.reosc.io/img/explorer-logo.png)