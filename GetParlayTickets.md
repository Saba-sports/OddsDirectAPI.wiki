This API is to get the latest market information for parlay bet.
* Do not support market_id from the same event.
* Support minimum selections of the markets when placing parlay which comes from GetMarkets.Combo

## **Request**
```http request
GET /betting/{version}/GetParlayTickets
Content-Type: application/json
X-Forwarded-For: client ip (If using API via proxy)
Authorization: Bearer {JWT token}
```
or
```http request
POST /betting/{version}/GetParlayTickets
Content-Type: application/json
Authorization: Bearer {JWT token}
```
#### **use json request**
```
{
  "language": string,
  "parlayTickets": [
    {
      "sportType": int,
      "marketId": int,
      "point": decimal?,
      "key": string,
      "betType": int
    },
    {
      "sportType": int,
      "marketId": int,
      "point": decimal?,
      "key": string,
      "betType": int
    },
   "IsBetBuilderPlus": bool
  ]
}
```

| Parameter | Format | Mandatory | Description                                     |
| ------ | ------ | ------ |-------------------------------------------------|
| language      | string                 | --        | Specifies the language of the response context. |
|parlayTickets|ParlayTicketInfo Array|Yes| Specifies the information of parlay tickets.    |
|IsBetBuilderPlus|bool|No| Specifies whether BetBuilderPlus.    |

#### **ParlayTicketInfo**
| Parameter | Format | Length | Mandatory | Description |
| ------ | ------ | ------ | ------ | ------ |
|sportType|int| |Yes|Specifies the identifier of the sport.|
|marketId|int| |Yes|Specifies the identifier of the market.|
|point|decimal?|8.2| |Specifies the point spread.<br>default is 0.|
|point2|decimal?|8.2| |Specifies the point spread.<br>default is 0.|
|key|string|Yes|10|Specifies the key of the selection.|
|betType|int| |Yes|Specifies the identifier of the betType.|

