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
