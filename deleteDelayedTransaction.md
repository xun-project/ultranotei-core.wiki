The **deleteDelayedTransaction** method deletes a specified delayed transaction.

### Request Format

JSON-RPC

```json
{
  "jsonrpc": "2.0",
  "id": 30,
  "method": "deleteDelayedTransaction",
  "params": {
    "transactionHash": "deed5685efe64f0305ca4a579e41997a2c13e4e36c9d65e97ae4229eb371d543"
  }
}
```

Request Details:

| Argument            | Mandatory | Description                   | Format |
|---------------------|-----------|-------------------------------|--------|
| **transactionHash** | Yes       | delayed transaction to delete | string |

### Response Format

JSON-RPC

```json
{
  "jsonrpc": "2.0",
  "id": 30,
  "result": {}
}
```
