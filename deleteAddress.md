The **deleteAddress** method deletes a specified wallet address from the container.

### Request Format

JSON-RPC

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "deleteAddress",
  "params": {
    "address": "Xuni7Sh1w3q9jmrzw3XkKPRBa4ZB8mxp5rH4Rm4cWJgDYNNahMKoEuYxgTfHaWbAYRPdUhEXXEeKeEG7okKGHA8CZ3onHF7W6gc"
  }
}
```

Request Details:

| Argument    | Mandatory | Description                                          | Format | 
|-------------|-----------|------------------------------------------------------|--------|
| **address** | Yes       | Address of a wallet that is a part of this container | string |

### Response Format

JSON-RPC

```json
 {
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
  }
}
```

### Possible Errors

- _Object not found_ - The wallet address does not exist in this container.
- _Invalid address_ - The input address is not a valid UltraNote Infinity wallet address.
- _Parse error_ - Incorrect formatting, JSON, or quotation marks used.