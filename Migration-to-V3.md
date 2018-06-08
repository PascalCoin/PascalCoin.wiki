# Upgrade from V2 to V3 procedure

READ CAREFULLY:

## Notations:
- Blockchain file:
  - Name: BlockChainStream.blocks
  - Folder: APPDATA/PascalCoin/Data
    - APPDATA in Windows: c:/Users/ (my user) /AppData/Roaming
	- APPDATA in Linux: $HOME /home or /root (when running as a root)
- Safebox file:
  - Name: checkpointX.safebox  (Important is extension: .safebox)
  - Folder: APPDATA/PascalCoin/Data
  - Multiple files in folder, each file is a safebox checkpoint and contains a safebox in a specified time

## Before run V3 version:
- Make a FULL BACKUP of your APPDATA/PascalCoin/Data folder 

Emergency rolling back procedure:  (If you have executed V3, and needs to rollback to V2)
- Prior to restart old version (last stable for V2 is 2.1.9), delete ALL files on APPDATA/PascalCoin/Data and RESTORE BACKUP of APPDATA/PascalCoin/Data

## Changes from V2 to V3:
- Introduces PIP-0010 50% inflation reduction https://github.com/PascalCoin/PascalCoin/blob/master/PIP/PIP-0010.md
- MultiOperation: PIP-0017 Anonymity via Transaction mixing https://github.com/PascalCoin/PascalCoin/blob/master/PIP/PIP-0017.md
- Development reward PIP-0011 - https://github.com/PascalCoin/PascalCoin/blob/master/PIP/PIP-0011.md
- JSON-RPC changes in order to addapt to Multioperation (read carefully)

### JSON-RPC changes:
- Due to "multioperation" introduction, major changes are on JSON-RPC methods

#### Operation Object changes
- Return parameter "Operation Object" has changed introducing new array fields and deprecating other ones
  - New fields:
    - "senders" : ARRAY of objects - When is a transaction, this array contains each sender
      - "account" : Sending Account 
      - "n_operation"
      - "amount" : PASCURRENCY - In negative value, due it's outgoing from "account"
      - "payload" : HEXASTRING
    - "receivers" : ARRAY of objects - When is a transaction, this array contains each receiver
      - "account" : Receiving Account 
      - "amount" : PASCURRENCY - In positive value, due it's incoming from a sender to "account"
      - "payload" : HEXASTRING
    - "changers" : ARRAY of objects - When accounts changed state
      - "account" : changing Account 
      - "n_operation"
      - "new_enc_pubkey" : If public key is changed or when is listed for a private sale
      - "new_name" : If name is changed
      - "new_type" : If type is changed
      - "seller_account" : If is listed for sale (public or private) will show seller account
      - "account_price"	: PASCURRENCY - If is listed for sale (public or private) will show account price
      - "locked_until_block" : If is listed for private sale will show block locked
      - "fee" : PASCURRENCY - In negative value, due it's outgoing from "account"
  - Modified fields:
    - "balance" will not be included when is not possible to calc previous balance of account searching at the past
    - "signer_account" will not be included in Multioperations
  - DEPRECATED FIELDS
      (Caused by multioperation introduction, search in "senders"/"receivers"/"changers" instead)
    - Use same fields in "senders"/"receivers"/"changers"        
      - "account" : will not be included in Multioperations, use fields in "senders"/"receivers"/"changers" instead    
      - "n_operation" will not be included in Multioperations, use fields in "senders"/"receivers"/"changers" instead
      - "payload" will not be included in Multioperations, use fields in "senders"/"receivers"/"changers" instead
      - "sender_account" is not correct to be used. Use "account" param on "senders" array instead
      - "dest_account" is not correct to be used. Use "account" param on "receivers" array instead
      - "amount" is not correct to be used. Use each "amount" param on "senders/receivers" instad. Note: sender "amount" is a negative number, positive for receiver
    - About DEPRECATED FIELDS:
      Will still be available (except in Multioperation). But you must do not use them (only on migration from V2 to V3 testing)

## Run a TESNET
If you want, you can run a TESTNET release, that will connect to our LIVE testnet servers
Last TESTNET avaialable is 3.3.1: https://github.com/PascalCoin/PascalCoin/releases/tag/TESTNET_3.3.1