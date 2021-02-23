The Login API is used to grant access to the sportsbook part of an application.
The request should contain the unique identifier of the operator and the identifier of the member.
The token is signed with a secret and returned to the operator, allowing the player to access the respective resources.

#### Request
```http request
POST /login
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