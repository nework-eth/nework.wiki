Nework implements NeworkToken(NKC) which based Ethereum smart contract. It supports calling by Web3.js.

# APIs

```
...
// connect contract
contract = web3.eth.contract(abi).at(addr)
...
// transfer $value to $toAddr from $fromAddr
contract.transfer.sendTransaction(toAddr, value, {from: fromAddr, gas: gasLimit, gasPrice: gasPrice}, _callback);
... 
```