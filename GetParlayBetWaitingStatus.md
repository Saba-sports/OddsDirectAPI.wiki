This API is to get the parlay waiting status information by vendor transaction ID.

## **Request**
```http request
GET /betting/{version}/GetParlayBetWaitingStatus?vendorTransId=yes_0106
Content-Type: application/json
Authorization: Bearer {JWT token}

```
| Parameter | Format | Length | Mandatory | Description |
| ------ | ------ | ------ | ------ | ------ |
|VendorTransId|string|50|Yes|Specifies the transaction number of the vendor.|

## **Response**
```
{
    "transId": long,
    "sysTransId": long,
    "luckyTransId": long,
    "betStatus": short,
    "parlayInfo": [
        {
            "parlayId": long,
            "ticketStatus": string
        }
    ],
    "singleTicketInfo": [
        {
            "transId": long,
            "ticketStatus": string
        }
    ]
}

```
| Parameter | Format | Description |
| ------ | ------ | ------ |
|transId|long|Specifies the transaction number of saba system.|
|sysTransId|long|Specifies the transaction number of system parlay.|
|luckyTransId|long|Specifies the transaction number of lucky parlay.|
|betStatus|short|Specifies the status of betting.<br>0 ：success ；1 ：fail ；2 ：unknown (need to call **/CheckPlaceBet** to confirm the status)|
|parlayInfo|ParlayInfo Array|Specifies an array of parlay ticket waiting status information.|
|singleTicketInfo|SingleTicketInfo Array|Specifies an array of single ticket waiting status information.|

#### **ParlayInfo**
| Parameter | Format | Description |
| ------ | ------ | ------ |
|parlayId|long|Specifies the parlay ticket id.|
|ticketStatus|string|Specifies the ticket status won/lose/void/running/draw/reject/refund/waiting/null.|

#### **SingleTicketInfo**
| Parameter | Format | Description |
| ------ | ------ | ------ |
|parlayId|long|Specifies the parlay ticket id.|
|ticketStatus|string|Specifies the ticket status won/lose/void/running/draw/reject/refund/waiting/null.|