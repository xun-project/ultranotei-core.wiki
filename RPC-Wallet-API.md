On this page you will find description of every method in UltraNote Ininfity RPC Wallet API. UltraNote Infinity RPC Wallet is a HTTP server which provides JSON 2.0 RPC interface for UltraNote payment operations and address management. Each method has its own page that can be found by clicking on this method. 



To make a JSON PRC request to your UltraNote Infinity RPC Wallet you should use POST request that looks like this: 
```
 http://<service address>:<service port>/json_rpc
```
Where: 
* &lt;service address&gt; is an IP of UltraNote Infinity RPC Wallet, if RPC Wallet is located on local machine it is either 127.0.0.1 or localhost.
* &lt;service port&gt; is UltraNote Infinity RPC Wallet port, by default it is binded to 8070 port, but it can be manually binded to any port you want.


## reset

| Argument   | Mandatory | Description                                                                                      | Format |
| ---------- | --------- | ------------------------------------------------------------------------------------------------ | ------ |
| scanHeight | No        | The height to begin scanning for transactions at. This can greatly speed up wallet syncing time. | int    |

**reset** method allows you to re-sync your wallet. Please note that on containers with a lot of wallets and transactions, the process can take longer. Follow the progress of the re-sync using the **getStatus** command.

**Important:** If the view_secret_key is not given, it resets the wallet and re-syncs it. If the view_secret_key argument is given then the  method substitutes the existing wallet with a new one with a specified view_secret_key and creates an address for it. 

```sh
curl -d '{"jsonrpc":"2.0","id":1,"method":"reset","params":{"scanHeight":500000}}' http://localhost:8070/json_rpc
```

Input value example:
```
 {  
   'params':{  
      'viewSecretKey':'4a2583e42d010e8aabfed22743789569714196246bf01b5f2fec35af9232d907'
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'reset'
 }
```
Output value example:
```
 {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
   }
 }
```

## getStatus

**getStatus** method returns information about the current RPC Wallet state: block_count, known_block_count, last_block_hash, peer_count an minimal_fee.

There are no inputs.

**Output**

| Argument        | Description                                                                | Format |
| --------------- | -------------------------------------------------------------------------- | ------ |
| addressCount    | Number of addresses in the container                                       | int    |
| blockCount      | Node's known number of blocks                                              | int    |
| depositCount    | Node's known number of blocks                                              | int    |
| knownBlockCount | Maximum known number of blocks of all seeds that are connected to the node | int    |
| lastBlockHash   | Hash of the last known block                                               | string |
| peerCount       | Connected peers number                                                     | int    |
| transactionCount| Total number of transactions in the container                              | int    |

Output example:
```
{
    "jsonrpc": "2.0",
    "result": {
        "addressCount": 1,
        "blockCount": 558450,
        "depositCount": 9,
        "knownBlockCount": 558450,
        "lastBlockHash": "c33ea5aa6eac5dd881659b1c9d2b54bceeca8e877c3b0e1159d678b42d3857e7",
        "peerCount": 8,
        "transactionCount": 39182
    }
}
```


## save

**save** method allows you to save your wallet by request.

No input.
No output in the event of success.

Input value example:
```
 {  
   'params':{  
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'save'
 }
```
Output value example:
```
 {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
   }
 }
```

## getViewKey

**getViewKey** method returns your view key.

**Output**

| Argument      | Description      | Format |
| ------------- | ---------------- | ------ |
| viewSecretKey | Private view key | string |

Input Example:
```
{
  "method": "getViewKey"
}
```

Return value example:
```
{
    "jsonrpc": "2.0",
    "result": {
        "privateViewKey": "4aa1520ef8fa169abb500212d1eda02a72b8b2ff37549c09d67d89d3ca90710e"
    }
}
```

## getSpendKeys

**getSpendKeys** method returns your spend keys.

**Input**

| Argument | Mandatory | Description                                 | Format |
| -------- | --------- | ------------------------------------------- | ------ |
| address  | Yes       | Valid address that exists in this container | string |

**Output**

| Argument       | Description       | Format |
| -------------- | ----------------- | ------ |
| spendSecretKey | Private spend key | string |
| spendPublicKey | Public spend key  | string |

