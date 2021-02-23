This API is to get market information including odds data.

## Request
```http request
GET  /SportsBook/GetMarkets?query=$filter=eventId eq 38255274 and bettype eq 127&language=cs
Accept: application/json
Authorization: Bearer {JWT token}
```

| Parameter | Description |
| ------ | ------ |
| query | Specific the query parameters for using odata query format |
| from | Specific the start date of the data. It can be inputted separately |
| until | Specific the end date of the data. It can be inputted separately |
| language | Specific the language of the response context |

## Response
```
{    
    "markets": Market[]   
} 
```
| Name| Format | Description |
| ------ | ------ | ------ |
| markets | array| Specifies the information of market |

### **Market**
```
{
	"eventId": int,
	"betType": int,
	"betTypeName": string,
	"sportType": int,
	"marketId": int,
	"maxBet": decimal,
	"isLive": bool,
	"marketStatus": string,
	"gameMap": short?,
	"gameRound": short?,
	"resourceId": string,
	"category": int,
	"sort": int,
	"combo": int,
	"selections": SelectionInfo[]
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|sportType|int|Specifies the identifier of the sport.|Yes|$filter=sporttype eq 1|
|eventId|int|Specifies the identifier of the event.|Yes|$filter=eventid eq 38255274|
|betType|int|Specifies the type of the betting|Yes|$filter=bettype eq 128|
|betTypeName|string|Specifies the name of the betting.|No|—|
|marketId|int|Specifies the identifier of the market.|Yes|$filter=marketed eq 274175476|
|maxBet|decimal|Specifies the maximum bet amount for the market.|No|—|
|isLive|bool|Specifies whether the game is live.|Yes|$filter=islive eq true|
|marketStatus|string|Specifies the status of the market.<br>running / suspend / closePrice / closed|No|—|
|gameMap|short?|Specifies the map of game; Only for E-Sport<br><br>when sport type = 43 and bet type in 9001-9100 |No|—|
|gameRound|short?|Specifies the round of game; Only for E-Sport<br><br>when sport type = 43 and bet type = 9007, 9011, 9027, 9062, 9068, 9070, 9071, 9072, 9073, 9077|No|—|
|resourceId|string|Specifies the identifier of resource.|No|—|
|category|int|Specifies the category of bet choices.<br><br>0: None ; 1: FullTime ; 2: Half ; 3: Corners ; 4: Bookings ; 5: Intervals ; 6: Specials ; 7: Players ; 8: ExtraTime ; 9: FastMarket ; 10: Quarter ; 11~19: E-Sports Map 1~9|No|—|
|sort|int|Specifies the ranking bet type.<br><br>when bet type=1,3,7,8 and have multiple point.|No|—|
|combo|int|Specifies the minimum selections of the market when placing parlay.|No|—|
|selections|SelectionInfo[]|Specifies the information of bet choices.|No|—|

#### **SelectionInfo**
```
[
	{
	    `"key": string,
	    `"keyName": string,
	    `"point": decimal,
	    `"point2": decimal?,
	    `"oddsPrice": OddsPriceInfo
	}
]
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|key|string|Specifies Bet type selections key.|No|—|
|keyName|string|Specifies the name of the selections key.|No|—|
|point|decimal|Specifies the point spread.|No|—|
|point2|decimal?|Specifies the point spread 2. <br>Only for bet type=646;<br> point=HDP, point2=OU|No|—|
|oddsPrice|OddsPriceInfo|Specifies the information of odds.|No|—|

##### **OddsPriceInfo**
```
{
	"parlayPrice": double,
	"malayPrice": double,
	"hongKongPrice": double,
	"decimalPrice": double,
	"indoPrice": double,
	"americanPrice": double
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|parlayPrice|double|Specifies the price of parlay price.|No|—|
|malayPrice|double|Specifies the price of Marlay odds type|No|—|
|hongKongPrice|double|Specifies the price of Decimal odds type.|No|—|
|decimalPrice|double|Specifies the price of Hong Kong odds type.|No|—|
|indoPrice|double|Specifies the price of Indo odds type.|No|—|
|americanPrice|double|Specifies the price of American odds type.|No|—|