This API is to get cashout information.

## Request
```http request
GET  /cashout/{version}/GetCashoutInfo?transId=123456
Accept: application/json
X-Forwarded-For: client ip (If using API via proxy)
Authorization: Bearer {JWT token}
```
| Parameter | Format | Mandatory | Description |
| ------ | ------ | ------ | ------ |
| transIds | string | Yes |Specifies the transaction number of Saba system.<br>Split trans by "*,*", ex:1111,2222 |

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
        "key": string,
        "transId": long,
        "cashoutEnabled": bool,
        "minStake": int,
        "maxStake": int,
        "cashoutRate": decimal
    }
]
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
| key | string | Specifies the key of the cashout information. |
| transId | long | Specifies the transaction number of Saba system|
| cashoutEnabled | bool | Specifies whether the cashout is currently enabled or not.|
| minStake | int | Specifies the minimum stake that might be partially cashed out.|
| maxStake | int | Specifies the maximum stake that might be partially cashed out.|
| cashoutRate| decimal | Specifies the rate of cashout. |

## ErrorCode Enumeration
| Error Code| Message | Description | 
| ------ | ------ | ------ |
| E001 | Internal Server Error | The server encountered an unexpected condition that prevented it from fulfilling the request. |
| E002 | Invalid parameter input | The parameter input is invalid or not support. |
| B019 | Transaction Id Not Found <br> Transaction Id Not Found; TransId:xxx| The system can not find the transaction Id.<br>Will response which transaction id has a problem when multiple ticket request.|
| B023 | Cashout Price Not Found <br> Cashout Price Not Found; TransId:xxx| The price of cashout is not found.<br>Will response which transaction id has a problem when multiple ticket request. |

