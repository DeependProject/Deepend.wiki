# Protocol Specification (Channels)
## Data Management
### [ADD_DATA](https://github.com/DeependProject/Deepend/wiki/ADD_DATA)
### [REMOVE_DATA](https://github.com/DeependProject/Deepend/wiki/REMOVE_DATA)
### [GET_DATA](https://github.com/DeependProject/Deepend/wiki/GET_DATA)
### [CHECK_DATA](https://github.com/DeependProject/Deepend/wiki/CHECK_DATA)

## Other
### [AUTHENTICATION](https://github.com/DeependProject/Deepend/wiki/AUTHENTICATION)

## How to send these

### All request should be prefixed with:
| Variable Type | Variable Description |
| --- | --- |
| Int | [Channel ID](https://github.com/DeependProject/Deepend/wiki/Channels) |

For data management, also include (fetched with AUTHENTICATION):

| Variable Type | Variable Description |
| --- | --- |
| String | Authentication Token (UUID) |

### Response Headers
| Variable Type | Variable Description |
| --- | --- |
| Byte | Server Response Code |
| Int | [Channel ID](https://github.com/DeependProject/Deepend/wiki/Channels) |