This guide explains how to mine WSBC by joining a mining pool.  
The benefits of mining pool is that there's less luck involved than with solo mining - you gain less than when scoring a block, but there's a much higher chance to get anything at all, even with machines with less computing power.

### Pre-requisites
This guide assumes you have your wallet address, and wallet files downloaded. If you don't, see [Creating a CLI wallet](Creating-a-CLI-wallet).

Note that neither daemon nor wallet needs to be running for solo mining, but you won't see your gains in the wallet until fully synced.

# Choosing a Mining Pool
You need to pick a pool to join. You can find pools on [MiningPoolStats](https://miningpoolstats.stream/wallstreetbets) or by using `!pools` command in our Discord:
![Discord !pools command](img/pools-command-1.png)

For the purpose of this tutorial, I picked [letshash.it](https://letshash.it/wsbc) pool, but you can pick any you like.

> Note: Everyone joining the same pool does this coin no good. To better support this project (and lambos), please consider NOT joining the top pool.
> By spreading across numerous pools, you support decentralization - this will make the coin be worth much more!

## Finding pool address
To find the address, you need to go to the pool's website, and find some "getting started" information. In case of letshash.it, you can find a configuration helper under "How to Mine" tab:
![Letshash.it Configurator](img/letshashit-address-1.png)

So, in this case of this config, we can see on the right that our address is `eu.letshash.it:1817`. We'll need it in a moment.

# Downloading XMRig
XMRig is a popular miner that supports mining WSBC. You can download it from its [GitHub Releases](https://github.com/xmrig/xmrig/releases) - pick the correct zip file for your system, and extract it where you please.

> Note: Your antivirus might complain and mark it as potential threat. This is to be expected, but you can safely add it to exclusions list - AVs are set to mark any mining software as potential threat.

## Updating batch/shell file
You can run XMRig directly from terminal, but let's prepare a batch/shell file to make it less tedious. On windows it comes with `start.cmd` file by default, on Linux you'll need to create a new file. Either way it will need to be updated, so open with your favourite text editor, like Notepad.

Once opened, you need to edit the file to be as follows:
```bash
cd <xmrig-folder>
xmrig -a rx/arq -o eu.letshash.it:1817 -u <your-wallet-address> -p @<friendly-name>
```
For example:
```bash
cd C:/xmrig
xmrig -a rx/arq -o eu.letshash.it:1817 -u WSBCoi49zGKCTWL8XHw3o2BedmzTXKrJrFXXoXnF5daoJmPw8j3uRsnBAwEmqd8rbYE7DX9Xx6vaFgBWVSYTsRgzPr6kC6zGE5R -p @MyMiner
```

> Note: `-p @MyMiner` is optional - it will simply set the name on letshash.it website to something you can recognize, which can be useful if you're running multiple mining rigs.  
> Tip: you can also add ` --cuda` if you want to mine with your Nvidia GPU as well as CPU!

Once done, save the file.

### Alternative: config file
XMRig supports storing config in a JSON file, which allows for much richer configuration.

You can edit `config.json` file and find "pools" array. There, you can specify configuration as follows:
![XMRig JSON Config Example](img/xmrig-config-pool-1.png)

Once done, save the file.

### Other config
XMRig has really extensible configuration - see [XMRig docs](https://xmrig.com/docs/miner/config) for more info!

## Run XMRig
Now you can run XMRig. Right click either `start.cmd` or `xmrig.exe` (depending on how you configured it) and select "Run as Admin" (running as admin improves hashrate with this algorithm).  
XMRig will now start mining:

![XMRig Running](img/xmrig-running-pool-2.png)

# Checking stats
You can check your stats, payouts etc on the pool website. How exactly depends on the pool you've chosen - for letshash.it, click "Your stats" tab, and paste your wallet address under "Worker stats & Payment history", and press Lookup. You might need to let miner run for a little bit to see anything.