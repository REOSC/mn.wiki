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

For use node for pool run as:

`./reosc-node —chain=reosc —jsonrpc-interface 127.0.0.1 —author 0x270b2898e97fcb939106490921080eeda97baeb7 —unlock 0x270b2898e97fcb939106490921080eeda97baeb7 —passwod /home/me/password.txt`