Input Example:
```
{
  "params": {
    "address": "XuniifKheZzGSXGVvvaGzrf8LAQCxqMVrRLZycenLFbzDxQ8hqo3CQJVc6oiREq99o4oYNYNnR66afFcKLYyUoP3ARJDSR74wjN"
  },
  "method": "getSpendKeys"
}
```

Return value example:
```
{
    "jsonrpc": "2.0",
    "result": {
        "privateSpendKey": "6591766b9df33a34787adf53773f1024f869b930da72bb271c18415f08bedc0a",
        "publicSpendKey": "15a13d1c7e1d8639f4b306356dbebb264cb6ab7354a6294202b34b165cbdc1ee"
    }
}
```

### Get addresses

**getAddresses** method returns an array of your RPC Wallet's addresses.

Input example:
```
 {  
   'params':{  
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'getAddresses'
 }
```
Output example:
```
 {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
      'addresses':[ 
         'XuniihxJ5dDiLhth4BfiezSZSLrkPpnkLTtsacXFhg1mfMb8FNatFHB9TsbykWAYpuVVG67862zUW7sYKzDZ4gaRLNkKNPnpEaC',
         'XuniifStvNJf8oKHBotWxm4zh9DFtEyu2C8AwX83fBgqNqLJrZR1zsYAUAk5zQme8jYrY7s4NGX13HhPi94cCPKsP98xjxheo4L'
      ]
   }
 }
```

### Create address

**createAddress** method creates an additional address in your wallet. 

Input value example:
```
 {  
   'params':{  
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'createAddress'
 }
```
Output value example:
```
 {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
      'address':'XuniikoGddgh5RoH3vMDUA854P94Liwy5UwJUpyPBL4n6o8X5GjEYoWJgFDY9wt5491GbZxfYaxR839zKvCsJgLeCfDwwnddczk'
   }
 }
```

### Delete address

**deleteAddress** method deletes a specified address. 

Input example:
```
 {  
   'params':{  
      'address':'Xuniiiat6dW3wjCGob2Jg2cpYdD9cHGwDQqpiUr7YVcCCHw2oPrATMd6UdJ1NFogfX5wPcrBc9Dt4EgeJpoBQLRNJmzDWeNFS1t'
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'deleteAddress'
 }
```
Output example:
```
 {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
   }
 }
```


### Get balance

**getBalance** method returns a balance for a specified address.

**Please note:** If address is not specified, returns a cumulative balance of all RPC Wallet's addresses.

Input example:
```
 {  
   'params':{  
      'address':'Xuniikeq8VjLoJL28VTWH8K7z4T3rtw2WRxv997PoKnBSbAhi4pmh5MEQzCGYoTrcrggGGKeQbeykiZyQAEBj5hHdTxFKU3VhKo'
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'getBalance'
 }
```
Output example:
```
 {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
      'lockedAmount':210,
      'availableBalance':110
   }
 }
```


### Get block hashes

**getBlockHashes** method returns an array of block hashes for a specified block range.

Input example:
```
 {  
   'params':{  
      'blockCount':5,
      'firstBlockIndex':0
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'getBlockHashes'
 }
```
Output example:
```
 {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
      'blockHashes':[ 
         '8a6f1cb7ed7a9db4751d7b283a0482baff20567173dbfae136c9bceb188e51c4',
         '657cd1c33df7f4250d581c97db665cb4a1856ebfadd6efabaeab745c2c76b1be',
         '21047174f74576b6722e72646d7bd553e17d7c9f07fef05151bb1f9df7ed9dd8',
         '504b9bfb2cd34531551cb2d68ea3e34e030d991164589ba7ed24e16fed3ea374',
         'd9d36b5226d11b2cf60e3cf2038b21032c4ac753eabc32fbdd506158f95a69ca'
      ]
   }
 }
```

### Get transaction hashes

**getTransactionHashes** method returns an array of block and transaction hashes.
Transaction consists of transfers. Transfer is an amount-address pair. There could be several transfers in a single transaction.

