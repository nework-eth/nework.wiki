Nework implements NeworkToken(NKC) which based Ethereum smart contract. It supports calling by Web3.js.

# APIs

## transfer 

```
...
// connect contract
contract = web3.eth.contract(abi).at(addr)
...
// transfer $value to $toAddr from $fromAddr
contract.transfer.sendTransaction(toAddr, value, {from: fromAddr, gas: gasLimit, gasPrice: gasPrice}, _callback);
... 
```

## Parameters
from: String - The address for the sending account. 
value: Number|String|BigNumber - (optional) The value transferred for the transaction in Wei, also the endowment if it's a contract-creation transaction.
gas: Number|String|BigNumber - (optional, default: To-Be-Determined) The amount of gas to use for the transaction (unused gas is refunded).
gasPrice: Number|String|BigNumber - (optional, default: To-Be-Determined) The price of gas for this transaction in wei, defaults to the mean network gas price.
_callback - (optional) If you pass a callback the HTTP request is made asynchronous.
## Returns
String - The 32 Bytes transaction hash as HEX string.