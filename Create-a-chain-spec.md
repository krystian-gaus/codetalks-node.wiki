There are two ways to create the chain specification, either [hard coded](https://docs.substrate.io/main-docs/build/chain-spec/#storing-chain-specification-information) in the [`chain_spec.rs`](https://github.com/substrate-developer-hub/substrate-node-template/blob/main/node/src/chain_spec.rs) or via a [JSON file](https://docs.substrate.io/main-docs/build/chain-spec/#providing-the-chain-specification-to-start-a-node). Conventionally, a [chain specification file is stored directly in the source code](https://docs.substrate.io/reference/how-to-guides/basics/customize-a-chain-specification/#publish-the-raw-chain-specification), partly because its creation is non-deterministic. According to this convention, [various chain specifications reside in the Polkadot project](https://github.com/paritytech/polkadot/tree/master/node/service/chain-specs)..

We follow the conventional JSON approach.

# Create a chain specification JSON file

### 1. Export the local chain specification into **`codetalks-testnet-plain.json`**
```bash
./target/release/node-template build-spec --disable-default-bootnode --chain local > ./node/chain-specs/plain/codetalks-testnet-plain.json
```
### 2. Modify the **`codetalks-testnet-plain.json`**
The fields
- `name`,
- `id`,
- `telemetryEndpoints`

can be set arbitrarily. The fields
- `bootnodes`,
- `palletAura`,
- `palletGrandpa`,
- `palletBalances`,
- `palletSudo`

need to be set according to the [generated key pairs](https://github.com/krystian-gaus/codetalks-node/wiki/Generated-key-pairs).

Example snippet:
```bash
  "name": "code.talks testnet",
  "id": "codetalks_testnet",
  "chainType": "Local",
  "bootNodes": [
    "/ip4/<HOST_IP>/tcp/30333/p2p/<NODE_PEER_IDENTIFIER>"
  ],
  "telemetryEndpoints": [
    [
      "wss://telemetry.polkadot.io/submit/",
      0
    ]
  ],
```

Feel free to visit [Substrate's custom chain specification](https://docs.substrate.io/tutorials/get-started/trusted-network/#create-a-custom-chain-specification) tutorial and [Polkadot's chain specs](https://github.com/paritytech/polkadot/tree/master/node/service/chain-specs) for more insights.

### 3. Convert the `codetalks-testnet-plain.json` into the raw chain specification `codetalks-testnet.json`
```bash
./target/release/node-template build-spec --chain=./node/chain-specs/plain/codetalks-testnet-plain.json --raw --disable-default-bootnode > ./node/chain-specs/codetalks-testnet.json
```