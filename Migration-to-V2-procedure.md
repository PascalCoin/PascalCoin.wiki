# Migration to V2 procedure

## Preamble:
PascalCoin version 2 has been released and includes a mandatory hard-fork on block number 115000, slated approximately during 14 - 16 of July. Version 2 implements significant protocol enhancements as described in PascalCoin Whitepaper V2 (https://github.com/PascalCoin/PascalCoin/blob/master/PascalCoinWhitePaperV2.pdf). Please upgrade your systems at the earliest convenient time. 

## Compatibility 
- All changes are backwards-compatible for current 3rd-party infrastructure providers (exchanges, wallet providers, etc) 
- However, *THE MEANING AND USE OF PARAM "OPHASH" HAS BEEN CHANGED IN V2 JSON-RPC* .
- The “Operation” JSON object has been changed as follows:
  - Changed Property "ophash": This value is now calculated differently in V2 including for V1 operations.
  - Added Property "old_ophash": For compatibility, this value will be the same as the "ophash" calculated in V1. This value is only provided for blocks prior to v2 activation, block 115000.
 - The “findoperation” JSON method has been changed as follows:
     - Parameter "ophash" is now backwards compatible and will work with both V1 and V2 ophash formats.
     - IMPORTANT: the returned "operation” objects “ophash” property may not match the parameter since the property is always calculated in V2 format. So if the caller passes a V1 ophash, the returned operation (whilst still the same) will contain a V2 formatted ophash.  An "old_ophash" property will also be available for blocks older than 115000 which is calculated in V1 format.

### IMPORTANT:
- Prior to installing v2 in production mode, be sure that your any backend JSON-RPC calls to PascalCoin Wallet/Daemon are aware of "ophash" and "old_ophash" properties.
- In your databases, when searching for operations created prior to the V2 installation, always use the operation.old_ophash property because it will match with your existing records. 
- Remember, "findoperation" JSON-RPC method will search both "ophash" and "old_ophash" values when called, in order to be backwards compatible.

### ABOUT OPHASH VALUE (Technical Specs):
- The OPHASH Value is a 32 byte value composed of 4 parts:
  - LOCATOR - 4 bytes: the block number this operation was forged in, or 0 for pending.
  - SIGNER - 4 bytes: the account number that signed the operation
  - N_OPERATION - 4 bytes: the N_Operation of the sender account (incremented each time sender executes an operation)
  - OPID - 20 bytes: The cryptographic RIPEMD160 hash of the operation data. 
  - For more detail see: class function TPCOperation.OperationHashValid(op: TPCOperation; Block : Cardinal): TRawBytes;
  https://github.com/PascalCoin/PascalCoin/blob/master/Units/PascalCoin/UBlockChain.pas#L2052 )
  

## First Time Run 
- On first-time run, the Wallet/Daemon will migrate the V1 data into V2 format. This process may take up to 2 hours.
- Subsequent runs, the start process will run fast as normal.
- To avoid first-time delay, you can 
	A - download a generated safebox from SourceForge 
	B - generate your own safebox file in a separate machine and when ready, copy this file to your data directory ( $HOME/PascalCoin/Data or AppData\Roaming\PascalCoin)

- The V2 file structure is now

	<data-dir>/Data/BlockChainStream.blocks    (The blockchain file)
	<data-dir>/Data/checkpointN.safebox    (The checkpointed SafeBox)

- After installing V2, the *.bank files can be deleted as they are no longer used.

