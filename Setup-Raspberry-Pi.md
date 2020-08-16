# Installation of Spectrecoin Raspberry Pi Image

- Download latest Raspi image from [Spectrecoin release area](https://spectreproject.io/index.html#downloads).
- Use a tool like [Etcher](https://etcher.io/) to flash the image to an SD card
- Put SD card into your RaspberryPi and boot it up
- Login to your Raspi using ssh and a tool like [PuTTY](https://www.putty.org/) or
[MobaXTerm](https://mobaxterm.mobatek.net/)
  - Username: ```pi```
  - Password: ```raspberry```
- Start UI by typing ```ui```. This might take a while on the first run because
the daemon is synchronizing the blockchain.

## Useful cmdline commands:

  ```
  wallet-status     # Show if wallet is running or not
  wallet-stop       # Stop wallet
  wallet-start      # Start wallet
  ui                # Start Shell-UI
  ```

**Important: Stop the daemon before powering down your Raspberry Pi! Otherwise you might end up with a corrupted
blockchain which must be resynchronized.**

# Replace `wallet.dat` with different one

You can easily replace the `wallet.dat` file on the raspberry pi with
another one. A common usecase i. e. is, if you created a wallet using
seed words and want to stake on this wallet. To do so, you need to
perform the following steps:

## Determine the IP of your raspberry pi

If you not already know the IP of your Raspi, you need to login on your
Internet router and check the list of connected devices. Find the Raspi
there and note it's IP address

## Stop wallet on the Raspi

Login on the Raspi using ssh and issue the cmd `wallet-stop`. You can
check with `wallet-status`, if the wallet is really stopped.

## Mouse user? WinSCP!

If you're on Windows, you could use a tool like [WinSCP](https://winscp.net/eng/download.php)
for easy access and modification of you Raspi.

Install the tool with default settings or tweak them if you like. After
this is done, create a new session using the noted Raspi IP from the
previous step and username `pi`:

![WinSCP new connection](images/WinSCP-10.png)

If you connect now, you will see the content of `pi`'s home directory
probably like this:

![No hidden files visible](images/WinSCP-20.png)

If you can't see the folder `.spectrecoin`, you need to enable visibility
of hidden files. To do so, go to `Options > Preferences`, there to
`Panels` and activate option `Show hidden files`:

![No hidden files visible](images/WinSCP-30.png)

After that, you should see the hidden folder `.spectrecoin`:

![No hidden files visible](images/WinSCP-40.png)

## Replace `wallet.dat`

To replace the current `wallet.dat` file with a different one, open the
folder `/home/pi/.spectrecoin/` on the *right* WinSCP panel.

Open the location of the `wallet.dat` file you want to use on the *left*
WinSCP panel. If you want to use the file from an existing Spectrecoin
installation, the location is `C:\Users\<your-username>\AppData\Roaming\SpectreCoin\`

**Before copying over from the left panel (local machine) to the right
panel (your Raspi), make sure that both wallet's are really stopped!**

Select `wallet.dat` on the *left* panel, drag it with the Mouse to
the right panel and release it there. Now hit `OK` to copy it to the
remote machine.

![No hidden files visible](images/WinSCP-50.png)

You might get a warning because there is already a `wallet.dat` file
existing on the remote side. If you're setup a new Raspi, you can
overwrite the existing file. Otherwise you should double check if it is
ok to overwrite or not.

## Backup `wallet.dat`

To create a backup of `wallet.dat`, you can perform the same steps as
written above but instead of selecting `wallet.dat` on the *left* panel,
select the one on the *right* panel and drag it to the left panel. So
the copy step will copy from the remote machine (your Raspi) to the
local machine.