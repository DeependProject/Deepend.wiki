# [Protocol](https://github.com/DeependProject/Deepend/wiki/Protocol)/ADD_DATA

## Description
Used to add data to the server data holders

## Usage
| Variable Type | Variable Description |
| --- | --- |
| String | Authentication Token (UUID) |
| String | Request ID |
| Byte | Category ID |
| String | Provider Path |
| Int | Number of items* |
| String(s)* | Items 

## Returns
| Variable Type | Variable Description |
| --- | --- |
| Byte | Server Response |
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
String: minecraft.lobbies.lobby1
Int: 2
String: playerCount:10
String: motd:Hello World
```

### Server -> Client
```
String: request::0
Byte: GenericResponse#SUCCESS
Byte: (1 << 5) // GameCategory#PROXIES
Int: 2
String: playerCount
String: 10
String: motd
String: Hello World
```