## **Response**
```
{
    "combos": [
        {
            "comboType": string,
            "comboTypeName": string,
            "price": double,
            "betCount": int,
            "minBet": decimal,
            "maxBet": decimal,
            "abnormalMarketList": ParlayAbnormalMarket[],
            "payoutRate": decimal
        },
        {
            "comboType": string,
            "price": double,
            "betCount": int,
            "minBet": decimal,
            "maxBet": decimal,
            "abnormalMarketList": ParlayAbnormalMarket[],
            "payoutRate": decimal
        }
    ],
    "priceInfo": [
        {
            "stateCode": int,
            "stateMessage": string,
            "currentPrice": decimal,
            "marketId": int,
            "key": string,
            "sportType": int,
            "point": double?,
            "betType": int,
            "oddsType": int,
            "status": string,
            "liveHomeScore": int,
            "liveAwayScore": int,
            "hideLiveScore": bool,
            "aosExcluding": string,
            "isPackagedMatches": bool,
            "eventId": int?
        },
        {
            "stateCode": int,
            "stateMessage": string,
            "currentPrice": decimal,
            "marketId": int,
            "key": string,
            "sportType": int,
            "point": double?,
            "betType": int,
            "oddsType": int,
            "status": string,
            "liveHomeScore": int,
            "liveAwayScore": int,
            "hideLiveScore": bool,
            "aosExcluding" string,
            "isPackagedMatches": bool,
            "eventId": int?
        }
    ],
    "betBuilderPlusInfos": [
        {
            "marketIds": int[],
            "price": decimal,
            "eventId": int
        }
    ],
    "greyOutRules": {},
    "compatibleSelections": {
    "{eventId}": [
        {
            "eventId": int,
            "sportType": int,
            "betType": int,
            "key": string,
            "point": decimal,
            "resourceId": string,
            "homeScore": int,
            "awayScore": int,
            "hideLiveScore": bool
        }
    ]
  }
}
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
|combos|ComboInfo|Specifies an array of combo information.|
|priceInfo|PriceInfo|Specifies an array of price information.|

#### **ComboInfo**
| Parameter     | Format | Description                                                                                            |
|---------------| ------ |--------------------------------------------------------------------------------------------------------|
| comboType     |string| Specifies the information of parlay combo category.please refer to **Parlay Combo Enumeration** below. |
| comboTypeName |string| Specifies the name of parlay combo category.                                                           |
| price         |double| Specifies the price.                                                                                   |
| betCount      |int| Specifies the betting stake count.                                                                     |
| maxBet        |decimal| Specifies the maximum bet amount for the market.                                                       |
| minBet        |decimal| Specifies the minimum bet amount for the market.                                                       |
| abnormalMarketList        |ParlayAbnormalMarket[]|Specifies For Exception:Parlay odds lower than min odds(B039), Please refer to [Exception](/Saba-sports/OddsDirectAPI_CN/wiki/Exception). |
|PayoutRate|decimal|Specifies the Maximum payable rate. |

#### **PriceInfo**
| Parameter | Format | Description |
| ------ | ------ | ------ |
|isPackagedMatches|bool|Specifies the event is a packaged match.|
|stateCode|int|Specifies the stake code of parlay selection.<br>0：OK<br>6：Point is expired<br>12：Odds suspend<br>18：In play changed<br>22：Score change<br>23：Point change|
|stateMessage|string|Specifies the stake code of parlay selection. |
|currentPrice|decimal|Specifies the current price of betting.|
|marketId|int|Specifies the identifier of the market.|
|key|string|Specifies the key of the selection.|
|sportType|int|Specifies the identifier of the sport.|
|point|double?|Specifies the point spread.|
|betType|int|Specifies the type of the betting.|
|oddsType|int|Specifies the type of the odds.<br>>1 : Malay Odds ; 2 : Hong Kong Odds ; 3 : Decimal Odds ; 4 : Indo Odds ; 5 : American Odds|
|status|string|Specifies the status of the market.<br>>running / suspend / closePrice / closed |
|liveHomeScore|int|Specifies the current score of home team.|
|liveAwayScore|int|Specifies the current score of away team.|
|hideLiveScore|bool|Specifies whether the live score of the event is hidden.<br>true: liveHomeScore and liveAwayScore are returned as 0 when they have a value; null stays null.<br>false: liveHomeScore and liveAwayScore return the actual value, based on the home/away score of the event at that moment.<br>The market, odds and bet placement are not affected.<br>Only applies to sportType 2, 3, 4, 24, 26, 28, 32, 47; always false for other sports.|
|aosExcluding|string|Specifies bet types 392, 399, 405, 413, 414, 416, 493, 494, 495, and 644 <br/>when using the "AOS" key—display the score outcomes that are *not* included in the "AOS" category. |
| isPackagedMatches | bool |Specifies the event is a packaged match.|
| eventId |int? |Specifies the identifier of the event.|

#### **ParlayAbnormalMarket**
| Parameter | Format | Description |
| ------ | ------ | ------ |
|marketId|int|Specifies the identifier of the market.|
|minOdds|decimal|Specifies Min odds Setting By Market.|

#### **BetBuilderPlusInfo**
| Parameter | Format | Description |
| ------ | ------ | ------ |
|marketIds|int[]|Specifies the market ids included in this bet builder plus group.|
|price|decimal|Specifies the calculated price of the bet builder plus group.|
|eventId|int|Specifies the identifier of the event.|

#### **GreyOutRules**
| Parameter | Format | Description |
| ------ | ------ | ------ |
|eventId|GreyOutRule Array|Specifies an array of grey out rules under the event.(Deprecated)|

#### **CompatibleSelections**
| Parameter | Format | Description |
| ------ | ------ | ------ |
|eventId| CompatibleMarket Array|Specifies the array of compatible selections that can still be added under this event.|

#### **CompatibleMarket**
| Parameter | Format | Description |
| ------ | ------ | ------ |
|eventId|int|Specifies the identifier of the event.|
|betType|int|Specifies the identifier of the sport.|
|sportType|int|Specifies the type of the betting.|
|key|string|Specifies Bet type selections key.|
|point| decimal |Specifies the point spread.|
|resourceId|string|Used to identify which quarter market belongs to.<br>• Empty string "" or "0": Full Time market (no quarter)<br>• "01", "02", "03", "04": First Quarter, Second Quarter, Third Quarter, Fourth Quarter.|
|homeScore|int|homeScore.|
|awayScore|int|awayScore.|
|hideLiveScore|bool|Specifies whether the live score of the event is hidden.<br>true: homeScore and awayScore are returned as 0 when they have a value; null stays null.<br>false: homeScore and awayScore return the actual value, based on the home/away score of the event at that moment.<br>Only applies to sportType 2, 3, 4, 24, 26, 28, 32, 47; always false for other sports.|