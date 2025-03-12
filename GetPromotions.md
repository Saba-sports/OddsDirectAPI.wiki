This API is to get promotion events.

## Request
```http request
GET  /sports/{version}/GetPromotions
Accept: application/json
Accept-Encoding: br, gzip, deflate
X-Forwarded-For: client ip (If using API via proxy)
Authorization: Bearer {JWT token}
```

| Parameter | Description |
| ------ | ------ |
| query | Specific the query parameters for using odata query format |
| language | Specific the language of the response context |
| includeMarkets | Specify whether it is necessary to return the market information. <br /> **If the parameter of includeMarkets does not include in the query parameters, market information will be responded by default.** <br /> **includeMarkets = $filter=bettype eq 128;** Market information is returned with conditions specified by parameters. <br /> **includeMarkets = none;** Market information is not returned. |

## **Additional Odata Query Parameter**
| Parameter | Description | Query Example |
| ------ | ------ | ------ |
| currency | Specific the currency in $filter query | $filter=currency eq 51 |

## **Response**
```
{    
    "events": Event[],
    "markets": Market[] | null 
} 
```
| Name| Format | Description |
| ------ | ------ | ------ |
|events|Event array|Specifies the information of events.|
|markets|Market array|Specifies the information of markets.|

### **Event**
```
{
	"sportType": int,
	"sportName": string,
	"leagueId": int,
	"leagueName": string,
	"eventId": int,
	"eventCode": string,
	"eventStatus": string,
	"isMainMarket": bool,
	"kickOffTime": DateTime,
	"globalShowTime": DateTime,
	"countryCode": string,
	"gameSession": int,
	"parentId": int,
	"isTest": bool,
	"isLive": bool,
	"isParlay": bool,
	"isVirtualEvent": bool,
	"hasLiveMarket": bool,
	"marketCount": int,
	"marketCategories": int[],
	"streamingOption": int,
	"channelCode": string,
	"teamInfo": TeamInfo,//Described in a separate table blow.
	"gameInfo": GameInfo,//Described in a separate table blow.
	"soccerInfo": SoccerInfo | null,//Described in a separate table blow.
	"tennisInfo": TennisInfo | null,//Described in a separate table blow.
	"eSportInfo": ESportInfo | null,//Described in a separate table blow.
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|sportType|int|Specifies the identifier of the sport.|Yes|$filter=sporttype eq 1|
|sportName|string|Specifies the name of the sport.|Yes|$filter=sportname eq 'Soccer'|
|leagueId|int |Specifies the identifier of the league.|Yes|$filter=leagueid eq 56038|
|leagueName|string|Specifies the name of the league.|Yes|$filter=leaguename eq '*UEFA CHAMPIONS LEAGUE'  or $filter=contains(leaguename,'NBA')|
|eventId|int|Specifies the identifier of the event.|Yes|$filter=eventid eq 38255274|
|eventCode|string|Specifies the order of the event.|No|—|
|eventStatus|string|Specifies the status of the event.<br>running/closed/postponed/ deleted|No|—|
|isMainMarket|bool|Specifies the event is in the main market.|Yes|$filter=ismainmarket eq true |
|kickOffTime|DateTime|Specifies the start time for the event of system. (time zone **GMT+0**)|No|—|
|globalShowTime|DateTime|Specifies the start time for the event. (time zone **GMT+0**)|No|—|
|countryCode|string|Specifies the identifier of the country.|No|—|
|gameSession|int|Specifies the total games of the event.|No|—|
|parentId|int|Specifies the identifier of the parent event.|No|—|
|isTest|bool|Specifies whether the event is test.|No|—|
|isLive|bool|Specifies whether the event is live.|Yes|$filter=islive eq true|
|isParlay|bool|Specifies whether the event is parlay.|Yes|$filter=isparlay eq true|
|isCashout|bool|Specifies whether the event supports cashout.|Yes|$filter=iscashout eq true|
|isVirtualEvent|bool|Specifies whether the event is a virtual game.|Yes|$filter=isvirtualevent eq true|
|hasLiveMarket|bool|Specifies the event has a live market.|No|—|
|marketCount|int|Specifies the amount of markets for each event.|No|—|
|marketCategories|int[]|Specifies the categories of all markets for each event.|No|—|
|streamingOption|int|Specifies the identifier of the streaming.|No|—|
|channelCode|string|Specifies the code of the streaming.|No|—|
|teamInfo|TeamInfo|Specifies the information of the team.|No|—|
|gameInfo|GameInfo|Specifies the information of the game.|No|—|
|soccerInfo|SoccerInfo|Specifies the information of the soccer.|No|—|
|tennisInfo|TennisInfo|Specifies the information of the tennis.|No|—|
|eSportInfo|ESportInfo|Specifies the information of the E-Sport.|No|—|
|virtualGameInfo|VirtualGameInfo|Specifies the information of the virtual game.|No|—|

#### **TeamInfo**
```
{
	"homeId": int,
	"homeName": string,
	"homeIconUrl": string,
	"awayId": int,
	"awayName": string,
	"awayIconUrl": string,
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|homeId|int|Specifies the identifier of the home team.|Yes|$filter=homeId eq 17892|
|homeName|string|Specifies the name of the home team.|Yes|$filter=contains(homename,'Field')|
|homeIconUrl|string|Specifies the URL of the home team image.<br>If the image not found, please change to use default url.<br>{domain}/TeamImg/team_flag_home.png |No|-|
|awayId|int|Specifies the identifier of the away team.|Yes|$filter=awayid eq 714227|
|awayName|string|Specifies the name of the away team.|Yes|$filter=contains(awayname,'Lakers')|
|awayIconUrl|string|Specifies the URL of the away team image.<br>If the image not found, please change to use default url.<br>{domain}/TeamImg/team_flag_away.png|No|-|
#### **GameInfo**
```
{
	"livePeriod": byte,
	"isNeutral": bool,
	"isHt": bool,
	"isBreak": bool,
	"isClosed": bool,
	"inJuryTime": int,
	"delayLive": bool,
	"gameStatus" byte,
	"inPlayTime": string,
	"liveHomeScore": int,
	"liveAwayScore": int
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|livePeriod|byte|Specifies the current part of the game.|No|—|
|isNeutral|bool|Specifies the game is neither hold in home nor away site.|No|—|
|isHt|bool|Specifies the event is in the half time interval.|No|—|
|isBreak|bool|Specifies the game is in break time.|No|—|
|isClosed|bool|Specifies the event has been closed|No|—|
|inJuryTime|byte|Specifies the injury time of the game.|No|—|
|delayLive|bool|Specifies whether the event is delaying.|No|—|
|gameStatus|byte|Specifies the status for the game.<br>1=PRC; 2=PPen; 3=VAR; 4=Penalty; 5=Injury; 6=Sudden Death |No|—|
|inPlayTime|string|Specifies the steps of the event is going.|No|—|
|liveHomeScore|int|Specifies the current score of home team.|No|—|
|liveAwayScore|int|Specifies the current score of away team.|No|—|

#### **SoccerInfo**
```
{
	"homeRedCard":byte,
	"awayRedCard":byte,
	"homeYellowCard":byte,
	"awayYellowCard":byte
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|homeRedCard|byte|Specifies the number of red cards of Home’s.|No|—|
|awayRedCard|byte|Specifies the number of red cards of Away’s.|No|—|
|homeYellowCard|byte|Specifies the number of yellow cards of Home’s.|No|—|
|awayYellowCard|byte|Specifies the number of yellow cards of Away’s.|No|—|

#### **TennisInfo**
```
{
	"homeGameScore": int[],
	"awayGameScore": int[],
	"homePointScore": string,
	"awayPointScore": string,
	"currentSet": int,
	"currentServe": int
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|homeGameScore|int[]|Specifies the number of the point in a set, the Home player got.|No|—|
|awayGameScore|int[]|Specifies the number of the point in a set, the Away player got.|No|—|
|homePointScore|string|Specifies the Home’s point of current game.|No|—|
|awayPointScore|string|Specifies the Away’s point of current game.|No|—|
|currentSet|int|Specifies the current set.|No|—|
|currentServe|int|Specifies who is current server.|No|—|

#### **ESportInfo**
```
{
	"bestOfMap": int,
	"isStartingSoon": bool,
	"moveBO3Down": bool,
	"overTimeSession": int,
	"leagueGroup": string,
	"leagueGroupId": int
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|bestOfMap|int|Specifies how many maps will be use.|No|—|
|isStartingSoon|bool|Specifies the competition is starting soon.|No|—|
|moveBO3Down|bool|Specifies to display a flag in web page.|No|—|
|overTimeSession|int|<p>Specifies the information of league.<br>1 → Dota2 ; 2 → LOL ; 3 → CS2 ; 4 → KOG ; 99 → Others</p>|No|—|
|leagueGroup|string|Specifies the name of the league group.|No|—|
|leagueGroupId|int|Specifies the identifier of the league group.|No|—|

### **Markets**
```
{
    "eventId": int,
    "marketId": int,
    "betType": int,
    "betTypeName": string,
    "selections": SelectionInfo[]
}
```
| Name| Format | Description |
| ------ | ------ | ------ |
|eventId|int|Specifies the identifier of the event.|
|marketId|int|Specifies the identifier of the market.|
|betType|int|Specifies the type of the betting.|
|betTypeName|string|Specifies the name of the betting.|
|selections|SelectionInfo[]|Specifies the information of bet choices.|

#### **SelectionInfo**
```
{
    "key": string,
    "keyName": string,
    "point": decimal,
    "point2": decimal?,
    "price": decimal
}
```
| Name| Format | Description |
| ------ | ------ | ------ |
|key|string|Specifies Bet type selections key.|
|keyName|string|Specifies the name of the selections key.|
|point|decimal|Specifies the point spread.|
|point2|decimal?|Specifies the point spread 2. <br>Only for bet type=646;<br> point=HDP, point2=OU|
|price|decimal|Specifies the information of odds.|
