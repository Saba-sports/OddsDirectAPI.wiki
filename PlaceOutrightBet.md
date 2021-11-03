This API is to bet a price on an outright.

## **Request**
```http request
POST /betting/{version}/PlaceOutrightBet?VendorTransId=123456&SportType=2&Orid=1234567&Price=6.25&Stake=10
Content-Type: application/json
Authorization: Bearer {JWT token}
```

| Parameter | Format | Length | Mandatory | Description |
| ------ | ------ | ------ | ------ | ------ |
|VendorTransId|string|50|Yes|Specifies the transaction number of the vendor.|
|SportType|int| |Yes|Specifies the identifier of the sport.|
|Orid|int| |Yes|Specifies the identifier of the outright odds.|
|Price|decimal|8.2|Yes|Specifies the price.|
|Stake|int| |Yes|Specifies the stake amount of the bet.|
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
|betStatus|short|Specifies the status of betting.<br>0 ：success ；1 ：fail ；2 ：unknow(need to call **[/CheckPlaceBet](/nextfortune-evo/SportsbookClientAPI/wiki/CheckPlaceBet)** to confirm the status)| 
|ticketStatus|string|Specifies the initial status of the ticket<br>won/lose/void/running/draw/reject/refund/waiting|
|maxBet|decimal|Specifies the maximum bet amount for the market.|
|minBet|decimal|Specifies the minimum bet amount for the market.