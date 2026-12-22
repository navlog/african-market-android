# Afrik Blockchain: main network files

The programs and the source code of the Afrik Blockchain main network, as offered on the
Afrik Miner page of the African Market website. The main network has run since
21 December 2026. Its addresses start with af.

**No promises.** There is no Afrik pool on the main network yet. Nobody here promises a price,
an income or a return.

| File | What it is |
|---|---|
| `afrik-miner-windows-x64.zip` | Afrik Miner 1.3 for Windows 10 and 11. On the main network it mines on your own node, at 127.0.0.1:47081 |
| `afrik-blockchain-mainnet-linux-x64.tar.gz` | The node, the wallet (Afrik App), the miner and the Afrik Pool for Ubuntu 24.04, also inside Windows as WSL |
| `afrik-wallet-windows-x64.zip` | Afrik Wallet 1.1.1 for Windows 10 and 11, main network. It reads the chain through an Afrik node, for example the Linux package's inside WSL, at 127.0.0.1:47081 |
| `afrik-blockchain-mainnet-source.zip` | Source code of the chain, built from Monero 0.18.5.5, of the Afrik Pool, built from monero-pool (both BSD 3-Clause licence), and of Afrik Wallet for Windows |
| `afrik-miner-source.zip` | Source code of the miner, built from XMRig 6.27.0 (GPL version 3) |

Each package holds a README with its own steps.

## SHA-256 fingerprints

Compare the fingerprint of the file you downloaded before you open it.

```
dfed55166b8c55a0b1bc0eb5799b954ff07c961bab2b51d311e6375225cd5fa3  afrik-miner-windows-x64.zip
f5bf56e9962c85205c16b8332eb9b545e9e21a7344ec93246e014115d0413bb2  afrik-blockchain-mainnet-linux-x64.tar.gz
c0dcef372ec0d55d141e5a9d420b94223d1216966dce7d366790edd998c9cabf  afrik-wallet-windows-x64.zip
5655dcfaeef0ad5f8360df767694a385a7066e0cd13f9f8ffb0faca2d7b57874  afrik-blockchain-mainnet-source.zip
f9140e4fbf045989b3cda240a0dfd0c2defa32534f10745993dcc3d0d09dd1fe  afrik-miner-source.zip
```

On Windows: `certutil -hashfile afrik-miner-windows-x64.zip SHA256`. On Linux: `sha256sum <file>`.

Antivirus programs warn about every coin miner, and about this one too.

Built by the Afrik Blockchain developers.
