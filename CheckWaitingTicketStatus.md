This API is to get the latest ticket status for waiting ticket from transId.

## Request
```http request
GET  /betting/{version}/CheckWaitingTicketStatus?transId=123456
Accept: application/json
X-Forwarded-For: client ip (If using API via proxy)
Authorization: Bearer {JWT token}
```
| Parameter | Format | Mandatory | Description |
| ------ | ------ | ------ | ------ |
| transId | long | Yes | Specifies the transaction number of saba system. |

## Response
```
{    
    "transId": long,
    "ticketStatus": string
} 
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
| transId | long | Specifies the transaction number of saba system. |
| ticketStatus | string | Specifies the status of the ticket.<br>waiting / running /reject |
