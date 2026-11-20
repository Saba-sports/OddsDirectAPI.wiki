This API is used to retrieve the list of packaged matches.

## Request
```http request
GET  /sports/{version}/GetPackagedMatches?matchid=&language=
Accept: application/json
Accept-Encoding: br, gzip, deflate
X-Forwarded-For: client ip (required if the API is accessed through a proxy)
Authorization: Bearer {JWT token}
```

| Parameter | Description |
| ------ | ------ |
| eventid | The specified event ID |
| language | The language of the response data. Please refer to the [Language Table](/Saba-sports/OddsDirectAPI_CN/wiki/Language-Table) |

## Response
```
[
    {
        "eventId": 133008834,
        "homeId": 15228,
        "awayId": 43911,
        "gameDate": "2026-08-31T22:00:00",
        "homeTeamName": "Defensa y Justicia",
        "awayTeamName": "CA Platense"
    },
    ...
]
```

### **Packaged Matches**

| Name | Format | Description |
| ------ | ------ | ------ |
| eventId | int | Event ID |
| homeId | int | Home team ID |
| awayId | int | Away team ID |
| gameDate | datetime | Match time |
| homeTeamName | string | Home team name |
| awayTeamName | string | Away team name |