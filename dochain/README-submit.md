# DO Chain registry submission

The mainnet chain ID is `Do-Chain`. The [release repository](https://github.com/Do-Chain/dochaind-releases) distributes tagged Linux x86-64 binaries. It does not contain the daemon source. The executable requires the matching Wasm library.

- [Release manifest and checksums](https://www.do-chain.com/binaries/release.json)
- [Mainnet genesis](https://www.do-chain.com/genesis.json)
- [Native assets and DOUSD contract](https://www.do-chain.com/assets.json)
- [Runtime versions](https://www.do-chain.com/lcd/cosmos/base/tendermint/v1beta1/node_info)

Before submitting upstream, verify the signing client against both published RPC domains, confirm the coin type with wallet maintainers, and confirm a public seed or persistent peer with operators. The archive uses a local P2P listener. Snapshot distribution and automated validator installation remain paused during migration.
