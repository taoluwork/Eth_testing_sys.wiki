#edited by Landry, added by Tao

Guide to deploying and interacting with smart contract using `geth`

1. run `truffle init` in an empty directory
2. create a `genesis.json` file as seen below and put `BCAI.sol` file into the newly created `contract` directory
```
{
  "config": {
    "chainId": 58342,
    "homesteadBlock": 0,
    "eip155Block": 0,
    "eip158Block": 0
  },
  "nonce": "0x0000000000000033",
  "timestamp": "0x0",
  "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "gasLimit": "0x8000000000",
  "difficulty": "0x100",
  "mixhash": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "coinbase": "0x3333333333333333333333333333333333333333",
  "alloc": {}
}
```
3. open terminal and `cd` into your truffle directory
4. run `geth --datadir ./ init genesis.json` 
5. run `geth --datadir . --networkid 58342 --rpc --bootnodes enode://51924e9f3d2c4688ccd73a5ee734ad09ea379eb003885489b7be9f8e623dde5d9a57b3013205b03c4a95641307703b393538b0bf8c9ede3603583ab5a672f90f@130.39.223.42:30301`
6. let this terminal continue to run, open new terminal and `cd` into truffle directory again
7. run `geth --rpc attach geth.ipc` to create an interactive geth console
8. in this console run `miner.start(1)` to start collecting ether to your `eth.coinbase` account and then `var abi=` and paste the contract's abi into the window. then run `personal.unlockAccount(eth.coinbase, 'password', 20000)
9. open a third terminal, `cd` into the truffle directory and run `truffle migrate` and look for the output below
```
$ truffle migrate 
Using network 'development'.

Running migration: 1_initial_migration.js
  Replacing Migrations...
  ... 0xe4b29d90c29ada898bcbef1a81a35715463177df221c2d405abec504d0b78f1d
  Migrations: 0x52303fb7e0d20875a9a1c93c8e256ac056a8501b
Saving successful migration to network...
  ... 0x481bf9e34f56259f3dd83c4b47153cacf17bd1c1b7ea9ea2bf7011584a68f057
Saving artifacts...
Running migration: 2_deploy_contract.js
  Replacing TaskContract...
  ... 0xd84eb7f94b4320d2ebee2e0e35c978b08c830e2f27c34333ba47cf02c5903813
  TaskContract: 0x7d1b7564b58f0ee82021befa3e08cd7dfcdbfc93
Saving successful migration to network...
  ... 0xb207e79858b98f063511b31f3aa3e87834ae8d304c902799378b267fea0a2b7e
Saving artifacts...
```
10. find and copy the line `TaskContract: 0x7d1b7564b58f0ee82021befa3e08cd7dfcdbfc93` to get the deployed contracts address
11. back in the interactive geth console window run `var myContract = web3.eth.contract(abi)`
12. next run `var instance = myContract.at('0x7d1b7564b58f0ee82021befa3e08cd7dfcdbfc93')`
13. now the contract can be interacted with via the `instance` object created and the contract's API

EXAMPLE INTERACTION
--Applying eth.coinbase to be a provider and then requesting a task from eth.coinbase--

1. run `instance.startProviding(100,100,100, {to:'0x7d1b7564b58f0ee82021befa3e08cd7dfcdbfc93', from:eth.coinbase, gas:30000000000})`
2. check that the provider was accepted by running `instance.numProviders()` and check that it returns `1`
3. run `instance.requestTask(100,100,100, {to:'0x7d1b7564b58f0ee82021befa3e08cd7dfcdbfc93', from:eth.coinbase, value: 1000, gas:30000000000})` and look for the fullhash that is returned `0xf112fc88c73208381d0ab76c2cd7523ac5f08858f00cbb9a08e55edd4594555e`
4. to check that the task requestor was paired with the provider we must check that an event was emitted. To do this run `eth.getTransactionReceipt('0xf112fc88c73208381d0ab76c2cd7523ac5f08858f00cbb9a08e55edd4594555e')` and look to see if there is anything in the `logs: []` section of the returned transaction data as fgllows
```
eth.getTransactionReceipt('0xf112fc88c73208381d0ab76c2cd7523ac5f08858f00cbb9a08e55edd4594555e')
{
  blockHash: "0x667f4b55e43627920a3b897e358d7aced2a8d319ae60dc7eac6d9d29afc1a50b",
  blockNumber: 336,
  contractAddress: null,
  cumulativeGasUsed: 197963,
  from: "0x077b3db57067b121acd864e2b8d3d9a6ca5c3754",
  gasUsed: 197963,
  logs: [{
      address: "0x7d1b7564b58f0ee82021befa3e08cd7dfcdbfc93",
      blockHash: "0x667f4b55e43627920a3b897e358d7aced2a8d319ae60dc7eac6d9d29afc1a50b",
      blockNumber: 336,
      data: "0x000000000000000000000000077b3db57067b121acd864e2b8d3d9a6ca5c37540000000000000000000000000000000000000000000000000000000000000000",
      logIndex: 0,
      removed: false,
      topics: ["0xd27799747ac545ab402d86e974399e4a67c184723543c040feada7d7f9754077"],
      transactionHash: "0xf112fc88c73208381d0ab76c2cd7523ac5f08858f00cbb9a08e55edd4594555e",
      transactionIndex: 0
  }],
  logsBloom: "0x00000000000000000000000000000000000000000000000004000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000400000000000000000000100000000000000000000000000000000000000000000000000800000000000000000000000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000000000000000000020",
  root: "0x97c4c6bbb1f79953057ccf1200d45cc197eb3a256cfc2fec4c1f20313a632685",
  to: "0x7d1b7564b58f0ee82021befa3e08cd7dfcdbfc93",
  transactionHash: "0xf112fc88c73208381d0ab76c2cd7523ac5f08858f00cbb9a08e55edd4594555e",
  transactionIndex: 0
```
as seen, the event is recorded and thus the pairing was successful