This guide explains how to mine WSBC fully solo.  
Do note that solo mining is luck based and very hashrate-dependant, so if you don't have a powerful mining rig, do consider [joining a pool](WSBC-CLI-Mining-(Pool)) instead.

### Pre-requisites
This guide assumes you have your wallet address, and wallet files downloaded. If you don't, see [Creating a CLI wallet](Creating-a-CLI-wallet).

Note that deamon needs to be running and fully synced for solo mining, but wallet can be shut down.

# Mining using Daemon only
You can mine using CPU with Daemon only.

Wait for Daemon sync to finish, and then type in `start_mining <your-wallet-address> <threads>`. For example, if your wallet address is `WSBCoi49zGKCTWL8XHw3o2BedmzTXKrJrFXXoXnF5daoJmPw8j3uRsnBAwEmqd8rbYE7DX9Xx6vaFgBWVSYTsRgzPr6kC6zGE5R` and you have a 6-core CPU, you can type in:
```bash
start_mining WSBCoi49zGKCTWL8XHw3o2BedmzTXKrJrFXXoXnF5daoJmPw8j3uRsnBAwEmqd8rbYE7DX9Xx6vaFgBWVSYTsRgzPr6kC6zGE5R 6
```
![Mining via Daemon](img/daemon-running-solo-1.png)

You can also use `show_hr` and `hide_hr` commands to enable displaying of your current hashrate.

![Switching Daemon Hashrate display](img/daemon-hashrate-solo-1.png)

To stop mining, use `stop_mining` command.

# Mining using XMRig
XMRig is a popular miner that supports mining WSBC. You can download it from its [GitHub Releases](https://github.com/xmrig/xmrig/releases) - pick the correct zip file for your system, and extract it where you please.

> Note: Your antivirus might complain and mark it as potential threat. This is to be expected, but you can safely add it to exclusions list - AVs are set to mark any mining software as potential threat.

## Updating batch/shell file
You can run XMRig directly from terminal, but let's prepare a batch/shell file to make it less tedious. On windows it comes with `start.cmd` file by default, on Linux you'll need to create a new file. Either way it will need to be updated, so open with your favourite text editor, like Notepad.

Once opened, you need to edit the file to be as follows:
```bash
cd <xmrig-folder>
xmrig -a rx/arq -o 127.0.0.1:17762 -u <your-wallet-address> --daemon
```
For example:
```bash
cd C:/xmrig
xmrig -a rx/arq -o 127.0.0.1:17762 -u WSBCoi49zGKCTWL8XHw3o2BedmzTXKrJrFXXoXnF5daoJmPw8j3uRsnBAwEmqd8rbYE7DX9Xx6vaFgBWVSYTsRgzPr6kC6zGE5R --daemon
```

> Tip: you can also add ` --cuda` if you want to mine with your Nvidia GPU as well as CPU!

Once done, save the file.

### Alternative: config file
XMRig supports storing config in a JSON file, which allows for much richer configuration.

You can edit `config.json` file and find "pools" array. There, you can specify configuration as follows:
![XMRig JSON Config Example](img/xmrig-config-solo-1.png)

Once done, save the file.

### Other config
XMRig has really extensible configuration - see [XMRig docs](https://xmrig.com/docs/miner/config) for more info!

## Run XMRig
Now you can run XMRig. Right click either `start.cmd` or `xmrig.exe` (depending on how you configured it) and select "Run as Admin" (running as admin improves hashrate with this algorithm).  
XMRig should now start mining.