**Note:** if **paymentId** parameter is set, getTransactionHashes method returns transaction hashes of transactions that contain specified payment_id. (in the set block range). If **addresses** parameter is set, getTransactionHashes method returns transaction hashes of transactions that contain transfer from at least one of specified addresses. When both above mentioned parameters are set, getTransactionHashes method returns transaction hashes of transactions that contain both specified payment_id and transfer from at least one of specified addresses.

Input example:
```
 {  
   'params':{  
      'blockCount':100,
      'firstBlockIndex':0,
      'addresses':[ 
         'Xuniikeq8VjLoJL28VTWH8K7z4T3rtw2WRxv997PoKnBSbAhi4pmh5MEQzCGYoTrcrggGGKeQbeykiZyQAEBj5hHdTxFKU3VhKo'
      ]
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'getTransactionHashes'
 }
```
Output example:
```
 {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
      'items':[ 
         {  
            'transactionHashes':[  
                957dcbf54f327846ea0c7a16b2ae8c24ba3fa8305cc3bbc6424e85e7d358b44b
                25bb751814dd39bf46c972bd760e7516e34200f5e5dd02fda696671e11201f78
            ],
            'blockHash':'8a6f1cb7ed7a9db4751d7b283a0482baff20567173dbfae136c9bceb188e51c4'
         }
      ]
   }
}
```

### Get transactions

**getTransactions** method returns an array of block and transaction hashes.
Transaction consists of transfers. Transfer is an amount-address pair. There could be several transfers in a single transaction.

**Note:** if **paymentId** parameter is set, getTransactions method returns transactions that contain specified payment_id. (in the set block range). Also, if **addresses** parameter is set, getTransactions method returns transactions that contain transfer from at least one of specified addresses. When both above mentioned parameters are set, getTransactions method returns transactions that contain both specified payment_id and transfer from at least one of specified addresses.

Input example:
```
 {  
   'params':{  
      'blockCount':1000,
      'firstBlockIndex':1,
      'addresses':[ 
         'Xuniikeq8VjLoJL28VTWH8K7z4T3rtw2WRxv997PoKnBSbAhi4pmh5MEQzCGYoTrcrggGGKeQbeykiZyQAEBj5hHdTxFKU3VhKo',
         'XuniihxJ5dDiLhth4BfiezSZSLrkPpnkLTtsacXFhg1mfMb8FNatFHB9TsbykWAYpuVVG67862zUW7sYKzDZ4gaRLNkKNPnpEaC',
         'XuniikoGddgh5RoH3vMDUA854P94Liwy5UwJUpyPBL4n6o8X5GjEYoWJgFDY9wt5491GbZxfYaxR839zKvCsJgLeCfDwwnddczk'
      ],
      paymentId:'somePaymentId'
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'getTransactions'
 }
```
Output example:
```
 {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
      'items':[ 
         {  
            'blockHash':'01bd06ca731914f27e143bbb902ce0bc05bff13d76faa027ea817e68f217488c',
            'transactions':[  
               {  
                  'fee':-70368475742208,
                  'extra':'0127cea59bfadc49aa02ed4a225936671e55607b5241621abca2a5e14405906dbb',
                  'timestamp':1446029698,
                  'blockIndex':1,
                  'state':0,
                  'transactionHash':'06ec210a8359f253f8b2160a0d6040cf89f2a05a553aaa577b7f508ee5d831f9',
                  'amount':70368475742208,
                  'unlockTime':11,
                  'transfers':[  
                     {  
                        'amount':70368475742208,
                        'type':0,
                        'address':'XuniikoGddgh5RoH3vMDUA854P94Liwy5UwJUpyPBL4n6o8X5GjEYoWJgFDY9wt5491GbZxfYaxR839zKvCsJgLeCfDwwnddczk'
                     }
                  ],
                  'paymentId':'',
                  'isBase':True
               }
            ]
         },
         {  
            'blockHash':'28aa7d32f4274f6387969d7671bd4db98fd871bf0dd510a1df5e2ef4b1d41a35',
            'transactions':[ 
               {  
                  'fee':-70368207307776,
                  'extra':'01a8e6e408282b2ddf343e20d5e9aab283723ba10ab7ab7b3131f6981b02a84431',
                  'timestamp':1446029698,
                  'blockIndex':2,
                  'state':0,
                  'transactionHash':'922d00d2e6eaed63f62d8e3b968cb08b6ea5c555fe0e6af948ab06efe6eb213a',
                  'amount':70368207307776,
                  'unlockTime':12,
                  'transfers':[  
                     {  
                        'amount':70368207307776,
                        'type':0,
                        'address':'Xuniikeq8VjLoJL28VTWH8K7z4T3rtw2WRxv997PoKnBSbAhi4pmh5MEQzCGYoTrcrggGGKeQbeykiZyQAEBj5hHdTxFKU3VhKo'
                     }
                  ],
                  'paymentId':'',
                  'isBase':True
               }
            ]
         }
      ]
   }
 }
```


