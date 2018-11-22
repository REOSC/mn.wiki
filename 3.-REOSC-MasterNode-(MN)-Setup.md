First of all you must have [REOSC Node](https://github.com/REOSC/mn/wiki/Node-setup-guide) installed.

***

**Once again, I want to warn you that you cannot have any wallets on a running node, since it has open RPC port to monitoring and the balance of the wallet on the node can be LOST.**

***

Now you have to **open RPC port** for monitoring your MN. Let' say your MN external ip is 123.1.2.3, so modify your start node command by addind `--jsonrpc-interface`.

    ./reosc-node --chain=reosc --jsonrpc-interface 123.1.2.3

And restart your node

Now we need to check that the node has started correctly and opened the port we need. Open a terminal on your computer and run the command:

    curl --data '{"method":"parity_enode","params":[],"id":1,"jsonrpc":"2.0"}' -H "Content-Type: application/json" -X POST 123.1.2.3:8545

If you did everything correctly, you should get an answer indicating the address of your site:

    {"jsonrpc":"2.0","result":"enode://a6db4a0898bf042f05cab65f7be731a7653e68f3e846abe9264151872da6185bdeea58ed2c640b9bc5d12b89fb8efb7a5f2791aee237b48e5c20f6794497bc05@123.1.2.3:30303","id":1}

This is what we need - **enode** 

**a6db4a0898bf042f05cab65f7be731a7653e68f3e846abe9264151872da6185bdeea58ed2c640b9bc5d12b89fb8efb7a5f2791aee237b48e5c20f6794497bc05**

***

Congratulations, you now have a node with the ability to monitor its status.

Now attach the necessary amount to it, so that the node would become the main node. To do this, you need to have or create a new wallet using the site [MyEtherWattet](https://www.myetherwallet.com/#generate-wallet).

Now you need to transfer the required amount of 250k or 2500k reosc to this wallet in one transaction by entering in the field DATA the first 10 characters of the name of your node with the prefix 0s. Like this:

    0xa6db4a0898

You can transfer money from your wallet to it. If you want to install several different MN on one wallet, then you need to make several similar transfers needed to create each individual NM amount, specifying the first 10 characters of each node for each transfer.

OK, Good.

***

CheckList: (as **Example**)
1. External IP address: **123.1.2.3**
2. Open RPC port: **8545**
3. MN enode:// **a6db4a0898bf042f05cab65f7be731a7653e68f3e846abe9264151872da6185bdeea58ed2c640b9bc5d12b89fb8efb7a5f2791aee237b48e5c20f6794497bc05**
4. Tx number: **0x9d0b6df0f7592a4334084a814f6a17a85c9896bcc5af8f2c296b98a953122c8e**


***

Now you need to register you hot & fresh MN on service.

**Unfortunately, I have not yet completed the site for self-registration, but I will do it for you if you send me these 4 items in a [telegram](https://t.me/le_gift).**