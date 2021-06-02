Almost same as Login API.

### Request
```http request
POST /refreshToken
```
#### **use form body method to insert request parameter**
```json
{
    "vendor_id":"XXXXX",
    "vendor_member_id":"XXXXX"
}
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
| vendor_id | string | Specifies the identifier of the operator. |
| vendor_member_id | string | Specifies the identifier of the member. |

### Response
```json
{
    "access_token": "{JWT token}",
    "token_type": "Bearer"
}
```