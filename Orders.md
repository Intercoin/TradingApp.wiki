## Orders and DApp

Sometimes, users will want to make orders that will be executed on their behalf in the future, when certain conditions are met.
For example, the price of a token pair ABC-DEF reaches or exceeds a certain level. These orders are submitted through the DApp interface and stored on the blockchain. The interface resembles a UniSwap interface, but with an editable price row:

```
From:  [ 2.00 (Max)]    [ETH    v]
Price: [ 0.00592  ] (v) [+20%   v]
To:    [ 337.83   ]     [COOL   v]

Tolerate Slippage: [2%  v ]
Total:           2.01 ETH
[ ALLOW COOL ] [ SWAP ]
```

As with UniSwap and PancakeSwap, the [ALLOW COOL] button appears when trying to swap COOL for ETH, if the smart contract was not yet allowed to spend the user's COOL. Otherwise, it doesn't appear.

Normally the middle `<select>` would say MARKET but it can allow values like +20%, -20%, etc.  or the user can edit the price directly.

When the user selects anything other than a MARKET order, or changes the price from the current one, the SWAP button starts saying SCHEDULE instead. It would be used to place an order to potentially be executed in the future.

The SCHEDULE button sets up a transaction that the user can sign, which will prepare an Order for execution. Nothing is deducted from the user's account until the order is executed, but the user would have to make sure to allow the On-Chain smart contract to spend their COOL token and the wrapped gas token (WETH) when the times comes. To make sure the order can be executed in the future, the user should enter the slippage that they are prepared to tolerate *in the future*, as well as the gas price that they are willing to pay *in the future*. This can be done in the subsequent dialog after pressing SCHEDULE.

## On-Chain Smart Contract

On the blockchain, a `TradingOrderFactory` smart contract factory creates instances of `TradingOrderContract` for ABC-DEF token pairs (similar to how UniSwap Router creates Liquidity Pools using smart contracts for each token pair). Each `TradingOrderContract` can receive allowances to spend ERC20 tokens, including WETH. It also has methods such as `addOrder(from, to, amount, struct conditions)` which returns an orderID (emitting an `addOrder` event with the `orderId` as a field), and `removeOrder(orderID)`. This allows users to set and cancel `Order` structs which are stored in a mapping, and emit events which external nodes will listen to.

Besides `addOrder` and `removeOrder`, `TradingOrderContract` instances have an `executeOrder(orderId)` method, which will attempt to execute the orders (using up some gas) but it may revert if the `condition` evaluated on-chain is now false, or if the UniSwap or PancakeSwap reverts the transaction, such as if not enough gas or output tokens (e.g. exceeded slippage). Orders would include things like:

* `address` owner
* tokenIn
* tokenOut
* amountIn
* amountOutMin
* deadline (can be 0, meaning no deadline)
* gasPrice (percent of then-average gas price, as seen by off-chain nodes)
* conditions (can include `priceMin`, `priceMax`, `speedMin`, `speedMax`, `speedDuration`, and other things in the future)

There will be a `checkConditions` method, which will receive the `Conditions` struct and return true if all conditions are met, otherwise false. If the conditions are not met, the order will revert (and the off-chain node will have wasted gas).

The `executeOrder` method will set mapping `executed[orderID]=true` after executing an order successfully. In the beginning, the method will check whether `executed[orderId]` is true, and if so, revert early, so as not to waste gas for the off-chain nodes that attempt to execute it. Otherwise, it will call `swapExactTokensForTokens` of the corresponding liquidity pool contract, with the parameters above being passed to the method. Upon successful execution of an order, the `executeOrder` event would be emitted, with the parameters and conditions.

## Off-Chain Nodes

The `TradingOrderContract` instances have a mapping `orders[price] => struct Order` which stores the orders, which the users submitted through the dapp. There will be a growing number of off-chain nodes running the Intercoin software (which can even be written in plain Javascript and Web3 and running inside a browser). These nodes will be reading the blockchain and listening to the events emitted by the smart `TradingOrderContract` instances. Nodes can choose to listen to some or all of these instances, along with the corresponding `LiquidityPools` contracts for those token pairs.

The nodes maintain a list of active `Order` structures that users have added to `TradingOrderContract` instances, based on the events emitted by the instances, indexed and sorted by the trigger `price` of that `Order`. They will also monitor the corresponding `LiquidityPool` contracts for the latest prices, and maintain latest  data of [open-high-low-close-volume](https://en.wikipedia.org/wiki/Open-high-low-close_chart) for real-time candlestick charts. They will archive the latest data for at least a week. (Historical data, by contrast, will be loaded from CoinMarketCap API).

Each time a swap occurs, the nodes will get the [cumulative price](https://uniswap.org/docs/v2/core-concepts/oracles/) on UniSwap. It will then look up all the `Order` structures it has locally stored and indexed, based on the move from the previous price to the current price. For example, if the price moves from A to B, it will retrieve all the active orders with `priceMax > A && priceMin < B`. Then it will loop through these Orders, looking for ones whose `conditions` would now evaluate to `true` (e.g. a Limit order where `currentPrice > triggerPrice`). At the end of the loop, it may come up with some orders that it thinks should be executed. 

The off-chain node will then race to submit a transaction to `executeOrder(orderID)` which will result in a call to `_rewardNode()` which rewards `tx.origin` with the native ERC20 `TradingAppToken`. The node SHOULD honor the user's `gasPrice` preference based on the average gas price, otherwise another node may act faster and claim the reward. 

## Token

The `TradingAppToken` can be a [TradedTokenContract](https://github.com/Intercoin/TradedTokenContact) that sells it into a liquidity pool whenever the price exceeds all-time highs, and people buy and sell it to the liquidity pool (in this case, the price can go up and down).

Any user of the app would be able to press a button to buy more of the `TradingAppToken`, which will result in a transaction to send ETH or BNB to a smart contract on the respective chain. The `TradingAppToken` would be available on both chains, and the price might be kept in sync using arbitrage of this token between chains.

The dapp would rely on users already having ETH or BNB in their third party wallets, or purchasing them. It would also set up swap transactions for them to buy the `TradingAppToken`, or open a URL in the dapp browser to the correct pancakeswap or uniswap URL to do so.

## Cross-Chain Transactions

See the [Cross Chain Transactions](CrossChainTransactions) link

## Alerts and Notifications

The off-chain nodes will also be able to hit a webservice to send notifications via email, sms, or other means. Each notification is only sent once, but again, the first node to do it will receive the `TradingAppToken` as a reward.

See more in [Alerts and Notifications](Alerts) link

