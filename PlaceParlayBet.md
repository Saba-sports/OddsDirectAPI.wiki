This API is to bet on parlay events.

## **Request**
```http request
POST  /betting/{version}/PlaceParlayBet
Content-Type: application/json
X-Forwarded-For: client ip (If using API via proxy)
Authorization: Bearer {JWT token}
```
**use json request**
```
{
    "betInfo": 
    {
        "isHotCombo": bool,
        "vendorTransId": string,
        "priceOption": int,
        "cardId": string,
        "templateId": string,
        "tickets": [
        {
            "sporttype": int,
            "marketid": int,
            "point": decimal,
            "key": string,
            "price": decimal,
            "betType": int
        }, 
        {
            "sporttype": int,
            "marketid": int,
            "point": decimal,
            "key": string,
            "price": decimal,
            "betType": int
        }],
        "combos": [
        {
            "combotype": string,
            "stake": int
        }],
        "language": string,
        "BetBuilderPlusInfos": [
        {
            "marketIds": int[],
            "price": decimal,
            "eventId": int
        }
        ]
    },
    "isBetBuilderPlus": bool
    }
}
```
| Parameter | Format | Mandatory | Description |
| ------ | ------ | ------ | ------ |
|betInfo|BetInfo|Yes|Specifies an array of bet information.|
|isBetBuilderPlus|bool|No|Specifies whether BetBuilderPlus.|

#### **BetInfo**
| Parameter | Format | Length | Mandatory | Description                                                                                                                                                                                                                                  |
| ------ | ------ | ------ | ------ |----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|vendorTransId|string|50|Yes| Specifies the transaction number of the vendor.<br> When connection timeout, please use this ID to use [/CheckPlaceBet](/Saba-sports/OddsDirectAPI/wiki/CheckPlaceBet) to confirm the status of the bet. Recommended to use a unique value . |
|priceOption|byte|byte|--| Specifies the option of the betting when odds change.<br>0：reject odds change (default) ; 1：accept better odds ; 2：accept any odds change 
|cardId|string||Yes(hotCombo)|Specifies hotCombo card id.|
|templateId|string||Yes(hotCombo)|Specifies whether hotCombo templated id.|
|isHotCombo|bool||--|Specifies whether HotCombo.|                     
|                                                                                 |
|tickets|Tickets Array| |Yes| Specifies an array of the ticket information.                                                                                                                                                                                                |
|combos|Combos Array| |Yes| Specifies an array of combo information.                                                                                                                                                                                                     |
|language|string| |--| Specific the language of the response context.                                                                                                                                                                                               |
|BetBuilderPlusInfos|BetBuilderPlusInfo Array| |--| Specifies an array of bet builder plus information (when isBetBuilderPlus = true).                                                                                                                                                                                              |
##### **Tickets**
| Parameter | Format | Length | Mandatory | Description |
| ------ | ------ | ------ | ------ | ------ |
|sportType|int| |Yes|Specifies the identifier of the sport.|
|marketId|int| |Yes|Specifies the identifier of the market.|
|point|decimal|8.2|Yes|Specifies the point spread.|
|point2|decimal|8.2|Yes|Specifies the secondary point spread.(if applicable).default is null.|
|key|string|10|Yes|Specifies the key of the selection.|
|price|decimal|8.2|Yes|Specifies the price.|
|betType|int| |Yes|Specifies the identifier of the betType.|

##### **Combos**
| Parameter | Format | Length |Mandatory | Description |
| ------ | ------ | ------ | ------ | ------ |
|comboType|string| |Yes|Specifies the name of parlay combo category.<br>please refer to **[Parlay Combo Enumeration](/Saba-sports/OddsDirectAPI/wiki/Parlay-Combo-Enumeration)** below.|
|stake|int| |Yes|Specifies the calculated price of the bet builder plus group.|

##### **BetBuilderPlusInfo**
| Parameter | Format | Length |Mandatory | Description |
| ------ | ------ | ------ | ------ | ------ |
|marketIds|int[]| |Yes|Specifies the market ids included in this bet builder plus group.|
|price|decimal| |Yes|Specifies the price of the bet.|
|eventId|decimal| |Yes|Specifies the identifier of the event.|

