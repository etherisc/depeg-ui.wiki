# How to connect to our public test instance

Our public test instances are here: 
* Depeg protection: https://ui.depeg-test.etherisc.com/
* Staking: https://staking.depeg-test.etherisc.com/

To use the test application, you need to switch your wallet to the Mumbai Testnet. If your wallet is not connected, you will see a warning and the option to switch the network:
![image](https://user-images.githubusercontent.com/431015/214704280-8cb7ef0e-6ffd-4604-ba7b-dbe984a30ae4.png)
If the network is not yet configured in the wallet, you have the option to add it to your wallet automatically - just click the button and your wallet will open and you can add and switch the network with a single click.

## How to get coins

1. If you need MATIC on the Mumbai Testnet to pay for transactions, you can use the MATIC Faucat at https://faucet.polygon.technology/
1. If you need fake USDT (Our own fake USDT used for testing), use the faucet at the bottom right of any depeg product page (click the _USDT FAUCET_ link). It will take up to a minute to transfer the coins. Please do not leave the page or reload it while you wait for the transfer. 
   To see the test USDT in your Metamask, copy the token address using the _copy_ icon in the footer and use that address to the token  into your wallet. 
<img width="600" alt="Etherisc_depeg_protection_and_moo" src="https://user-images.githubusercontent.com/7255610/207027713-660b9f53-d52b-4800-abeb-e387d4e1bac4.png">


## Manual wallet configuration for Polygon Mumbai Testnet

If you have your wallet configured to support the Polygon Mumbai Testnet, then you can skip this and continue straight to the [test page](https://ui.depeg-test.etherisc.com/).

1. If you don't have a wallet app yet, then install a wallet app. For example [Metamask](https://metamask.io/)
1. After installing the wallet, reload our app. You will see a button to switch & add the Mumbai Testnet.
1. In Metamask, you need to confirm the network details. The parameters are preconfigured.
1. Alternativly, you can enter the chain parameters manually: open the settings of your wallet app and go to the networks section. In metamask this is called 'Networks'. Then choose to add new network. 
1. Enter the configuration
   1. Network name: `Mumbai`
   1. RPC URL: `https://polygon-testnet-rpc.allthatnode.com:8545`
   1. Chain ID: `80001`
   1. Currency Symbol: `MATIC`
   1. Block explorer URL: `https://mumbai.polygonscan.com/`
1. Save the configuration
1. Switch to the new network if it is not selected automatically. 
1. Now you are ready to use our Depeg test page at https://ui.depeg-test.etherisc.com/ 

