The **createDeposit** method creates a new deposit with a source address and a term. The output will return the
transactionHash of the creating transaction. The deposit will only reflect in the count and deposit index when the tx is
confirmed. This method is available from version 1.0.7 and newer versions only.

### Request Format

JSON-RPC

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "createDeposit",
  "params": {
    "sourceAddress": "Xuni7dehAGh837bfSfo18wJ1WzeCUWnzv3D23hvR8npyhHxoa6E3WXqNgTfHaWbAYRPdUhEXXEeKeEG7okKGHA8CZ3onHHofFDJ",
    "amount": 1000000000,
    "term": 22000
  }
}
```

Request Details:

| Argument          | Mandatory | Description                                | Format |
|-------------------|-----------|--------------------------------------------|--------|
| **sourceAddress** | Yes       | Wallet address                             | string |
| **amount**        | Yes       | The amount to deposit                      | int    |
| **term**          | Yes       | The length of the deposit (Minimum 22,000) | int    |

### Response Format

JSON-RPC

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "transactionHash": "0a80b8f3362fe6e79fa057e9bb6815f0d994330399ea7e8adf6e08e65be9be85"
  }
}
```

Response Details:

| Argument            | Description                                  | Format |
|---------------------|----------------------------------------------|--------|
| **transactionHash** | Transaction hash of the creating transaction | string |

### Possible Errors

- _Object not found_ - The wallet address does not exist in this container.
- _Invalid address_ - The source address is not a valid UltraNote Infinity wallet address.
- _Parse error_ - Incorrect formatting, JSON, or quotation marks used.
- _Deposit term is too small_ - The term is less than the minimum 22,000 blocks (one month).
- _Deposit term is too big_ - The term is larger tan the maximum 264,000 blocks (one year).
- _Deposit amount is too small_ - The amount is less than the minimum of 1000000 (1 Xuni).
