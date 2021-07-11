This API is to get streaming url.

## Request
```http request
GET  /sports/{version}/GetStreaming
Accept: application/json
Authorization: Bearer {JWT token}
```
| Parameter | Format | Mandatory | Description |
| ------ | ------ | ------ | ------ |
|sportType|int|Yes|Specifies the identifier of the sport.|
|streamingOption|int|Yes|Specifies the identifier of the streaming.|
|channelCode|string|Yes|Specifies the code of the streaming.|

## Response
```
{    
    "StreamingUrlH5": string,
    "StreamingUrlHls": string,
    "StreamingUrlHlsCN": string,
    "StreamingUrlCN": string,
    "StreamingUrlNonCN": string, 
} 
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|streamingUrlH5|string|Streaming URL for H5|No|—|
|streamingUrlHls|string|Streaming URL for HLS (non China visitor)|No|—|
|streamingUrlHlsCN|string|Streaming URL for HLS format (For China Visitor)|No|—|
|streamingUrlCN|string|Streaming URL for .m3u8 format (For China visitor)|No|—|
|streamingUrlNonCN|string|Streaming URL for .m3u8 format (For non China visitor)|No|—|