### Get unconfirmed transaction hashes

**getUnconfirmedTransactionHashes** method returns information about the current unconfirmed transaction pool or for a specified addresses.
Transaction consists of transfers. Transfer is an amount-address pair. There could be several transfers in a single transaction.

Input example:
```
 {  
   'params':{  
      'addresses':[ 
         'Xuniikeq8VjLoJL28VTWH8K7z4T3rtw2WRxv997PoKnBSbAhi4pmh5MEQzCGYoTrcrggGGKeQbeykiZyQAEBj5hHdTxFKU3VhKo',
         'XuniifStvNJf8oKHBotWxm4zh9DFtEyu2C8AwX83fBgqNqLJrZR1zsYAUAk5zQme8jYrY7s4NGX13HhPi94cCPKsP98xjxheo4L',
         'XuniifKheZzGSXGVvvaGzrf8LAQCxqMVrRLZycenLFbzDxQ8hqo3CQJVc6oiREq99o4oYNYNnR66afFcKLYyUoP3ARJDSR74wjN'
      ]
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'getUnconfirmedTransactionHashes'
 }
```
Output example:
```
 {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
      'transactionHashes':[ 
         ...,
         ...,
         ...
      ]
   }
 }
```


### Get transaction

**getTransaction** method returns information about a particular transaction. 

Transaction consists of transfers. Transfer is an amount-address pair. There could be several transfers in a single transaction.

Input example:
```
 {  
   'params':{  
      'transactionHash':'92423b0857d36bd172b3f2effbd47ea477bfe0618a50c29d475542c6d5d1b835'
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'getTransaction'
 }
```
Output example:
```
 {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
      'transaction':{  
         'fee':1000000,
         'extra':'0130b4472974f2deb9fae7d8fd6602b26396379f3fa05cca2430e10e9e60179f42',
         'timestamp':0,
         'blockIndex':4294967295,
         'state':0,
         'transactionHash':'92423b0857d36bd172b3f2effbd47ea477bfe0618a50c29d475542c6d5d1b835',
         'amount':-1703701,
         'unlockTime':0,
         'transfers':[ 
            {  
               'amount':123456,
               'type':0,
               'address':'XuniifKheZzGSXGVvvaGzrf8LAQCxqMVrRLZycenLFbzDxQ8hqo3CQJVc6oiREq99o4oYNYNnR66afFcKLYyUoP3ARJDSR74wjN'
            },
            {  
               'amount':234567,
               'type':0,
               'address':'XuniihxJ5dDiLhth4BfiezSZSLrkPpnkLTtsacXFhg1mfMb8FNatFHB9TsbykWAYpuVVG67862zUW7sYKzDZ4gaRLNkKNPnpEaC'
            },
            {  
               'amount':345678,
               'type':0,
               'address':'XuniikoGddgh5RoH3vMDUA854P94Liwy5UwJUpyPBL4n6o8X5GjEYoWJgFDY9wt5491GbZxfYaxR839zKvCsJgLeCfDwwnddczk'
            }
         ],
         'paymentId':'',
         'isBase':False
      }
   }
 }
```

## sendTransaction

**sendTransaction** method allows you to send transaction to one or several addresses. Also, it allows you to use a payment_id for a transaction to a single address. If sending from a single address, then the change address is not required.

