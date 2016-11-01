# JSON RPC API

[JSON](http://json.org/) is a lightweight data-interchange format. It can represent numbers, strings, ordered sequences of values, and collections of name/value pairs.

[JSON-RPC](http://www.jsonrpc.org/specification) is a stateless, light-weight remote procedure call (RPC) protocol. Primarily this specification defines several data structures and the rules around their processing. It is transport agnostic in that the concepts can be used within the same process, over sockets, over HTTP, or in many various message passing environments. It uses JSON ([RFC 4627](http://www.ietf.org/rfc/rfc4627.txt)) as data format.


## JSON Data format
In order to work properly with Pascal Coin node, you must follow this instructions:

### Data types
RPC Calls will incude this data types:
- Integers, strings, boolean (true or false) or null
- HEXSTRING: String that contains an hexadecimal value (ex. "4423A39C"). An hexadecimal string is allways even character length
- PASCURRENCY: PascalCoin currency is allways a 4 decimal number (ex. 12.1234). Decimal separator is a "." (dot)

### JSON Objects

#### Account Object  
  
An "Account object" is a JSON object with information about an account. Fields are:  
- `account` Account number
- `enc_pubkey` Encoded public key value
- `balance` Account balance
- `n_operation` Operations made by this account _(Note: When an account receives a transaction, n_operation is not changed)_
- `updated_b` Last block that updated this account. If equal to blockchain blocks count means that has pending operations to be included to the blockchain  
  
### JSON RPC standard 2.0  

We will use (by default) pure [JSON RPC](http://www.jsonrpc.org/specification) 2.0 standard  
It means that:
- **Every call MUST include 3 params**: {"jsonrpc": "2.0", "method": "XXX", "id": YYY}
  - jsonrpc : String value = "2.0"
  - method : String value, name of the method to call
  - id : Integer value
- Optionally can contain another param called "params" holding an object. Inside we will include params to send to the method
  - {"jsonrpc": "2.0", "method": "XXX", "id": YYY, **"params":{"p1":" ","p2":" "}**}
- If JSON is not JSON RPC Standard 2.0 compliant, will be rejected without response
- If JSON does not have a valid "id" value will not be processed and rejected without response

### JSON CALLS
All calls will be using http transport protocol and JSON will be passed by POST

### addnode  

Add nodes to connect  
##### Params  
- `nodes` String containing 1 or multiple IP:port separated by ";"

##### Result (Intger)  

Returns an integer with nodes added

##### Example  
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"addnode","params":{"nodes":"123.123.123.123:4004;7.7.7.7:4005"},"id":123}'

// Result
{
  "jsonrpc":"2.0",
  "id":123,
  "result": 2
}
```   

### getaccount  

Returns a JSON Object with account information including pending operations not included in blockchain yet but affecting this account.  
**Tip:** _To know if there are pending operations, must look at `updated_b` param. It tells last block that modified this account. If this number is equal to blockchain blocks then this account is affected by pending operations (send/receive or change key)_  

##### Params  

- `account` Cardinal containing account number  

##### Result (JSON Object)  

Result is an [Account Object](#account-object)
  
##### Example  

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getaccount","params":{"account":1920},"id":123}'

// Result
{
  "jsonrpc":"2.0",
  "id":123,
  "result": {
     "account":1920,
     "enc_pubkey":"CA0220009D92DFA1D6F8B2CAE31194EE5433EE4AD457AE145C1C67E49A9196EE58A45B9F200046EAF20C0A26A80A7693E71C0222313A0187AFCA838209FF86FB740A4FFF7F0B",
     "balance":29595.952,
     "n_operation":0,
     "updated_b":11973
     }
}
```

### getwalletaccounts  
  
Returns a JSON array with all wallet accounts.  
  
##### Params  
  
- none

##### Result (JSON Array)

Each JSON array item contains an [Account Object](#account-object)

##### Example  

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getwalletaccounts","id":123}'

// Result
{
  "jsonrpc":"2.0",
  "id":123,
  "result": [{
     "account":1920,
     "enc_pubkey":"CA0220009D92DFA1D6F8B2CAE31194EE5433EE4AD457AE145C1C67E49A9196EE58A45B9F200046EAF20C0A26A80A7693E71C0222313A0187AFCA838209FF86FB740A4FFF7F0B",
     "balance":29595.952,
     "n_operation":0,
     "updated_b":11973
     },
     {
     "account":1921,
     "enc_pubkey":"CA0220009D92DFA1D6F8B2CAE31194EE5433EE4AD457AE145C1C67E49A9196EE58A45B9F200046EAF20C0A26A80A7693E71C0222313A0187AFCA838209FF86FB740A4FFF7F0B",
     "balance":29.9521,
     "n_operation":0,
     "updated_b":11973
     }
  ]
}
```

### getwalletpubkeys

Returns a JSON Array with all pubkeys of the Wallet (address)

##### Params

(none)

##### Result

Each array item is:
- `name` : String with internal key name in the Wallet
- `enc_pubkey` : HEXASTRING with public key in encoded format (see [decodeaddress](#decodeaddress) )
- `can_use` : Boolean indicating if we have this private key. (Note: A Wallet can contain pubkeys without private keys, so there will not be possible to operate with this address)

##### Example  

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getwalletpubkeys","id":123}'

// Result
{
  "jsonrpc":"2.0",
  "id":123,
  "result": [{
     "name":"My key",
     "enc_pubkey":"CA0220009D92DFA1D6F8B2CAE31194EE5433EE4AD457AE145C1C67E49A9196EE58A45B9F200046EAF20C0A26A80A7693E71C0222313A0187AFCA838209FF86FB740A4FFF7F0B",
     "can_use":true
     },
     {
     "name":"My key 2",
     "enc_pubkey":"CA02200026D497C8982EC538BC06FCC1F5FACA39A2CA6DFAEC601122155F388A08FEF3812000E8FDAA2C8D8375D022510A12DC65641B5D904A36B1E913C9B96A0A40C645D2F2",
     "can_use":true
     }]
}
```



TODO

```bash
TODO
```