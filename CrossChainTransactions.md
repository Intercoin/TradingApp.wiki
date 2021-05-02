## Connecting Smart Chain

If our dapp detects MetaMask, it will contain links to instructions for how to add support to MetaMask for BinanceSmartChain, xDaiChain and others.

It will also contain links or web3 to add speific tokens to the wallet, so it can display balances.

## ETH <=> BNB

We will use the [EscrowContract](https://github.com/Intercoin/EscrowContract) to allow two users, one with ETH and one with BNB, to exchange them. The interface will allow both users to agree on an exchange rate, after which they will send the corresponding amounts of ETH and BNB to the EscrowContract on their respective chains, to be locked until a certain `lockTime`. They then start an off-chain state channel (e.g. via WebRTC) exchanging pre-signed transactions for larger and larger amounts, as per [Interledger v4 protocol](https://interledger.org/rfcs/0027-interledger-protocol-4/). These transactions contain signed payloads by the party who locked up their tokens. Each side is signing a monotonically increasing total amount, until the entire total has been signed, or until one or both sides stop responding. At any moment, the other party can post ay signed payload to the blockchain at any time, to claim the remaining amount - of the signed total.

## ERC-20 <=> BEP-20

The same thing can be done with standard tokens. Sometimes – as in the case of the `TradingAppToken`, the two tokens would be considered equivalent value, this exchange will allow arbitrageurs to stabilize the value of "the same token" across chains.