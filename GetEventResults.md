This API is to get event results.
* Only support query the results within the last 12 days.

## Request
```http request
GET  /sports/{version}/GetEventResults?from=2022-01-01&until=2022-01-02&language=cs
Accept: application/json
Accept-Encoding: br, gzip, deflate
X-Forwarded-For: client ip (If using API via proxy)
Authorization: Bearer {JWT token}
```

| Parameter | Format | Mandatory | Description |
| ------ | ------ | ------ | ------ |
| from | DateTime | Yes |Specific the start date of the data. (GMT+0)<br>The date time string format should be like: "2021-01-01T00:00:00" |
| until | DateTime | Yes |Specific the end date of the data. (GMT+0)<br>The date time string format should be like: "2021-01-01T00:00:00" |
| language | string | |Specific the language of the response context, default is "**en**".<br>Please refer to [Language Table](/Saba-sports/OddsDirectAPI/wiki/Language-Table).|
| query | string | |Specific the query parameters for using odata query format.<br>Will query **soccer** as default.| 

[comment]: <> (| sportType | int | Yes | Specific the identifier of the sport. |)

## Response
```
{ 
    "result": [ 
        { 
            "sportType": int, 
            "sportName": string, 
            "leagueId": int, 
            "leagueName": string, 
            "countryCode": string, 
            "eSportGroup": int?, 
            "gameSession": int, 
            "isTest": bool, 
            "leagueIconUrl": string,
            "leagueSort": int | null,
            "events": [ 
                { 
                    "eventId": int, 
                    "childMatchType": int,
                    "isPackagedMatches": bool,
                    "homeId": int, 
                    "homeName": string, 
                    "homeIconUrl": string,
                    "awayId": int, 
                    "awayName": string, 
                    "awayIconUrl": string,
                    "htHomeScore": string, 
                    "htAwayScore": string, 
                    "homeScore": string, 
                    "awayScore": string, 
                    "firstHomeScore": string, 
                    "firstAwayScore": string, 
                    "secondHomeScore": string, 
                    "secondAwayScore": string, 
                    "homeGameScore": string, 
                    "awayGameScore": string, 
                    "sessionScores": [ 
                        { 
                            "homeScore": string, 
                            "awayScore": string, 
                            "isRefund": bool 
                        } 
                    ], 
                    "overTimeScores": [ 
                        { 
                            "homeScore": string, 
                            "awayScore": string, 
                            "isRefund": bool 
                        } 
                    ], 
                    "gameStatus": string, 
                    "winDetail": string 
                    "eventTime": dateTime, 
                    "soccerDetail": { 
                        "firstGoal": string, 
                        "lastGoal": string, 
                        "firstHtGoal": string, 
                        "lastHtGoal": string, 
                        "goalSequence": string, 
                        "cornerSequence": string, 
                        "penaltySequence": string, 
                        "firstGoalMethod": string, 
                        "firstGoalScorerPlayer": string, 
                        "specialData": [ 
                            { 
                                "leagueId": int, 
                                "leagueName": string, 
                                "eventId": int,
                                "childMatchType": int,
                                "isPackagedMatches": bool,
                                "homeId": int, 
                                "homeName": string, 
                                "awayId": int, 
                                "awayName": string, 
                                "htHomeScore": string, 
                                "htAwayScore": string, 
                                "homeScore": string, 
                                "awayScore": string, 
                                "sort": int, 
                                "status": string 
                            } 
                        ],
                        "deathSuddenPenaltySequence": string,
                        "isPenaltyHandicap": bool,
                        "isPenaltyOverUnder": bool
                    }, 
                    "eSportMapDetail": { 
                        "maps": [ 
                            { 
                                "map": int, 
                                "homeScore": string 
                                "awayScore": string 
                                "status": string 
                            } 
                        ] 
                    },
                    "playerDetails": {
                        "1302599": {
                            "points": null,
                            "assists": null,
                            "rebounds": null,
                            "threePtFgMade": "8",
                            "blocks": null,
                            "steals": null,
                            "otherInfo": "1302599,918747",
                            "playerId": "1302599",
                            "teamId": "918747",
                            "playerName": "Player A (Aces)",
                            "teamName": "Las Vegas Aces (W)"
                        }
                    },
                    "baseballHits": {
                        "homeScore": string, 
                        "awayScore": string,
                        "isRefund": bool
                    }
                } 
            ] 
        } 
    ] 
} 
```
| Parameter | Format | Description | 
| ------ | ------ | ------ | 
| result | Object Array| Specifies the  result information of the events result.|

