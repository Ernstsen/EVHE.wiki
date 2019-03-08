The system contains multiple servers, which all have APIs. These APIs can be found on this page. Communication is through REST.

# Key Server

## Request Public key
Request that requests the key-server to send a public-key to be used in the voting session.
 
 | key    |            value            |
 |:------:| :---------------------------|
 | Type   | GET                         |
 | Path   | /publicKey                  |
 | Params | None                        |
 | Resp   | Hexadecimal public key      |
 | Code   | 200/500                     |

## CalculateResult
Request that requests the key-server to send a public-key to be used in the voting session.
 
 | key    |            value            |
 |:------:| :---------------------------|
 | Type   | POST                        |
 | Path   | /result                     |
 | Params | None                        |
 | Body   | Encrypted sum of all votes  |
 | Resp   | Sum of all votes            |
 | Code   | 200/500                     |

# Public Server
## Request Public key
Request that requests the public server to send a public-key to be used in the voting session.

404 is returned if the server does not yet have a public key in store
 
 | key    |            value            |
 |:------:| :---------------------------|
 | Type   | GET                         |
 | Path   | /publicKey                  |
 | Params | None                        |
 | Resp   | Hexadecimal public key      |
 | Code   | 200/404/500                 |

## Vote
Request that posts an encrypted vote to the public server.

Returns `403: Permission Denied` if vote has already been cast

 | key    |            value            |
 |:------:| :---------------------------|
 | Type   | POST                        |
 | Path   | /vote                       |
 | Params | None                        |
 | Body   | Tuple: (ID, Encrypted vote) |
 | Resp   | Empty                       |
 | Code   | 200/403/500                 |
