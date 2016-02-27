# [Protocol](https://github.com/DeependProject/Deepend/wiki/Protocol)/REMOVE_DATA

## Description
Used to remove data from the server data holders

## Usage
| Variable Type | Variable Description |
| --- | --- |
| String | Request ID |
| Byte | Category ID |
| Strings | Strings making the path |

## Returns
| Variable Type | Variable Description |
| --- | --- |
| String | Echoed Request ID |
| Byte | GenericResponse => Success Status |

If Success Status => FAILURE

| Variable Type | Variable Description |
| --- | --- |
| String | Error Message |

If Success Status => SUCCESS

| Variable Type | Variable Description |
| --- | --- |
| Byte | Category ID |
| Int | Number of item pairs* |
| String pairs* | Items |

String Pairs = Two separate strings, where the first one is the key and the second is the value

## Example
### Client -> Server
```
String: request::0
Byte: (1 << 5) // GameCategory#PROXIES
String: minecraft
String: lobbies
String: lobby1
String: motd
```

### Server -> Client
```
String: request::0
Byte: GenericResponse#SUCCESS
Byte: (1 << 5) // GameCategory#PROXIES
Int: 1
String: motd
String: Hello World
```