### Result Object
| Parameter | Format | Description | Queryable |  Query Example |
| ------ | ------ | ------ | ------ | ------ |
|sportType|int|Specifies the identifier of the sport.|Yes|$filter=sporttype eq 1|
|sportName|string|Specifies the name of the sport.|Yes|$filter=sportname eq 'Soccer'|
|leagueId |int|Specifies the identifier of the league.|Yes|$filter=leagueid eq 1|
|leagueName |string|Specifies the name of the league.|Yes|$filter=leaguename eq '*UEFA CHAMPIONS LEAGUE' or $filter=contains(leaguename,'NBA')|
|countryCode|string|Specifies the identifier of the country.|No| — |
|eSportGroup|int?|Specifies the information of league.<br/> [eSportGroup](#eSportGroup) |No| — |
|gameSession|int|Specifies the total games of the event.|No| — |
|isTest|bool|Specifies whether the event is test.|No| — |
|leagueIconUrl|string|Specifies the URL of the league image.<br>If the image not found, please change to use default url.<br>{domain}/LeagueImg/league_flag.png <br>Please replace domain with the domain returned by leagueIconUrl |No|-|
|leagueSort|int?|Specifies the sort of the league. |No|-|
|events|Object Array|Specifies the event information.|No| — |

#### eSportGroup
| ID | Name |
| ------ | ------ |
| 1 | Dota2 |
| 2 | LOL |
| 3 | CS2  |
| 4 | KOG |
| 5 | LOL:Wild Rift |
| 6 | Valorant |
| 7 | Arena of Valor |
| 8 | PUBG |
| 9 | Mobile Legends |
| 10 | Overwatch |
| 11 | Rainbow Six   |
| 12 | StarCraft 2 |
| 13 | Warcraft 3 |
| 14 | CrossFire |
| 15 | Crossfire Mobile |
| 16 | Call of Duty |
| 17 | PUBG Mobile |
| 18 | Apex Legends |
| 19 | Rocket League |
| 20 | Age of Empires |
| 21 | Call of Duty: Mobile  |
| 22 | BrawlStars |
| 23 | Freefire |
| 24 | E-Sports Virtual |
| 25 | Others |


#### Events Object
| Parameter | Format | Description | Queryable |  Query Example |
| ------ | ------ | ------ | ------ | ------ |
|eventId|int|Specifies the identifier of the event.	|Yes| $filter=eventid eq 38255274 |
|childMatchType|int|Specifies the type of the child match.[[child match type](https://github.com/Saba-sports/OddsDirectAPI/wiki/Child-Match-Type)]|No|—|
|isPackagedMatches|bool|Specifies the event is a packaged match.|No|—|
|homeId|int|Specifies the identifier of the home team.|Yes| $filter=homeId eq 17892 |
|homeName|string|Specifies the name of the home team. |Yes| $filter=contains(homename,'Field') |
|homeIconUrl|string|Specifies the URL of the home team image.<br>If the image not found, please change to use default url.<br>{domain}/TeamImg/team_flag_home.png <br>Please replace domain with the domain returned by homeIconUrl |No|-|
|awayId|int|Specifies the identifier of the away team. |Yes| $filter=awayid eq 714227 |
|awayName|string|Specifies the name of the away team. |Yes| $filter=contains(awayname,'Lakers') |
|awayIconUrl|string|Specifies the URL of the away team image.<br>If the image not found, please change to use default url.<br>{domain}/TeamImg/team_flag_away.png <br>Please replace domain with the domain returned by awayIconUrl|No|-|
|htHomeScore|string|Specifies the 1st half score of the home team. |No| — |
|htAwayScore|string|Specifies the 1st half score of the away team. |No| — |
|homeScore|string|Specifies the score of the home team. |No| — |
|awayScore|string|Specifies the score of the away team. |No| — |
|firstHomeScore|string|Specifies the score of the 1st innings of the home team. <br> Only support for Cricket(50)|No| — |
|firstAwayScore|string|Specifies the score of the 1st innings of the away team. <br> Only support for Cricket(50)|No| — |
|secondHomeScore|string|Specifies the score of the 2nd innings of the home team. <br> Only support for Cricket(50) |No| — |
|secondAwayScore|string|Specifies the score of the 2nd innings of the away team. <br> Only support for Cricket(50) |No| — |
|homeGameScore|string|Specifies the total game's score of the home team. <br>Only support for Tennis(5),Volleyball(6),Badminton(9),Squash(30),BeachVolleyball(45),SepakTakraw(48) |No| — |
|awayGameScore|string|Specifies the total game's score of the away team. <br>Only support for Tennis(5),Volleyball(6),Badminton(9),Squash(30),BeachVolleyball(45),SepakTakraw(48) |No| — |
|sessionScores|Object Array|Specifies the score information for each session. |No| — |
|overTimeScores|Object Array|Specifies the score information for over time session. |No| — |
|gameStatus|string|Specifies the status of the game.<br>Running,Completed,Refund FT,Refund HT,Refund,Pending,Abandoned 1H,Abandoned 2H,Under Settlement,Result Pending<br>Only support following status string:<br>running<br>internal<br>completed<br>refundft<br>refundht<br>refund<br>postponed<br>abandoned1h<br>abandoned2h<br>resultpending<br>undersettlement |Yes| $filter=gameStatus eq 'refundft' |
|winDetail|string|Specifies the detail of the winning method.<br>Only support for Muay Thai(44). |No| — |
|eventTime|DateTime|Specifies the start time for the event. (time zone GMT+0) |No| — |
|soccerDetail| SoccerDetail Array|Specifies the soccer detail information. |No| — |
|eSportMapDetail| eSportMapDetail Array|Specifies the E-Sport detail information. |No| — |
|playerDetails| playerDetail Dict|Specifies the basketball player statistics information. |No| - |
|baseballHits|Object|Specifies the baseball hits information. |No| - |

### SessionScores / OverTimeScores / BaseballHits
| Parameter | Format | Description | Queryable |  Query Example |
| ------ | ------ | ------ | ------ | ------ |  
|homeScore|string| Specifies the score of the session of the home team.|No| — |
|awayScore|string| Specifies the score of the session of the away team.|No| — |
|isRefund|bool| Specifies whether the session is refunded.|No| — |

### SoccerDetail 
| Parameter | Format | Description | Queryable |  Query Example | 
| ------ | ------ | ------ | ------ | ------ |  
|firstGoal|string|Specifies which team gets the first goal in the full-time game.<br>Will return "h", "a" or null. |No| — |
|lastGoal|string|Specifies which team gets the last goal in the full-time game.<br>Will return "h", "a" or null. |No| — |
|firstHtGoal|string|Specifies which team gets the first goal in the 1st half.<br>Will return "h", "a" or null. |No| — |
|lastHtGoal|string|Specifies which team gets the last goal in the 1st half.<br>Will return "h", "a" or null. |No| — |
|goalSequence|string| Specifies the goal sequence.|No| — |
|cornerSequence|string|Specifies the corner sequence. |No| — |
|penaltySequence|string|Specifies the penalty sequence. |No| — |
|firstGoalMethod|string|Specifies the method of the first goal.<br>Shot, Header, Penalty, Free Kick, Own Goal, No Goal |No| — |
|specialData|Object Array|Specifies the special information of the soccer event. |No| — |
|deathSuddenPenaltySequence|string|Specifies the penalty sequence of death sudden. |No| — |
|isPenaltyHandicap|bool|Specifies whether the event is Handicap of penalty shoot-out. |No| — |
|isPenaltyOverUnder|bool|Specifies whether the event is Over-Under of penalty shoot-out. |No| — |


[comment]: <> (|firstGoalScorerPlayer|string|Specifies the player who gets the first goal. |No| — |)
#### SpecialData  
| Parameter | Format | Description | Queryable |  Query Example |
| ------ | ------ | ------ | ------ | ------ |  
|leagueId|int|Specifies the identifier of the league. |No| — |
|leagueName|string|Specifies the name of the league. |No| — |
|eventId|int|Specifies the identifier of the event. |No| — |
|childMatchType|int|Specifies the type of the child match.[[child match type](https://github.com/Saba-sports/OddsDirectAPI/wiki/Child-Match-Type)](available : Penalty HDP 202/ Penalty OU 203)|No|—|
|isPackagedMatches|bool|Specifies the event is a packaged match.|No|—|
|homeId|int|Specifies the identifier of the home team.|No| — |
|homeName|string|Specifies the name of the home team.|No| — |
|awayId|int|Specifies the identifier of the away team.|No| — |
|awayName|string|Specifies the name of the away team.|No| — |
|htHomeScore|string|Specifies the 1st half score of the home team. null if no data |No| — |
|htAwayScore|string|Specifies the 1st half score of the away team. null if no data |No| — |
|homeScore|string|Specifies the score of the home team. null if no data|No| — |
|awayScore|string|Specifies the score of the away team. null if no data|No| — |
|sort|int|Specifies the order of the special data.|No| — |
|status|string|Specifies the status of the special data. <br>Running,Completed,Refund FT,Refund HT,Refund,Pending,Abandoned 1H,Abandoned 2H,Under Settlement,Result Pending |No| — |

### eSportMapDetail
| Parameter | Format | Description | Queryable |  Query Example | 
| ------ | ------ | ------ | ------ | ------ |
|maps|Object Array| Specifies the information of each maps.|No| — |
#### Maps 
| Parameter | Format | Description | Queryable |  Query Example |
| ------ | ------ | ------ | ------ | ------ |  
|map|int| Specifies the map of the game.|No| — |
|homeScore|string|Specifies the score of the home team. |No| — |
|awayScore|string|Specifies the score of the away team.|No| — |
|status|string|Specifies the status of the map. <br>Refund FT, Refund HT, Refund, Completed|No| — |

### playerDetails
|Parameter | Format | Description | Queryable |  Query Example | 
| ------ | ------ | ------ | ------ | ------ |
|playerDetails.{playerId} | object PlayerStats | Stats and metadata for a single player; the key itself is the player's ID (e.g., "1302599").|No| — |
|points | string \| null (numeric string) | Player points value used for betting (e.g., thresholds/targets). null if not available.|No| — |
|assists | string \| null (numeric string) | Player assists value used for betting. null if not available.|No| — |
|rebounds | string \| null (numeric string) | Player rebounds value used for betting. null if not available.|No| — |
|threePtFgMade | string \| null (numeric string) | Player 3-point field goals made, used for betting. null if not available.|No| — |
|blocks | string \| null (numeric string) | Player blocks value used for betting. null if not available.|No| — |
|steals | string \| null (numeric string) | Player steals value used for betting. null if not available.|No| — |
|otherInfo | string "playerId,teamId" | Auxiliary info combining playerId and teamId as a comma-separated string (e.g., "1302599,918747").|No| — |
|playerId | string | Unique identifier of the player (e.g., "1302599").|No| — |
|teamId | string | Unique identifier of the team (e.g., "918747").|No| — |
|playerName | string | Display name of the player, often including team short name in parentheses (e.g., "Player A (Aces)").|No| — |
|teamName | string | Team display name (e.g., "Las Vegas Aces (W)"; (W) may denote the women’s team).|No| — |
