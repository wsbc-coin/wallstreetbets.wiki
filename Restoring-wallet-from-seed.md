Sometimes you might need to restore your wallet - whether something broke, or you lost your wallet files, as long as you have your 25-word seed noted securely as recommended in our [creating wallet guide](Creating-a-CLI-wallet#creating-the-wallet).

### Pre-requisites
This guide assumes you have your wallet's 25-word seed, and wallet files downloaded. If you don't have the files, see [Downloading wallet software](Creating-a-CLI-wallet#download-wallet-software).

Note that daemon should also be running when you attempt to restore the wallet.

# Running wallet in restore mode
You need to open terminal/cmd/powershell and navigate to the location where you have your wallet files extracted. To do so, use `cd` command - for example `cd C:/wsbc`.

Once there, start wallet with `--restore-deterministic-wallet` command.  
CMD example: `wsbc-wallet-cli --restore-deterministic-wallet`  
Terminal/PowerShell example: `.\wsbc-wallet-cli --restore-deterministic-wallet`.

## Providing data
Now the software will ask you for a few things:
1. File Name - type in name for your wallet file. It can be anything, so use a name that makes sense to you
2. Seed - type/paste in your 25-word seed. *Note: ensure all of your seed is in one line.*
3. Seed Offset - if you're unsure, just hit enter.
4. Wallet File Password - a password to open the wallet. It doesn't need to be the same as when the wallet was created.
5. Confirm Password - type the password again and hit enter.

# Getting seed from wallet file
If you didn't save the seed when creating the wallet (bad you!), don't worry - you can still get it if you have your wallet file and remember the password.

To do so, open your wallet as you normally would (see [instructions](Creating-a-CLI-wallet#opening-existing-wallet) if you don't know how).  
Once wallet opens and finishes refreshing, type in `seed` command. Once you do, it'll ask you to enter password again.

Once you enter the password, the wallet will display your 25-word seed. Make sure you note it down this time! Also make sure to keep it private, this phrase grants full access to your wallet to anyone who has it! Treat it like if it was a password to your bank account!