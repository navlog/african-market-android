# OKA Blockchain: main network files

The programs and the source code of the OKA Blockchain main network, as offered on the
Miner page of the African Market website. OKA is the new name of Afrik Blockchain and
Afrik Coin (AFK): the chain, the coins, the wallets and their 25 words are the same. The main
network has run since 21 December 2026. Its addresses still start with af.

**No promises.** There is no OKA pool on the main network yet. Nobody here promises a price,
an income or a return.

| File | What it is |
|---|---|
| `oka-miner-windows-x64.zip` | OKA Miner 1.4 for Windows 10 and 11. On the main network it mines on your own node, at 127.0.0.1:47081 |
| `oka-blockchain-mainnet-linux-x64.tar.gz` | The node, the wallet (OKA App), the miner and the OKA Pool for Ubuntu 24.04, also inside Windows as WSL |
| `oka-wallet-windows-x64.zip` | OKA Wallet 1.2 for Windows 10 and 11, main network. It reads the chain through an OKA node, for example the Linux package's inside WSL, at 127.0.0.1:47081 |
| `oka-blockchain-mainnet-source.zip` | Source code of the chain, built from Monero 0.18.5.5, of the OKA Pool, built from monero-pool (both BSD 3-Clause licence), and of OKA Wallet for Windows |
| `oka-miner-source.zip` | Source code of the miner, built from XMRig 6.27.0 (GPL version 3) |

Each package holds a README with its own steps.

## SHA-256 fingerprints

Compare the fingerprint of the file you downloaded before you open it.

```
9845ab976ef7485355f4e5a3b694b9de960e846c641fdd24d9303c0bffa6a5e0  oka-miner-windows-x64.zip
a4df169e0c0fdfd944f5a3a0c053ce13aaf2a582b45fc84f684308a0190ea70e  oka-blockchain-mainnet-linux-x64.tar.gz
8e36317e6af05e3eaff6afb2c8c2396e789f72b360311a8d6c722a0c19371f13  oka-wallet-windows-x64.zip
4ef5c675083f6c91b11870fbc21a84909b3e6d27a90efa97c52698f46e3cef66  oka-blockchain-mainnet-source.zip
95da98b9e461d4383d4c8f51fa348c5703434fe8cfece4e71f41081820a374ea  oka-miner-source.zip
```

On Windows: `certutil -hashfile oka-miner-windows-x64.zip SHA256`. On Linux: `sha256sum <file>`.

Antivirus programs warn about every coin miner, and about this one too.

Built by the OKA Blockchain developers.
