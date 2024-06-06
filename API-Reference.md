# Key-value format
By default, This project uses key-value content in JSON. Key is always a string, while value can be either string, boolean, double, long or JSON. For 

## Request-Response Architecture

Most of the communication between the main and the auxiliary boards will be based on request/response method.

### Request
Requests generally have the following json structure.

```json
{
    "request-type" : "string",
    "correlation-id" : "string",
    "response-topic" : "string",
    "payload" : {}
}
```
Request are sent topics in the format below:

`sender-id/receiver-id/request`

**sender-id**: ID of the sending device. \
**receiver-id**: ID of the receiving device. \
**request**: request is to indicate that, this is a request and is expecting a response. \

### Response
Response generally have the following json structure.

```json
{
    "request-type" : "string",
    "correlation-id" : "string",
    "payload" : {}
}
```
Response are sent topics in the format below:

`sender-id/receiver-id/response`

**sender-id**: ID of the sending device. \
**receiver-id**: ID of the receiving device. \
**response**: response is to indicate that, this is a response to a request. \

### Request Type

In the Json payload for request above, the _request-type_ field present there can have varying types which are listed in the table below:

| Request Type  | Description |
| ------------- | ------------- |
| GET_CONFIG  | Gets configuration of a device  |
| UPDATE_CONFIG  | Updates configuration of a device(s)  |




