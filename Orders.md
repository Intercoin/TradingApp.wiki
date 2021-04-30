## Orders and DApp

Sometimes, users will want to make orders that will be executed on their behalf in the future, when certain conditions are met.
For example, the price of a token pair ABC-DEF reaches or exceeds a certain level. These orders are submitted through the DApp interface and stored on the blockchain. The interface resembles a UniSwap interface, but with an editable price row:

```
[ 2        ]     [ETH    v]
[ 0.00592  ] (v) [+20%   v]
[ 337.83   ]     [COOL   v]

Tolerate Slippage: [2%  v ]
Total:           2.01 ETH
[ ALLOW COOL ] [ SWAP ]
```

Normally the middle `<select>` would be MARKET but can allow values like +20%, -20%, etc.  or the user can edit the price directly.

When the user selects anything other than a MARKET order, the SWAP button becomes SCHEDULE.

## On-Chain Smart Contract

The SCHEDULE button deducts the amount needed to execute the trade, plus some additional for slippage (which should be larger by default, because the amount of slippage in the future may be unknown) and additional gas. The result will be stored as an Order in a smart contract, along with sending tokens to this smart contract, so there is no need to "ALLOW" the contract to spend the ERC20 on *your* behalf in that case, because it already owns it. (**However, note that this system won't work well for tokens which charge a fee on every transfer. We may need presigned transactions there**)

To accomplish this, we deploy a smart contract factory that creates instances of `TradingOrderContract` for ABC-DEF (similar to how UniSwap Router creates Liquidity Pools using smart contracts for each token pair). Each `TradingOrderContract` is able to receive tokens on order, and have a standard set of methods, such as `limitBuy`, `limitSell`, `stopBuy` and `stopSell`. It will allow users to set and cancel `Order` which are stored in a mapping, and emit events which external nodes will listen to.

## Off-Chain Nodes

The `TradingOrderContract` has have a mapping `orders[price] => struct Order` which stores the orders, which the users submitted through the dapp. There are going to be many off-chain nodes running the Intercoin software, listening to the smart contract emit events. These nodes can even be written in plain Javascript and Web3 and running inside a browser. Nodes are supposed to record events emitted by the `TradingOrderContracts` they are listening to (which could be some or all) and then monitor the `LiquidityPools` for those prices. They are responsible for triggering the methods and thereby earning Intercoin tokens.

Off-chain, 

## Storing Orders

 and a sorted linked list of sorted linked lists, as follows: `orderPrices[priceBucket][]` (strings?) which can be searched to find the `orders` in that price. Every time a new Order is submitted, it is added to `orderPrices` in the right priceBucket, and within that bucket, it is added to the linked list of prices. The prices are used (as strings) to look up the orders in the mapping.

