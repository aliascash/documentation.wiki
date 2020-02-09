# Wallet is not starting i. e. after power outage, what can I do?

- Remove everything on Spectrecoin data directory except the file ```wallet.dat```.
and (if existing) ```spectrecoin.conf```. The file ```wallet.dat```is is your personal
wallet and must stay there.
  - Data directory Windows: ```%appdata%\Spectrecoin\```
  - Data directory Mac OSX: ```/Users/<USERNAME>/Library/Application Support/Spectrecoin/```
  - Data directory Linux: ```~/.spectrecoin/```
- If you have a fast internet connection a/o want to rebuild the whole chain from
scratch, just start the wallet.
- If you have a slow internet connection a/o want to improve startup speed, download
bootstrapped blockchain archive from Spectrecoin release area and extract it right
into Spectrecoin data directory. Details are documented [right there](https://github.com/spectrecoin/spectrecoin-blockchain-bootstrap-v4/blob/master/README.md).

## Example repair steps for Linux

#### Assumptions:
- The `»` sign marks the cmd prompt. Everything here after this sign is a command, which
  you need to enter on your cmd prompt.
- You're logged in as the user, which is used to run the Spectrecoin daemon. This can
be verified with the command `ls -l ~/.spectrecoind/wallet.dat`, which must give you
output like this:

```
» ls ~/.spectrecoin/wallet.dat
/home/spectre/.spectrecoin/wallet.dat
```

In this case the used account is named `spectre`. On the Raspberry Pi it might be `pi`.

#### Step by step:
- Login to your staking system using your favourite ssh tool
- For safety: Stop daemon again. This depends on your used system. If it's a Raspberry
  Pi using our provided image, you can use `wallet-stop`. On other systems it might be
  something like `systemctl stop spectrecoind` or `sudo systemctl stop spectrecoind`.
- Backup your wallet.dat file using a cmd like this:
  ```
  » cp ~/.spectrecoin/wallet.dat ~/$(date +%Y-%m-%d_%H-%M)-wallet.dat
  ```
  This will create a backup file, where the name is prefixed with a readable timestamp.
  So you can use this command again and again to create multiple backups. But keep in
  mind to stop the daemon before creating wallet backups!
- Optional: Backup your debug.log file using a cmd like this:
  ```
  » mv ~/.spectrecoin/debug.log ~/$(date +%Y-%m-%d_%H-%M)-debug.log
  ```
  This will move the debug log to your home directory with a name which is prefixed
  with a readable timestamp. So with the next start of the daemon, a new log file will
  be created.
- Download bootstrapped blockchain using the proper download URL from our
  [download area](https://spectreproject.io/index.html#downloads). Easiest way is to
  right-click and copy the link and paste it after `wget` command. For the bootstrap
  from 2019-08-02 the cmd looks like this:
  ```
  » wget https://github.com/spectrecoin/spectre/releases/download/4.1.0/Spectrecoin-Blockchain-v4-2020-02-09.zip
  ...
  Spectrecoin-Blockchain-v4-2020-02-09.zip           100%[=======================================>] 698.78M  17.8MB/s    in 46s
  ...
  ```

- Cleanup Spectrecoin working directory by removing all files there except `wallet.dat` and
  `spectrecoin.conf` (if existing):
  ```
  » cd ~/.spectrecoind
  » ls
  ```
  You got a list of files and directories here. Remove all of them except wallet.dat and
  spectrecoin.conf (if existing). This might look like this:
  ```
  » rm -rf blk0001.dat database db.log peers.dat smsgDB tor txleveldb
  ```
- Extract bootstrap archive into Spectrecoind working directory:
  ```
  » cd ~/.spectrecoind
  » unzip ../Spectrecoin-Blockchain-v4-2020-02-09.zip
  ```
  This will extract the required content. Afterwards the directory looks like this:
  ```
  » ls -1 ~/.spectrecoind
  blk0001.dat
  spectrecoin.conf
  txleveldb
  wallet.dat
  ```

We've done! Now you can start the daemon. Of course it will take some time until the daemon
is in sync. This depends on how "old" the bootstap data is or in other words how many new
blocks are already on the blockchain in comparison to the timestamp at which the bootstap
was generated.

If everything works as expected, the downloaded bootstrap archive can be removed:
```
rm -f ~/Spectrecoin-Blockchain-v4-2020-02-09.zip
```

Happy staking!

The Spectrecoin Team
