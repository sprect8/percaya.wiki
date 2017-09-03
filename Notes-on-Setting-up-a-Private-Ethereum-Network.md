Reference:
https://ethereum.stackexchange.com/questions/125/how-do-i-set-up-a-private-ethereum-network/9542

Creating a private testnet for Ethereum is actually pretty easy. In recent versions of geth, you don't even need to create your own genesis block, or any other complicated steps (many of the online tutorials are out of date).

First, make sure you have geth installed. On OSX, you would do this by first installing Homebrew, then running:

$ brew tap ethereum/ethereum
$ brew install ethereum
For other platforms, check out the geth installation instructions.

You can test that it's working by checking the version:

$ geth version
Geth
Version: 1.3.6
Git Commit: 9e323d65b20c32ab1db40e8dde7172826e0e9c45
Protocol Versions: [63 62 61]
Network Id: 1
Go Version: go1.6
OS: darwin
GOPATH=/Users/adrian/go
GOROOT=/usr/local/Cellar/go/1.6/libexec
Now, you can start a private blockchain by running geth with the --dev option:

$ geth --dev
This does the following things to make development easy (source):

Sets --vmdebug (Virtual Machine debug output)
Sets --maxpeers 0 (Networking disabled)
Sets --gasprice 0 (Make your contracts affordable)
Sets --port 0 (Listen on a random port)
Sets --shh (Whisper protocol enabled)
Sets --datadir to a temporary directory on your hard drive
Enables "dev mode", which causes geth to automatically generate a new genesis block the first time you run it.
Now, you can probably connect to your private network already, either by running geth --dev attach in another terminal window, or by starting up Mist Wallet. But before you can do anything, you probably want to create an account, and mine a few coins so that you can spend them.

Leave your original terminal window running, and in another window type:

$ geth --dev attach
This will give you a JavaScript console. You can run the following commands to create your first account:

> personal.newAccount('choose-a-password')
"0x48517108e6368f2b4da71816f9929e89c3e19ae5"
Now, you want to mine some coins:

> miner.start()
true
In the first window, you will see mining messages start to scroll by:

I0401 12:41:03.318046   83003 worker.go:348] 🔨  Mined block (#1 / fb68b6aa). Wait 5 blocks for confirmation
I0401 12:41:03.318486   83003 worker.go:569] commit new work on block 2 with 0 txs & 0 uncles. Took 399.006µs
Once you have about 10 blocks mined, go back to the JavaScript console, and stop it:

> miner.stop()
true
That's it! Now you have your own private testnet.

Finally, a quick shameless plug: I wrote gethdev, a simple wrapper around geth, which will simplify this process of creating your own private testnet, by automatically creating your first account, starting and stopping the mining process when there are pending transactions, and providing an environment variable to remember common arguments you always end up passing to geth. Feedback welcome!