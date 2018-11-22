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

