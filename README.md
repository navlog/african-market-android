# OKA Blockchain: main network files

The programs and the source code of the OKA Blockchain main network, as offered on the
Miner page of the African Market website. Its coin is OKA Coin. The main network has run
since 21 December 2026. Its addresses still start with af.

**No promises.** There is no OKA Coin pool on the main network yet. Nobody here promises a
price, an income or a return.

| File | What it is |
|---|---|
| `oka-miner-windows-x64.zip` | OKA Coin Miner 1.5 for Windows 10 and 11. On the main network it mines on your own node, at 127.0.0.1:47081 |
| `oka-blockchain-mainnet-linux-x64.tar.gz` | The node, the wallet (OKA Coin App 1.2.4), the miner and the OKA Coin Pool for Ubuntu 24.04, also inside Windows as WSL |
| `oka-wallet-windows-x64.zip` | OKA Coin Wallet 1.3 for Windows 10 and 11, main network. It reads the chain through an OKA Coin node, for example the Linux package's inside WSL, at 127.0.0.1:47081 |
| `oka-blockchain-mainnet-source.zip` | Source code of the chain, built from Monero 0.18.5.5, of the OKA Coin Pool, built from monero-pool (both BSD 3-Clause licence), and of OKA Coin Wallet for Windows |
| `oka-miner-source.zip` | Source code of the miner, built from XMRig 6.27.0 (GPL version 3) |

Each package holds a README with its own steps.

## SHA-256 fingerprints

Compare the fingerprint of the file you downloaded before you open it.

```
506ffa81ae11d761813e516214245b3ef9ff571fb92471b20f5a9ac00c657f02  oka-miner-windows-x64.zip
7e913e7c88b51945f9288dbd85ad5d178f66582d333b89ba2b9f8974a642e9c0  oka-blockchain-mainnet-linux-x64.tar.gz
2d44b3e0939571be97a5ab7444440f7b29ebfbc8a5201384a237b20383428e82  oka-wallet-windows-x64.zip
2fce3ae7788b30f32317507753e2a8a4c1f46efadb87bbb108be6f5e8c75711b  oka-blockchain-mainnet-source.zip
621332ac6f9734c6bb863b6e0a64e01e0b5cbad505769fa82d7cb025be6818c6  oka-miner-source.zip
```

On Windows: `certutil -hashfile oka-miner-windows-x64.zip SHA256`. On Linux: `sha256sum <file>`.

Antivirus programs warn about every coin miner, and about this one too.

Built by the OKA Blockchain developers.
