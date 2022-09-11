
As described [here](https://docs.substrate.io/fundamentals/consensus/), Substrate splits the requirement to reach consensus into two separate phases:
- **Block authoring** is the process nodes use to create new blocks.
- **Block finalization** is the process used to handle forks and choose the canonical chain.

We use **aura** (*Authority-based round-robin scheduling*) and **grandpa** (*GHOST-based Recursive Ancestor Deriving Prefix Agreemen*) as the block authoring and block finalization mechanism respectively.

Therefore, for each node we need to create keys for the aura and grandpa consensus respectively, as well as a public-private key pair that enables P2P communication between the nodes.

# Key generation

We use the [subkey](https://docs.substrate.io/reference/command-line-tools/subkey/) command line tool for the key generation.
`cd` into the `codetalks-node` directory and execute the following commands.

### 0. Choose a node name and a node password

You are free to choose.

### 1. Create a public-private key pair for P2P communication between Substrate nodes
Run
```bash
# creates a public-private key pair for P2P communication
subkey generate-node-key
```
Example output:
```bash
12D3KooWJRwiKyxpCQ7aXfr2VLSSQw3UGSAPJ4Pc7Qm6jCjQddmT
eea71652ad5140fa8f217984449ccfd9f6a27b916997a81beb0712d083a7aa3e
```

### 2. Generate a key pair for the aura consensus
Run
```bash
# generates a key pair with an sr25519 signature scheme
subkey generate --password "keys-for-aura-consensus"
```
Example output:
```bash
Secret phrase:       april element twin delay live forum cactus stumble excuse ostrich jacket follow
  Network ID:        substrate
  Secret seed:       0x04eb213656bf30d5057a9d7fa8c4e7338c8fea91855c34783d80298c52106677
  Public key (hex):  0x56e7990195bd704c8bf31776ec8b92a9dddbc7ee11865471b5122df5ef221564
  Account ID:        0x56e7990195bd704c8bf31776ec8b92a9dddbc7ee11865471b5122df5ef221564
  Public key (SS58): 5E2emrR3rJKzH9CrQ8yMs6GCAu2AScZTG82MVnKikzKqM95z
  SS58 Address:      5E2emrR3rJKzH9CrQ8yMs6GCAu2AScZTG82MVnKikzKqM95z
```

### 3. Generate a key pair for the grandpa consensus
Run
```bash
# generates a key pair with an ed25519 signature scheme
subkey generate --scheme ed25519 --password "keys-for-grandpa-consensus"
```
Example output:
```bash
Secret phrase:       peace payment climb rebel mercy basket spot huge vicious banana grace catch
  Network ID:        substrate
  Secret seed:       0x7b2f5653cb76c040b3e003026e8db4c3a6e8480096dd094970a17320d278f1e3
  Public key (hex):  0x8a789950f939b53f63cef43d4800778c1ff474ad497185f448d795151db4dd77
  Account ID:        0x8a789950f939b53f63cef43d4800778c1ff474ad497185f448d795151db4dd77
  Public key (SS58): 5FCGHoquZgkzNkPZq9NhJHAmy6DvpGLAyhX39V2TwJzQQ2Hw
  SS58 Address:      5FCGHoquZgkzNkPZq9NhJHAmy6DvpGLAyhX39V2TwJzQQ2Hw
```


# Results

The generated key pairs used in the [codetalks-node](https://github.com/krystian-gaus/codetalks-node) are summarized  [here](https://github.com/krystian-gaus/codetalks-node/wiki/Generated-key-pairs).