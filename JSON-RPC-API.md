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

TODO

```bash
TODO
```