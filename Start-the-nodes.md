For **each node** to be started, do the following:
1. Copy both template files in the [`node/chain-specs/scripts/template`](https://gitlab.com/kgaus/codetalks-node/-/tree/main/node/chain-specs/scripts/template) directory to the [`node/chain-specs/scripts/distributed`](https://gitlab.com/kgaus/codetalks-node/-/tree/main/node/chain-specs/scripts/distributed) directory.
2. Rename the files if necessary.
3. Modify the files according to the [generated key pairs](https://gitlab.com/kgaus/codetalks-node/-/wikis/Generated-key-pairs).
4. First run the _store-node-keys_ script and then the _start_node_ script.

### Example
Compare the templates
- [a-store-node-keys.sh](https://gitlab.com/kgaus/codetalks-node/-/blob/main/node/chain-specs/scripts/template/a-store-node-keys.sh),
- [b-start-node.sh](https://gitlab.com/kgaus/codetalks-node/-/blob/main/node/chain-specs/scripts/template/b-start-node.sh)

with their corresponding modified files
- [1a-store-node01-keys.sh](https://gitlab.com/kgaus/codetalks-node/-/blob/main/node/chain-specs/scripts/distributed/1a-store-node01-keys.sh),
- [1b-start-node01.sh](https://gitlab.com/kgaus/codetalks-node/-/blob/main/node/chain-specs/scripts/distributed/1b-start-node01.sh)

respectively.