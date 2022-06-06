This API is for getting authorize token, and the token is valid for ten minutes﻿, reusable within ten minutes.

### Request
```http request
POST /login
Content-Type: application/json
X-Forwarded-For: client ip (If using API via proxy)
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