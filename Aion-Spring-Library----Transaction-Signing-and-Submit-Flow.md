This page explains few transaction signing and submit flows. These flows are for reference only.
FYI, for read only calls in contract, no signing is required.

The green color components in the below diagrams are supported by aion spring library.

# 1. User has control over the private key. (In Ledger / Key store file)

Transaction signing is done in the browser through Javascript api. Need to explore the possibility of providing a javascript library which can sign the transaction using a local keystore or through ledger or chrome plugin.

![](https://raw.githubusercontent.com/satran004/aion-spring-proposal/master/DAppSigningWithSigner.png)

# 2. DApp backend has user's private key. DApps provider is a trusted service provider.
In this case, dApps backend uses aion spring library
*  to create key pair for user using aion spring library api
*  Store key pair in secure storage.
*  Sign txn payload using aion spring library

![](https://raw.githubusercontent.com/satran004/aion-spring-proposal/master/DAppsStorePrvKey.png)

# 3. DApp backend uses a dedicated secure signer (Hardware appliance or ...)
The aion spring library only returns the transaction payload data as ContractTxnRequest object. It is Dapp's responsibility to invoke the signer and get the signed data. The signed data will then be post to AION kernel through aion spring library.

![](https://raw.githubusercontent.com/satran004/aion-spring-proposal/master/DAppSigningWithSigner.png)


