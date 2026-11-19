
This API is to get sold-out ticket information based on the specified card IDs and hot combos type.

## Request
```http request
POST /sports/{version}/GetSoldOutTickets
Content-Type: application/json
Accept: application/json
Accept-Encoding: br, gzip, deflate
X-SiteName: {siteName}
X-MemberId: {memberId}
X-SiteBrand: {siteBrand}
Authorization: Bearer {JWT token}
```

| Parameter | Description |
| ------ | ------ |
| X-SiteName | Specifies the name of the site. |
| X-MemberId | Specifies the identifier of the member. |
| X-SiteBrand | Specifies the brand of the site. |

### **Request Body**
```json
{
    "cardIds": "1102722765-1102737961-1103286932",
    "hotCombosType": 0
}
```

| Name | Format | Description |
| ------ | ------ | ------ |
|cardIds|string|Specifies the card IDs to check for sold-out tickets. Cannot be null, empty, or whitespace.|
|hotCombosType|HotCombosTypeEnum|Specifies the type of hot combos.<br>0: MixParlay<br>1: BetBuilderPlus<br>Accepts the enum name (case-insensitive) or its numeric value.|

## Response
```
{
    "soldOutTickets": [
        "1102722765-1102737961-1103286932"
    ]
}
```

| Name | Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|soldOutTickets|string[]|Specifies the list of sold-out ticket card IDs.<br>Returns an empty array when no sold-out tickets are found.|No|—|
  