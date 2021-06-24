
### Request
```http request
POST /login
Content-Type: application/json
```
#### **use json request **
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