## **Response**
```
{
    "transId": long,
    "sysTransId": long,
    "luckyTransId": long,
    "totalStake": int,
    "maxBet": decimal,
    "minBet": decimal,
    "betStatus": short,
    "parlayBetAcceptSec": int,
    "parlayTicketStatus": string,
    "singleTickets": SingleTicketInfo[],
    "currentCombos": CurrentComboInfo[],
    "priceInfo": PriceInfo[],
}
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
|transId|long|Specifies the transaction number of saba system.|
|sysTransId|long|Specifies the transaction number of system parlay|
|luckyTransId|long|Specifies the transaction number of lucky parlay.|
|totalStake|int|Specifies the total amount of stake.|
|maxBet|decimal|Specifies the maximum bet amount for the market.|
|minBet|decimal|Specifies the minimum bet amount for the market.|
|betStatus|short|Specifies the status of betting.<br>0 ：success ；1 ：fail |
|parlayBetAcceptSec|int|Specifies the waiting time of betting parlay.|
|parlayTicketStatus|string|Specifies the status of parlay ticket.<br>running / waiting|
|singleTickets|SingleTicketInfo Array|**Lucky Parlay** only.<br>Specifies an array of single ticket information.|
|currentCombos|CurrentComboInfo Array|Specifies an array of current parlay bet combos.|
|priceInfo|PriceInfo Array|Specifies an array of current price information.|

#### **SingleTicketInfo**
```
[
    {
        "transId": long,
        "price": double,
        "stake": int,
        "maxBet": decimal,
        "minBet": decimal,
        "ticketStatus": string,
    }
]
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
| TransId | long | Transaction ID of this single bet ticket|
| Price | double | The price of this single bet ticket|
| Stake | int |	The betting stake of this single bet ticket|
| MaxBet | decimal | The maximum bet amount for this single bet ticket|
| MinBet | decimal | The minimum bet amount for this single bet ticket |
| TicketStatus | string | Initial status of the ticket<br>running/reject/waiting|

#### **CurrentComboInfo**
```
[
    {
        "comboPrice": double,
        "comboType": string,
        "comboTypeName" : string,
        "stake": int,
        "betCount": int,
        "maxBet": decimal,
        "abnormalMarketList": ParlayAbnormalMarket[]
    }
]
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
|comboPrice|double|Specifies the combination of the parlay odds |
|comboType|string|<p>Specifies the information of the parlay combo category.</p><p>please refer to **Parlay Combo Enumeration** below. </p>|
|comboTypeName|string|Specifies the name of parlay combo category.                                                           |
|stake|int|Specifies the stake amount of the bet.|
|betCount|int|Specifies the betting stake count. |
|maxBet|decimal|Specifies the maximum bet amount for the market.|
|abnormalMarketList|ParlayAbnormalMarket[]|Specifies For Exception:Parlay odds lower than min odds(B039), Please refer to [Exception](/Saba-sports/OddsDirectAPI_CN/wiki/Exception). |

#### **PriceInfo**
```
[
    {
        "stateCode": int,
        "stateMessage": string,
        "currentPrice": decimal,
        "marketId": int,
        "key": string,
        "sportType": int,
        "point": decimal,
        "betType": int,
        "oddsType": int,
        "status": string,
        "liveHomeScore": int,
        "liveAwayScore": int,
        "hideLiveScore": bool
    }
]
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
|stateCode|int|Specifies the stake code of parlay selection.<br>0：OK<br>6：Point is expired<br>8：Odds change<br>12：Odds suspend<br>17：Odds error<br>18：In play changed<br>22：Score change<br>23：Point change|
|stateMessage|string|Specifies the stake code of parlay selection. |
|currentPrice|decimal|Specifies the current price of betting.|
|marketId|int|Specifies the identifier of the market.|
|key|string|Specifies the key of the selection.|
|sportType|int|Specifies the identifier of the sport.|
|point|decimal|Specifies the point spread.|
|betType|int|Specifies the type of the betting.|
|oddsType|int|Specifies the type of the odds.<br>1 : Malay Odds ; 2 : Hong Kong Odds ; 3 : Decimal Odds ; 4 : Indo Odds ; 5 : American Odds|
|status|string|Specifies the status of the market.<br>running / suspend / closePrice / closed |
|liveHomeScore|int|Specifies the current score of home team.|
|liveAwayScore|int|Specifies the current score of away team.|
|hideLiveScore|bool|Specifies whether the live score of the event is hidden.<br>true: liveHomeScore and liveAwayScore are returned as 0 when they have a value; null stays null.<br>false: liveHomeScore and liveAwayScore return the actual value, based on the home/away score of the event at that moment.<br>The market, odds and bet placement are not affected.<br>Only applies to sportType 2, 3, 4, 24, 26, 28, 32, 47; always false for other sports.|
#### **ParlayAbnormalMarket**
| Parameter | Format | Description |
| ------ | ------ | ------ |
|marketId|int|Specifies the identifier of the market.|
|minOdds|decimal|Specifies Min odds Setting By Market.|