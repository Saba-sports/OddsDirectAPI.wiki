
This API is to get HotCombo recommended tickets information, including parlay combinations, odds, and market details.

## Request
```http request
GET /sports/{version}/GetHotComboRecommendTickets?language=en
Accept: application/json
Authorization: Bearer {JWT token}
```

| Name | Format | Description |
| ------ | ------ | ------ |
|language|string|Specifies the language of the response context.<br>Default: en.<br>Must be a supported language.|

## Response
```
{
    "parlayTicketResult": [
        {
            "cardId": "1102722765-1102737961-1103286932",
            "templateId": "T3-01",
            "combos": [
                {
                    "comboType": "3",
                    "comboTypeName": "3-Fold",
                    "odds": 12.50,
                    "originalOdds": 10.00,
                    "maxBet": 1000.00,
                    "minBet": 10.00,
                    "oddsBoostPercentage": 25
                }
            ],
            "priceInfo": [
                {
                    "marketId": 1102722765,
                    "key": "o",
                    "sportType": 1,
                    "point": 2.5,
                    "betType": 3,
                    "oddsType": 1,
                    "currentPrice": 2.10,
                    "stateCode": 0,
                    "stateMessage": "Success",
                    "legOdds": 2.10,
                    "leagueName": "Premier League",
                    "sportName": "Soccer",
                    "isLive": false,
                    "choiceValue": "Over 2.5",
                    "betTypeName": "Over/Under",
                    "isCashOutEnable": true,
                    "kickOffTime": "2026-11-20T15:00:00",
                    "awayTeamName": "Team B",
                    "homeTeamName": "Team A",
                    "awayId": 1002,
                    "homeId": 1001
                }
            ]
        }
    ]
}
```

| Name | Format | Description |
| ------ | ------ | ------ |
|parlayTicketResult|ParlayTicketRecommendResult[]|Specifies the list of recommended parlay tickets.|

### **ParlayTicketRecommendResult**
```
{
    "cardId": string,
    "templateId": string,
    "combos": HotComboParlayCombo[],
    "priceInfo": HotComboParlayMarketReturn[]
}
```

| Name | Format | Description |
| ------ | ------ | ------ |
|cardId|string|Specifies the identifier of the recommended ticket.|
|templateId|string|Specifies the template identifier of the recommended ticket.|
|combos|HotComboParlayCombo[]|Specifies the parlay combination information of the recommended ticket.|
|priceInfo|HotComboParlayMarketReturn[]|Specifies the market and odds information of the recommended ticket.|

### **HotComboParlayCombo**
```
{
    "comboType": string,
    "comboTypeName": string,
    "odds": decimal,
    "originalOdds": decimal,
    "maxBet": decimal,
    "minBet": decimal,
    "oddsBoostPercentage": int
}
```

| Name | Format | Description |
| ------ | ------ | ------ |
|comboType|string|Specifies the type of the parlay combination.|
|comboTypeName|string|Specifies the name of the parlay combination type.|
|odds|decimal|Specifies the odds of the parlay combination after applying the odds boost.|
|originalOdds|decimal|Specifies the original odds of the parlay combination.|
|maxBet|decimal|Specifies the maximum bet amount for the parlay combination.|
|minBet|decimal|Specifies the minimum bet amount for the parlay combination.|
|oddsBoostPercentage|int|Specifies the odds boost percentage of the parlay combination.|

### **HotComboParlayMarketReturn**
```
{
    "marketId": int,
    "key": string,
    "sportType": int,
    "point": decimal,
    "point2": decimal?,
    "betType": int,
    "oddsType": int,
    "currentPrice": decimal,
    "stateCode": int,
    "stateMessage": string,
    "legOdds": decimal,
    "leagueName": string,
    "sportName": string,
    "isLive": bool,
    "choiceValue": string,
    "betTypeName": string,
    "isCashOutEnable": bool,
    "kickOffTime": DateTime,
    "awayTeamName": string,
    "homeTeamName": string,
    "awayId": int,
    "homeId": int
}
```

| Name | Format | Description |
| ------ | ------ | ------ |
|marketId|int|Specifies the identifier of the market.|
|key|string|Specifies the betting selection key.|
|sportType|int|Specifies the identifier of the sport.|
|point|decimal|Specifies the point spread.|
|point2|decimal?|Specifies the second point spread.<br>This field is omitted when the value is null.|
|betType|int|Specifies the type of the betting.|
|oddsType|int|Specifies the type of odds.|
|currentPrice|decimal|Specifies the current odds price of the selection.|
|stateCode|int|Specifies the status code of the market selection.|
|stateMessage|string|Specifies the status message of the market selection.|
|legOdds|decimal|Specifies the odds of the individual parlay selection.|
|leagueName|string|Specifies the name of the league.|
|sportName|string|Specifies the name of the sport.|
|isLive|bool|Specifies whether the event is live.|
|choiceValue|string|Specifies the display value of the betting selection.|
|betTypeName|string|Specifies the name of the betting type.|
|isCashOutEnable|bool|Specifies whether cash out is enabled for the selection.|
|kickOffTime|DateTime|Specifies the kickoff time of the event.|
|awayTeamName|string|Specifies the name of the away team.|
|homeTeamName|string|Specifies the name of the home team.|
|awayId|int|Specifies the identifier of the away team.|
|homeId|int|Specifies the identifier of the home team.|
