# How to connect to our public test instance

**Please make sure your Wallet is connected to the Mumbai Testnet before using the page**.

## How to get coins

1. If you need MATIC on the Mumbai Testnet to pay for transactions, you can use the MATIC Faucat at https://faucet.polygon.technology/
1. If you need Testcoins (Our fake USDC for testing), use the faucet at the bottom right of the page. It will take up to a minute to transfer the coins. Please do not leave the page or reload it while you wait for the transfer. 
   The decimals on the Testcoin is off by 12, so the wallet will show much less than you really have. we only use 8 decimals like USDC does instead of 18 which is configured in the TestCoinb contract. Please ignore this shortcoming. ;-)
   To see the test USDT (or TDY) in your Metamask, import the token `0x01812bd15a1fB7Bf360774c26004dE92f18B31b9` into your wallet. 

## Wallet configuration for Polygon Mumbai Testnet

If you have your wallet configured to support the Polygon Mumbai Testnet, then you can skip this and continue straight to the [test page](https://ui.depeg-test.etherisc.com/).

1. If you don't have a wallet app yet, then install a wallet app. For example [Metamask](https://metamask.io/)
1. Open the settings of your wallet app and go to the networks section. In metamask this is called 'Networks'. Then choose to add new network. 
1. Enter the configuration
   1. Network name: `Mumbai`
   1. RPC URL: `https://polygon-testnet-rpc.allthatnode.com:8545`
   1. Chain ID: `80001`
   1. Currency Symbol: `MATIC`
   1. Block explorer URL: `https://mumbai.polygonscan.com/`
1. Save the configuration
1. Switch to the new network if it is not selected automatically. 
1. Now you are ready to use our Depeg test page at https://ui.depeg-test.etherisc.com/ 

