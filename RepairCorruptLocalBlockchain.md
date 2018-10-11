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
into Spectrecoin data directory. Details are documented [right there](https://github.com/spectrecoin/spectrecoin-blockchain-bootstrap/blob/master/README.md).
