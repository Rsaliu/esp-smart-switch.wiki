# Key-value format
By default, This project uses key-value content in JSON. Key is always a string, while value can be either string, boolean, double, long or JSON. For 

## Request-Response Architecture

Most of the communication between the main and the auxiliary boards will be based on request/response method.

### Request
Requests generally have the following JSON structure.

```json
{
    "request-type" : "string",
    "correlation-id" : "string",
    "response-topic" : "string",
    "payload" : {}
}
```
Request are sent topics in the format below:

`smart-switch/receiver-id/sender-id/request`

**sender-id**: ID of the sending device. \
**receiver-id**: ID of the receiving device. \
**request**: request is to indicate that, this is a request and is expecting a response.  

### Response
Response generally have the following JSON structure.

```json
{
    "request-type" : "string",
    "correlation-id" : "string",
    "payload" : {}
}
```
Response are sent topics in the format below:

`smart-switch/receiver-id/sender-id/response`

**sender-id**: ID of the sending device. \
**receiver-id**: ID of the receiving device. \
**response**: response is to indicate that, this is a response to a request.  

### Request Type

In the Json payload for request above, the _request-type_ field present there can have varying types which are listed in the table below:

| Request Type  | Description |
| ------------- | ------------- |
| GET_CONFIG  | Gets configuration of a device  |
| UPDATE_CONFIG  | Updates configuration of a device(s)  |

#### GET_CONFIG request

This request is sent by downstream devices to get configuration from the server.

Sample request:

```json
{
    "request-type" : "GET_CONFIG",
    "correlation-id" : "0721c215-7b1f-4270-a368-02c8302406f8",
    "response-topic" : "smart-switch/receiver-id/sender-id/response",
}
```
**Note**: Some requests do not have to have a payload field, as in the case of GET_CONFIG, there is no need for a payload. However, the payload can be added if necessary in the future.

Sample response:

```json
{
    "request-type" : "GET_CONFIG",
    "correlation-id" : "0721c215-7b1f-4270-a368-02c8302406f8",
    "payload" : {
                 "device-info" : {
                                   "device-name" : "string",
                                   "device-type" : "TYPE_1|TYPE_2",
                                   "role" : "MAIN|AUX",
                                 },
                 "site-info" : {
                                   "site-id" : "string",
                                   "site-name" : "string",
                                 },
                 "connected-load" : [
                                      {
                                        "name" : "string",
                                        "capacity" : "string",
                                        "type":"AC|DC",
                                        "port":"PORT_1|PORT_2|PORT_N",
                                      }
                                 ],
                 "ports" : [
                                      {
                                        "port" : "PORT_1",
                                        "type" : "GPIO|USART|SPI|I2C",
                                      }
                                 ],

                }
}
```




