### MasterNode setup guide.

You need Ubuntu 16.04 64 bit.

1. Download node file:

`wget https://github.com/REOSC/mn/releases/download/2.1.4/reosc-node`

2. Mark it as a programm:

`chmod +x reosc-node`

3. Run it:

`./reosc-node --chain=reosc`

Or use as service:

`sudo systemctl stop reosc.service`

`sudo cp reosc-node  /usr/bin/reosc`

`sudo systemctl start reosc.service`