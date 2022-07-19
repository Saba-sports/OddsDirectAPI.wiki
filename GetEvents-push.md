This API is to get event information and including some market information.
* Subscribing to updates and retrieving data in one request via this API.

## Request
```http request
GET  /sports/stream/{version}/GetEvents?query=$filter=sporttype eq 1&includeMarkets=$filter=bettype eq 128&language=cs
Accept: text/event-stream
Accept-Encoding: br, gzip, deflate(If Header is available)
```

| Parameter | Description |
| ------ | ------ |
| query | Specific the query parameters for using odata query format |
| from | Specific the start date of the data. It can be inputted separately.<br>The date time string format should be like: "2021-01-01T00:00:00", encodable |
| until | Specific the end date of the data. It can be inputted separately.<br>The date time string format should be like: "2021-01-01T00:00:00", encodable |
| language | Specific the language of the response content |
| includeMarkets | Specify whether it is necessary to return the market information. <br /> **If the parameter of includeMarkets does not include in the query parameters, market information will be responded by default.** <br /> **includeMarkets = $filter=bettype eq 128;** Market information is returned with conditions specified by parameters. <br /> **includeMarkets = none;** Market information is not returned. |
| token | Get the JWT token through /login or /refreshToken |
## Response
```
id: string\r\n
data: {
    "status": int,
    "message":string,
    "payload": {
        "events":{
            "add": Event[],
            "change":EventChange[],
            "remove":[eventId1,eventId2...]
        },
        "markets": {
            "add": Market[],
            "change":MarketChange[],
            "remove":[marketId1,marketId2...]
        }   
    }
}\r\n\r\n
```
| Name| Format | Description |
| ------ | ------ | ------ |
|id|string|Specifies the serial number of Server Sent Event| 
|data|json||

### Data object
| Name| Format | Description |
| ------ | ------ | ------ |
|status|int|Specifies the status code of the response.|
|message|string|Specifies the message of the status.|
|payload|object| |

#### Payload object
| Name| Format | Description |
| ------ | ------ | ------ |
|evnets|object|Specifies the information of events.|
|markets|object|Specifies the information of markets.|

##### Events object
| Name| Format | Description |
| ------ | ------ | ------ |
|add|Event array|Specifies the event information which be added.<br>- Event class please reference [GetEvents](/Saba-sports/OddsDirectAPI/wiki/GetEvents) response.|
|change|EventChange array|Specifies the event information which be updated.<br>- EventChange class please reference [EventChange](/Saba-sports/OddsDirectAPI/wiki/SSE-EventChange-Information). |
|remove|int array|Specifies the identified of the event which be removed.<br>|

##### Markets object
| Name| Format | Description |
| ------ | ------ | ------ |
|add|Market array|Specifies the market information which be added.<br>- Market class please reference [GetMarkets](/Saba-sports/OddsDirectAPI/wiki/GetMarkets) response.|
|change|MarketChange array|Specifies the market information which be updated.<br>- MarketChange class please reference [MarketChange](/Saba-sports/OddsDirectAPI/wiki/SSE-MarketChange-Information).|
|remove|int array|Specifies the identified of the market which be removed.|

## Status Enumeration
| status | message | Description | 
| ------ | ------ | ------ |
|0|Success|Connect success and continue to get the updated data.|
|1|InitialData|First time to connect and get initial data.|
|3|Reset|Reset connection.|
|97|Invalid Accept-Encoding|Http Status Code = 400<br>The encoding compression format is invalid.|
|98|Invalid OData query attributes|Http Status Code = 400<br>The Odata query attributes are invalid or not support.|
|99|System under maintenance|Http Status Code = 503<br>System is under maintenance.|
|100|Internal Server Error|Http Status Code = 500<br>The server encountered an unexpected condition that prevented it from fulfilling the request.|

* It will return status ```1``` when the first time to connect, and the initial data will be in the add class. When the message of status ```1``` is obtained, the front-end display should be re-rendered using the ```add``` data of the message; the updated data with status=0 will continue to be received in add/change/remove classes.
<br><br>
* If the user disconnects due to the network or other issue:
  * If using browser native javascript EventSource api, without closing the page, the browser will auto-reconnect and add Last-Event-Id in the header. Server will base on the Last-Event-Id and resend the missing data to client.
  * If using other languages or frameworks, need to create the reconnection mechanism and add Last-Event-Id into the header by themselves.
  * If cannot find the Last-Event-Id, it will reset the connection by status ```3```, and the data is initial data, the front-end display should be re-rendered using the ```add``` data of the message.
