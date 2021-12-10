This API is used to check user balance.

## **Request**
```http request
GET /betting/{version}/CheckUserBalance
Content-Type: application/json
X-Forwarded-For: client ip (If using API via proxy)
Authorization: Bearer {JWT token}
```

## **Response**
```
{
    "currency": int,
    "balance": decimal,
    "outstanding": decimal
}
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
|currency|int|Specifies the Currency.<br>Please refer to **[Currency Table](/nextfortune-evo/SportsbookClientAPI/wiki/Currency_Table)**.|
|balance|decimal|Specifies the user balance.|
|outstanding|decimal|Specifies the withholding amount.|