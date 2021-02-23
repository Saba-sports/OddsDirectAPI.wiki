Almost same as Login API.

#### Request
```http request
POST /refreshToken
```
#### **use form body method to insert request parameter**
```json
{
    "VendorID":"XXXXX",
    "MemberID":"XXXXX"
}
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
| VendorID | string | Specifies the identifier of the operator. |
| MemberID | string | Specifies the identifier of the member. |

#### Response
```json
{
    "access_token": "{JWT token}",
    "token_type": "Bearer"
}
```