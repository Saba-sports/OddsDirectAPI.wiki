This API is to get streaming url.

## Request
```http request
GET  /sports/{version}/GetStreaming?sportType=xx&streamingOption=xx&channelCode=xx
Accept: application/json
Accept-Encoding: br, gzip, deflate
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
    "StreamingUrlCN": string,
    "StreamingUrlNonCN": string, 
} 
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|streamingUrlH5|string|Streaming URL for H5|No|—|
|streamingUrlCN|string|Streaming URL for .m3u8 format (For China visitor)|No|—|
|streamingUrlNonCN|string|Streaming URL for .m3u8 format (For non China visitor)|No|—|