Example: Multiple transfers in a single transaction
```
{  
   "params":{  
      "anonymity":4,
      "fee":1000,
      "unlockTime":0,
      "addresses":[ 
         "XuniikoGddgh5RoH3vMDUA854P94Liwy5UwJUpyPBL4n6o8X5GjEYoWJgFDY9wt5491GbZxfYaxR839zKvCsJgLeCfDwwnddczk"
      ],
      "transfers":[ 
         {  
            "amount":20000000,
            "address":"XuniifStvNJf8oKHBotWxm4zh9DFtEyu2C8AwX83fBgqNqLJrZR1zsYAUAk5zQme8jYrY7s4NGX13HhPi94cCPKsP98xjxheo4L"
         },        
         {  
            "amount":20000000,
            "address":"XuniihxJ5dDiLhth4BfiezSZSLrkPpnkLTtsacXFhg1mfMb8FNatFHB9TsbykWAYpuVVG67862zUW7sYKzDZ4gaRLNkKNPnpEaC"
         },           
         {  
            "amount":20000000,
            "address":"XuniifKheZzGSXGVvvaGzrf8LAQCxqMVrRLZycenLFbzDxQ8hqo3CQJVc6oiREq99o4oYNYNnR66afFcKLYyUoP3ARJDSR74wjN"
         }
      ],
      "changeAddress":"Xuniig4YaJVCKTS8jJRHr6ULC9M7NnQ3bH7g5LzWWn6bTmby5VTcrGw7Fh2qKaG5YFcxekGauuvZPFMsnZRAVX9iAbdrU6A8X6u"
   },
   "jsonrpc":"2.0",
   "id":"test",
   "method":"sendTransaction"
 }
```

Return value example:
```
 {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
      'transactionHash':'93faedc8b8a80a084a02dfeffd163934746c2163f23a1b6022b32423ec9ae08f'
   }
 }
```

### Estimate fusion

**estimateFusion** allows you to check how many inputs you can fuse for a given threshold. Then you can use that information to use **sendFusionTransaction**. Fusion transactions allow you to optimize your wallet(s) when there are too many small outputs to fit in a transactions.

The **threshold** is the value that determines which outputs will be optimized. Only the outputs, lesser than the threshold value, will be included into a fusion transaction. This value is in atomic units, so 1000 is 0.001000 XUNI.

The **addresses** field is an array of strings, where each string is an address to check for fuse-able outputs. 
Input example:
```
{  
   'params':{  
      'threshold':1000000,
      'addresses':[  
         'XuniijCFkrPPMG2MHqTorB4xxfykXWuLHZepNN9a3sL4azPZjZ7kXZ97Fh2qKaG5YFcxekGauuvZPFMsnZRAVX9iAbdrU42Jr9x'
      ]
    },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'estimateFusion'
 }
```

Return value example:
```
 {
   "jsonrpc":"2.0",
   "id":"test",
   "result":{  
      "totalOutputCount":1000,
      "fusionReadyCount":50
   }
 }
```


### Send fusion transaction

**sendFusionTransaction** allows you to send a fusion transaction, by taking funds from selected addresses and transferring them to the destination address. If there aren't any outputs that can be optimized, **sendFusionTransaction** will return an error. You can use **estimateFusion** to check the outputs, available for the optimization. 

The **threshold** is the value that determines which outputs will be optimized. Only the outputs, lesser than the threshold value, will be included into a fusion transaction. This value is in atomic units, so 1000 is 0.001000 XUNI.

The **addresses** field is an array of strings, where each string is an address to take the funds from. If the container or **addresses**  field contains only one address, **destinationAddress** can be left empty and the funds will return to that address.

Input example:
```
{  
   'params':{  
      'anonymity:0,
      'threshold':1000,
      'addresses':[  
         'XuniijCFkrPPMG2MHqTorB4xxfykXWuLHZepNN9a3sL4azPZjZ7kXZ97Fh2qKaG5YFcxekGauuvZPFMsnZRAVX9iAbdrU42Jr9x'
      ],
      'destinationAddress':'Xuniig4YaJVCKTS8jJRHr6ULC9M7NnQ3bH7g5LzWWn6bTmby5VTcrGw7Fh2qKaG5YFcxekGauuvZPFMsnZRAVX9iAbdrU6A8X6u'
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'sendFusionTransaction'
 }
```

Return value example:
```
 {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
      'transactionHash':'arf23rfeee21312er21243rfeff3dsv34746c2163f23a1b6022b32423ec9ae08f'
   }
 }
```