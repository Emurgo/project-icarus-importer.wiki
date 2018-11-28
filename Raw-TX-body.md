## About
Some time ago we have added a new feature - https://github.com/Emurgo/project-icarus-importer/pull/5

Now importer creates additional column `tx_body` in the `txs` table and then stores there the full raw tx as a byte-sequence. This is the actual transaction that get sent over the network and that contains all the information encoded into it.

This information might be useful or even required for some wallet-features, or at least for debugging.

## Wrapping

Importer is [exposing a web-endpoint](https://github.com/Emurgo/project-icarus-importer/blob/icarus-master/blockchain-importer/src/Pos/BlockchainImporter/Web/Api.hs#L60) where it receives signed, wrapped, and encoded transactions to be broadcasted over the network. Each transaction is wrapped in a special CBOR data-structure and also encoded in BASE64.

After receiving the transaction importer decodes it, unwraps it from the container and then stores it in DB and sends over the network in its raw form.

## Encode back

It might be useful to convert a raw transaction into the Wrapped-BASE64 format again, in order, for example, to debug it with [Cardano-CLI](https://github.com/input-output-hk/cardano-cli).

This JS script might be used for this:
```
let rawTxFromDB = '...';

let wrapped = `82${rawTxFromDB}828200d8185885825840c77dbb0f25b685ecb5b85b63f1ac9742e1f89a03a1156ccf98535e4501c2444e120230284871a6542816c82211340e6522dcfd3d52f26a7ceb8081b5c659724c5840bc8b81c56c5cdf373d2f0b6dc02eaa89cdcb5a0ff6ccfd2868db1ee9b60d6da299fe35aec5f9980486786f7aada8af3e5d853a715645544ec0b17339690a45068200d81858858258408687a81feb0faaa5f0bb4ac20c41368a52b5c6354c68aeeb1b064e08f60793978138b4a017e2f68959ecfa257e2b595e01fbb9b13b38d6505dd99e06da2b2c96584038cd38fe8aa099dbde5b930bcc9321070618406ee6c5a46e785257dd6ca4ecc1e27520888081f324473dbc10ce14b215a4dea9971d530f4b3c11ba5cb04ff304`;

console.log(Buffer.from(wrapped, 'hex').toString('base64'));
```

⚠️ Be sure to copy all the HEX carefully.

Just replace the `...` with the raw transaction from the importer DB. For example, it might looks like this:
`839f8200d818582482582010765b18fbdf12d5c30eb47e1f1d71bc892af4fcc1a6cf646f4df8fc48b1270e00ff9f8282d818584283581c55e532d60317ee31ff0909c5294ece9ec2795bd0018743205a3e9b57a101581e581cca3e553c9c63c5c11bc80f43ca2bdf5a7db21c3ae46ef7664067d9d2001a57e6aa001b000005a28a4f64808282d818584283581cf42416fc94192d3eb96ca53750640d1184a516b1b251104e9e8f7061a101581e581c5174c877950fc2641d758fe146bc52fe11d8f8bedfa9eb32c287ef3a001afc4cba0d1a60ddcbd7ffa0`

Note, that a valid raw tx body (for now) always starts with `839f8200d8185824825820` and ends with `ffa0` (also due to it's underlying CBORed structure).

So if we put this raw tx thru our script we will get:
`goOfggDYGFgkglggEHZbGPvfEtXDDrR+Hx1xvIkq9PzBps9kb034/EixJw4A/5+CgtgYWEKDWBxV5TLWAxfuMf8JCcUpTs6ewnlb0AGHQyBaPptXoQFYHlgcyj5VPJxjxcEbyA9DyivfWn2yHDrkbvdmQGfZ0gAaV+aqABsAAAWiik9kgIKC2BhYQoNYHPQkFvyUGS0+uWylN1BkDRGEpRaxslEQTp6PcGGhAVgeWBxRdMh3lQ/CZB11j+FGvFL+Edj4vt+p6zLCh+86ABr8TLoNGmDdy9f/oIKCANgYWIWCWEDHfbsPJbaF7LW4W2PxrJdC4fiaA6EVbM+YU15FAcJEThICMChIcaZUKBbIIhE0DmUi3P09UvJqfOuAgbXGWXJMWEC8i4HFbFzfNz0vC23ALqqJzctaD/bM/Sho2x7ptg1topn+Na7F+ZgEhnhveq2orz5dhTpxVkVUTsCxczlpCkUGggDYGFiFglhAhoeoH+sPqqXwu0rCDEE2ilK1xjVMaK7rGwZOCPYHk5eBOLSgF+L2iVns+iV+K1leAfu5sTs41lBd2Z4G2issllhAOM04/oqgmdveW5MLzJMhBwYYQG7mxaRueFJX3Wyk7MHidSCIgIHzJEc9vBDOFLIVpN6plx1TD0s8EbpcsE/zBA==`

Note that a valid transaction in Wrapped-BASE64 format always starts with `goOfggDYGFgkglgg`.

## Debug with CLI

[Cardano-CLI](https://github.com/input-output-hk/cardano-cli) might be used to debug transactios. Use [this instruction](https://github.com/input-output-hk/cardano-cli#installation-guide) to download and install the CLI, but note that you migth have to use the nightly channel for installation (if you get errors with the default command), then try this:
```
cargo +nightly install
```

When CLI is installed you can use this command for debugging:
```
echo -n '...' | RUST_BACKTRACE=1 cardano-cli debug decode-signed-tx
```

Just replace `...` with **Wrapped-BASE64** transaction body. For example, if we run our previously converted transaction thru this command we will see this output:
```
inputs(1)
 - input (0) 10765b18fbdf12d5c30eb47e1f1d71bc892af4fcc1a6cf646f4df8fc48b1270e.0 ❌
outputs(2):
 - output (0) DdzFFzCqrhsq2187vBctzYMs1BtdNVx4znCGgZjbyDLtEDsbJGwUsceDK8rGRgi89aHFi8anAAwSoxL6hEYUh5DWCqBgQyNVftpzF8rB 6195663.299712
 - output (1) DdzFFzCqrhtBin9Ty9fQcFkTdXW2NtPjf2CDAWerEPkQbRwdtsgT4bXV2SuyBbBiGJRkTP8SPHMLpryopnk6rtino6YYkUeTmFS6XcmA 1625.148375
```

![](https://i.imgur.com/7B8PRmw.png)

Where the red cross means that witness-validation has failed for this transaction, but this is only because we just hacky appended a bunch of wrong hardcoded witnesses (signatures) to our raw unsigned tx, just in order to be able to use the CLI function.