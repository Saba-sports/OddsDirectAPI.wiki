This API is to sell ticket back.

## Request
```http request
POST  /cashout/{version}/SellBack?transId=123456&sellStake=10&cashoutRate=0.7&key=xxxxx
Accept: application/json
X-Forwarded-For: client ip (If using API via proxy)
Authorization: Bearer {JWT token}
```
| Parameter | Format | Mandatory | Description |
| ------ | ------ | ------ | ------ |
| transId | long | Yes | Specifies the transaction number of saba system. |
| sellStake | int | Yes | Specifies the stake which wants to sell. |
| cashoutRate | decimal | Yes | Specifies the rate of cashout which from `/GetCashoutInfo`. |
| key | string | Yes | Specifies the key of the cashout information which from `/GetCashoutInfo` |

## Response
```
{    
    "transId": long,
    "sellingStatus":  int,
    "soldStake": decimal,
    "paid":decimal,
    "cashoutInfomation":PriceInfo
} 
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
| transId | long | Specifies the key of the cashout information. |
| sellingStatus | int | Specifies the status of the selling cashout ticket.<br>0:Waiting, 1：Accept, 2：Reject, 3：Void, 4：New Offer|
| soldStake | decimal | Specifies the stake of the selling cashout ticket. |
| paid | decimal | Specifies the paid of the selling cashout. |
| cashoutInfomation | PriceInfo | Specifies the new cashout information.<br>Only return when sellingStatus is 4 (New Offer). |

### **PriceInfo**
```
{
    "key": string,
    "transId": long,
    "cashoutEnabled": bool,
    "minStake": int,
    "maxStake": int,
    "cashoutRate": decimal
}
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
| key | string | Specifies the key of the cashout information. |
| transId | long | Specifies the transaction number of saba system|
| cashoutEnabled | bool | Specifies whether the cashout is currently enabled or not.|
| minStake | int | Specifies the minimum stake that might be partially cashed out.|
| maxStake | int | Specifies the maximum stake that might be partially cashed out.|
| cashoutRate| decimal | Specifies the rate of cashout. |

## ErrorCode Enumeration
| Error Code| Message | Description | 
| ------ | ------ | ------ |
| E001 | Internal Server Error | The server encountered an unexpected condition that prevented it from fulfilling the request. |
| E002 | Invalid parameter input | The parameter input is invalid or not support. |
| B019 | Transaction Id Not Found | The system can not find the transaction Id.|
| B025 | Cannot Cashout | The ticket cannot be cashout. |
| B027 | Cashout Account Not Found | The customer can not cashout. |


