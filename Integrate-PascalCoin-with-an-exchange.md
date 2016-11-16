# How to integrate PascalCoin with an exchange

This document explains how to interact with JSON-RPC methods of PascalCoin by an exchange system  
  
Due to PascalCoin account system, an exchange could trade, by default, two things:  
- Coins
- Accounts

This is because isn't possible to receive coins without an account.  
You cannot generate a key and receive coins with this key directly because coins are transferred from account to account.  
So, first, must exists at least 1 account that uses this key (one key can be used for many accounts, but one account has only 1 key to make operations)  
  
## Install PascalCoin  

First step is to install PascalCoin (Build 1.2 or higher) in a server, you can choose Linux or Windows. 1Gb, 2 CPU's and 20Gb of hard disk are enough.  

Server should be isolated from public network and only open port 4004 (default PascalCoin port)  

PascalCoin JSON-RPC port is 4003. It's important that ONLY some internals servers can access to this port, for security reasons  

After install, set a wallet password (by default, password is an empty string). *You can add a new password by sending method `setwalletpassword` or in private key options if using a GUI version.*  

## Each user/trader will have a personal public key in Exchange PascalCoin wallet
  
Exchange will use a unique public key for each user (trader)  
Exchange must create private keys in PascalCoin, and save public key in exchange users database.  
(There are other possibilites, but this one is better, more secure, and easy to implement.) 

- To create a new key, just send method `addnewkey` to JSON-RPC  
  - For maintenance reasons, it's a good option to send also `name` param with a user reference (ID user, or some user identification)
  - `Name` param will be stored in Wallet, and could be usefull when listing public keys
  - This will generate a private/public key pair. Private will be saved by PascalCoin internal wallet and will only give the Public key
- Will return an HEXASTRING containing an encoded public key
- Exchange must save this public key to it's own users database, assigning public key to user 
- If exchange wants to know how many public keys has PascalCoin (and its names), can call `getwalletpubkeys` method to obtain a list of public keys in the wallet.
  

## User needs at least 1 PascalCoin account

When a user has a public key in exchange, needs at least 1 account to work with because transfers are made from account to account  
How to obtain an account?  
- If user hasn't got any account:
  - If exchange has free accounts (owned by exchange, but not assigned to any user), exchange can assign one of this accounts to user
    - By sending `changekey` method in JSON-RPC (See JSON-RPC documentation)
    - By executing a `transfer account to a new owner` operation using GUI
  - If exchanges hasn't any free account, only solution is to "buy" some
  - It's not a good idea to give accounts for free due they are limited. Best option is to put a base price for an account or to alert user that this account cannot be transferred and will be property of Exchange  
- If user has accounts and want to trade with it, must change accounts owner to exchange public key. New owner will be user account in exchange  
- If user wants to trade with accounts, can send all accounts to Exchange public key  

## How to check how many accounts/coins has a public key
- Send method `getwalletaccountscount` with `enc_pubkey` param with user public key value to obtain how many accounts have
- Send method `getwalletcoins` with `enc_pubkey` param with user public key value to obtain user total balance
- Send method `getwalletaccounts` with `enc_pubkey` param with user public key value to obtain a list of user account numbers (and balance)

## Trade coins vs trade accounts
Note that accounts are ordinal numbers.  
Those ordinal numbers are like bank accounts, thus can be "pretty" numbers or "short account numbers" with more value than account numbers without singulation. 
In an advanced exchange system can be a "auction" function to put distinct price depending of how pretty account number is.  
To easy operate, best option is to trade accounts like coins, so it's trader decision to define which account numbers puts in exchange  

- To trade with coins, JSON-RPC method is `sendto` to send X coins from account A to account B
- To trade account, JSON-RPC method is `changekey` to change owner of account A to owner of key C


## User wants to know account numbers in exchange
Just call method `getwalletaccounts` with `enc_pubkey` param with user public key value to obtain a list of user account numbers (and balance)  
If user wants to stop trading one account should be an option to select a single/multiple accounts and change it's exchange key for a new user key. When this happens exchange will not be able to trade with those accounts.  
For a quickly integration with exchange, this part (list accounts) can be ommited, simply showing total accounts (method `getwalletaccountscount`) and let user select how many accounts wants to recover.  
