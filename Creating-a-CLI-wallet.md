This guide shows how to create your WSBC wallet and sync it with the network.

# Creating a new wallet
## Download wallet software
First, you need to download the wallet files. You can find your latest release [here](https://github.com/wsbc-coin/wallstreetbets/releases). Download the ZIP file according to your OS - there should be one for Windows and one for Linux.  Once downloaded, extract it where you want to keep it.

> Note: Your antivirus might complain and mark it as potential threat. This is to be expected, but you can safely add it to exclusions list - AVs are set to mark any mining software as potential threat.

## Download bootstrap
You want your local daemon to be synced, but to reduce the sync time a bit and avoid potential locks around block 3601, we suggest you download bootstrap. You can download bootstrap from the following:

_**Torrent**_:
- [downloads/wsbc-bootstrap.torrent](downloads/wsbc-bootstrap.torrent) (thanks to *jeffjeffdejeffjeff#0531* for upload)

_**Direct Download**_:
- https://www.mediafire.com/file/18f6eiberl2pxr1/wsbc-bootstrap.rar/file
- http://downloads.x-delegate.io/
- https://mega.nz/file/3kwyGbpQ#5om1mdHAb2iWzZt495fhlA3mcGsXb0SXwjaz89z7V2g *Note: Mega has a download limit of 5gb within approx. 7 hours.*
- https://cloud.189.cn/t/iUZnemj2Qrym *Note: password is `7aoa`.*

Once downloading has finished, you should extract the contents to your blockchain directory. On Windows it's `%ProgramData%/wallstreetbets/lmdb/`. If that directory doesn't exist for you yet, create it before extracting. *Note: there should be no other folders inside of `lmdb` - only .mdb files.*

## Run daemon
Now it's time to run your daemon. Go to where you extracted your downloaded Wallet, and run `wallstreetbetsd.exe`. The daemon will start synchronizing automatically, but it can take a few hours. Once it finishes, it'll let you know:
![Daemon Syncing Finish](img/daemon-sync-1.png)

Daemon needs to be running for your wallet to work, but you do not need to wait for syncing to finish. However, until it's finished, you can't solo mine, make transactions or see your current balance.

## Creating the wallet
Once daemon is running, run `wsbc-wallet-cli.exe`. It'll ask for wallet file name - you can name it however it makes sense for you. Type in the name, and press enter.  
Then, it'll ask for confirmation. Type in "Y" and hit enter again.  
Next, it'll ask for wallet file password. Type in your secure password and hit enter - don't worry, it'll not be shown, it'll appear blank but it'll be there. *Note: keep this password private, and note it in your passwords manager!*  
Now you'll need to confirm your password. Type in the password again and hit enter.  
Now it'll ask you for your language. Type whichever you want - I used 1 for English.

After following these steps, your wallet will be created. But there are a few things you should really do:
1. The wallet will display 25 words in 3 lines, just before a line of stars (\*\*\*\*). This is your seed phrase. Make sure you note it down, as it can be used to recover your wallet file if you lose it. Also make sure to keep it private, this phrase grants full access to your wallet to anyone who has it! Treat it like if it was a password to your bank account!
2. Type in "address" in the window, and hit enter. It'll display your wallet address - it'll look something like `WSBCoi49zGKCTWL8XHw3o2BedmzTXKrJrFXXoXnF5daoJmPw8j3uRsnBAwEmqd8rbYE7DX9Xx6vaFgBWVSYTsRgzPr6kC6zGE5R`. If you opened wallet with PowerShell, you can copy it - otherwise just note it down somewhere. This address will be needed if you want to buy or mine any WSBC.
3. Make backups of the generated `<wallet-name>` and `<wallet-name>.keys` files.

# Opening existing wallet
To open existing wallet, ensure that `<wallet-name>` and `<wallet-name>.keys` files are in the same directory as your `wsbc-wallet-cli.exe`, and that daemon is running. Then open `wsbc-wallet-cli.exe` and simply type in your wallet file name, and then the password.

# Next steps
Now that your wallet is created, you can mine on a pool or solo. Once both daemon and wallet finish syncing, you should be able to also see your current balance and make transactions.
- [Pool Mining](WSBC-CLI-Mining-(Pool))
- [Solo Mining](WSBC-CLI-Mining-(Solo))