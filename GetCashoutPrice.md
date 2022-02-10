This API is to get cashout price.

## Request
```http request
GET  /cashout/{version}/GetCashoutPrice?transIds=123456
Accept: application/json
X-Forwarded-For: client ip (If using API via proxy)
Authorization: Bearer {JWT token}
```
| Parameter | Format | Mandatory | Description |
| ------ | ------ | ------ | ------ |
| transIds | string | |Specifies the transaction number of Saba system.<br>Split trans by "*,*", ex:1111,2222<br>Return all cashout information by the customer as default.|

## Response
```
{    
    "priceInfo": PriceInfo[] 
} 
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
|priceInfo|PriceInfo array|Specifies the cashout information.|

### **PriceInfo**
```
[
    {
        "transId": long,
        "cashoutStatus": int,
        "cashoutStake": decimal,
        "cashoutPrice": decimal
    }
]
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
| transId | long | Specifies the transaction number of Saba system|
| cashoutStatus | int | Specifies the cashout status.<br>1：CanCashout<br>2：CannotCashout (Currently not support cashout)<br>3：NoCashoutTicket (This ticket not support cashout)<br>4：TicketNotFound|
| cashoutStake | decimal | Specifies the stake of cashout. |
| cashoutPrice | decimal | Specifies the price of cashout. |

## ErrorCode Enumeration
| Error Code| Message | Description | 
| ------ | ------ | ------ |
| E001 | Internal Server Error | The server encountered an unexpected condition that prevented it from fulfilling the request. |
| E002 | Invalid parameter input | The parameter input is invalid or not support. |

[comment]: <> (| B019 | Transaction Id Not Found <br> Transaction Id Not Found; TransId:xxx| The system can not find the transaction Id.<br>Will response which transaction id has a problem when multiple ticket request.|)

[comment]: <> (| B023 | Cashout Price Not Found <br> Cashout Price Not Found; TransId:xxx| The price of cashout is not found.<br>Will response which transaction id has a problem when multiple ticket request. |)

