This API is to bet a single event.

## **Request**
```http request
POST /betting/{version}/PlaceBet?VendorTransId=123456&SportType=2&MarketId=312477279&Price=6.25&Point=0.0&Key=h&Stake=10&oddsType=4
Content-Type: application/json
Authorization: Bearer {JWT token}
```

| Parameter | Format | Length | Mandatory | Description |
| ------ | ------ | ------ | ------ | ------ |
|VendorTransId|string|50|Yes|Specifies the transaction number of the vendor.|
|SportType|int| |Yes|Specifies the identifier of the sport.|
|MarketId|int| |Yes|Specifies the identifier of the market.|
|Price|decimal|8.2|Yes|Specifies the price.|
|Point|decimal|8.2|Yes|Specifies the point spread.|
|Key|string|10|Yes|Specifies the key of the selection.|
|Stake|int| |Yes|Specifies the stake amount of the bet.|
|OddsOption|int| |--|<p>Specifies the option of the betting when odds change.</p><p>0：reject odds change (default) ; 1：accept only better odds ; 2：accept any change odds </p>|
|OddsType|int| |--|<p>Specifies the type of the odds.</p><p>0 : by member setting (default) ; 1 : Malay Odds ; 2 : Hong Kong Odds ; 3 : Decimal Odds ; 4 : Indo Odds ; 5 : American Odds</p>|
|Language|string| |--|Specific the language of the response context.|

## **Response**
```
{
    "betPrice": decimal,
    "transId": long,
    "currentPrice": decimal,
    "stake": decimal,
    "betStatus": short,
    "betAcceptSecond": int,
    "ticketStatus": string,
    "maxBet": decimal,
    "minBet": decimal
}
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
|betPrice|decimal|Specifies the odds price of betting.|
|transId|long|Specifies the transaction number of saba system.|
|currentPrice|decimal|Specifies the current price of betting.|
|stake|decimal|Specifies the stake amount of the bet.|
|betStatus|short|Specifies the status of betting.<br>0 ：success ；1 ：fail ；2 ：unknow (need to call **[/CheckPlaceBet](/nextfortune-evo/SportsbookClientAPI/wiki/CheckPlaceBet)** to confirm the status)|
|betAcceptSecond|int|Specifies the waiting time of betting.|
|ticketStatus|string|Specifies the initial status of the ticket<br>won/lose/void/running/draw/reject/refund/waiting|
|maxBet|decimal|Specifies the maximum bet amount for the market.|
|minBet|decimal|Specifies the minimum bet amount for the market.|