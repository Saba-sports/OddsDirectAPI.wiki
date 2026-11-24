This API is to get event information and including some market information. (Market only return main bet type) [MainBetType](/Saba-sports/OddsDirectAPI/wiki/MainBetType)

## Request
```http request
GET  /sports/{version}/GetEvents?query=$filter=sporttype eq 1&includeMarkets=$filter=bettype eq 128&language=cs
Accept: application/json
Accept-Encoding: br, gzip, deflate
X-Forwarded-For: client ip (If using API via proxy)
Authorization: Bearer {JWT token}
```

| Parameter | Description |
| ------ | ------ |
| query | Specific the query parameters for using odata query format.<br>default return top 50, use $skip command when should need other data，please refer to [Odata-Query](/Saba-sports/OddsDirectAPI_CN/wiki/Odata-Query) |
| from | Specific the start date of the data. It can be inputted separately.<br>The date time string format should be like: "2021-01-01T00:00:00", encodable |
| until | Specific the end date of the data. It can be inputted separately.<br>The date time string format should be like: "2021-01-01T00:00:00", encodable |
| language | Specific the language of the response context |
| includeMarkets | Specify whether it is necessary to return the market information. <br /> **If the parameter of includeMarkets does not include in the query parameters, market information will be responded by default.** <br /> **includeMarkets = $filter=bettype eq 128;** Market information is returned with conditions specified (eq, in) by parameters. <br /> **includeMarkets = none;** Market information is not returned. |

## Response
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
    "leagueIconUrl": string,
	"eventId": int,
	"eventCode": string,
	"eventStatus": string,
	"isMainMarket": bool,
	"kickOffTime": DateTime,
	"globalShowTime": DateTime,
	"countryCode": string,
	"gameSession": int,
	"parentId": int,
    "childMatchType": int,
    "isPackagedMatches": bool,
	"isTest": bool,
	"isLive": bool,
	"isParlay": bool,
	"isCashout": bool,
    "supportBetBuilderPlus": bool,
	"isVirtualEvent": bool,
	"hasLiveMarket": bool,
	"marketCount": int,
	"marketCategories": int[],
	"streamingOption": int,
	"channelCode": string,
	"teamInfo": TeamInfo,
	"gameInfo": GameInfo,
	"soccerInfo": SoccerInfo | null,
	"tennisInfo": TennisInfo | null,
	"beachVolleyBallInfo": BeachVolleyBallInfo | null,
	"eSportInfo": ESportInfo | null,
        "basketballInfo": BasketballInfo | null,
        "baseballInfo": BaseballInfo | null,
        "volleyballInfo": VolleyballInfo | null,
        "footballInfo": FootballInfo | null,
        "tableTennisInfo": TableTennisInfo | null,
        "badmintonInfo": BadmintonInfo | null,
        "kabaddiInfo": KabaddiInfo | null,  // Removed
        "cricketInfo": CricketInfo | null,  // Removed
        "leagueGroupingSort": string | null,
        "leagueGroupingName": string | null,
        "leagueGroupingId": string | null,
        "hasPlayerProps": bool,
        "hideLiveScore": bool,
        "hideTimer": bool,
        "leagueSort": int | null
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|sportType|int|Specifies the identifier of the sport.|Yes|$filter=sporttype eq 1|
|sportName|string|Specifies the name of the sport.|Yes|$filter=sportname eq 'Soccer'|
|leagueId|int|Specifies the identifier of the league.|Yes|$filter=leagueid eq 56038|
|leagueName|string|Specifies the name of the league.|Yes|$filter=leaguename eq '*UEFA CHAMPIONS LEAGUE'  or $filter=contains(leaguename,'NBA')|
|leagueIconUrl|string|Specifies the URL of the league image.<br>If the image not found, please change to use default url.<br>{domain}/LeagueImg/league_flag.png <br>Please replace domain with the domain returned by leagueIconUrl |No|-|
|eventId|int|Specifies the identifier of the event.|Yes|$filter=eventid eq 38255274|
|eventCode|string|Specifies the order of the event.|No|—|
|eventStatus|string|Specifies the status of the event.<br>running/closed/postponed/deleted|Yse|$filter=eventStatus eq 'running'|
|isMainMarket|bool|Specifies the event is in the main market.|Yes|$filter=ismainmarket eq true |
|kickOffTime|DateTime|Specifies the start time for the event of system. (time zone **GMT+0**)|No|—|
|globalShowTime|DateTime|Specifies the start time for the event. (time zone **GMT+0**)|No|—|
|countryCode|string|Specifies the identifier of the country.|No|—|
|gameSession|int|Specifies the total games of the event.|No|—|
|parentId|int|Specifies the identifier of the parent event.|No|—|
|childMatchType|int|Specifies the type of the child match.[[child match type](https://github.com/Saba-sports/OddsDirectAPI/wiki/Child-Match-Type)]|No|—|
|isPackagedMatches|bool|Specifies the event is a packaged match.|No|—|
|isTest|bool|Specifies whether the event is test.|No|—|
|isLive|bool|Specifies whether the event is live.|Yes|$filter=islive eq true|
|isParlay|bool|Specifies whether the event is parlay.|Yes|$filter=isparlay eq true|
|supportBetBuilderPlus|bool|Specifies whether the event support hybrid parlay.|Yes|$filter=canHybridParlay eq true|
|isCashout|bool|Specifies whether the event supports cashout.|Yes|$filter=iscashout eq true|
|isVirtualEvent|bool|Specifies whether the event is a virtual game.|Yes|$filter=isvirtualevent eq true|
|hasLiveMarket|bool|Specifies the event has a live market.|No|—|
|marketCount|int|Specifies the amount of markets for each event.|No|—|
|marketCategories|int[]|Specifies the categories of all markets for each event.<br>0: None <br>1: FullTime <br>2: Half <br>3: Corners /Bookings <br>4: Intervals <br>5: Specials <br>6: Players <br>7: FastMarket <br>8: Quarter <br>9: ExtraTime <br>10: Penalty <br>11-19: E-Sports Map 1-9 |No|—|
|streamingOption|int|Specifies the identifier of the streaming.|Yes|$filter=streamingOption eq 131072|
|channelCode|string|Specifies the code of the streaming.|Yes|$filter=channelCode ne null|
|teamInfo|TeamInfo|Specifies the information of the team.|No|—|
|gameInfo|GameInfo|Specifies the information of the game.|No|—|
|soccerInfo|SoccerInfo|Specifies the information of the soccer.|No|—|
|tennisInfo|TennisInfo|Specifies the information of the tennis.|No|—|
|beachVolleyBallInfo|BeachVolleyBallInfo|Specifies the information of the beach volleyball.|No|—|
|eSportInfo|ESportInfo|Specifies the information of the E-Sport.|No|—|
|basketballInfo|BasketballInfo|Specifies the information of the Basketball.|No|—|
|baseballInfo|BaseballInfo|Specifies the information of the Baseball.|No|—|
|volleyballInfo|VolleyballInfo|Specifies the information of the Volleyball.|No|—|
|footballInfo|FootballInfo|Specifies the information of the Football.|No|—|
|tableTennisInfo|TableTennisInfo|Specifies the information of the TableTennisInfo.|No|—|
|badmintonInfo|BadmintonInfo|Specifies the information of the BadmintonInfo.|No|—|
|~~kabaddiInfo~~ (Removed)|~~KabaddiInfo~~|~~Specifies the information of the KabaddiInfo.~~|~~No~~|—|
|~~cricketInfo~~ (Removed)|~~CricketInfo~~|~~Specifies the information of the CricketInfo.~~|~~No~~|—|
|leagueGroupingSort|string|Specifies the sort of the league grouping.|No|-|
|leagueGroupingName|string|Specifies the name of the league grouping.|No|-|
|leagueGroupingId|string|Specifies the id of the league grouping.|No|-|
|leagueSort|int?|Specifies the sort of the league.|No|-|
|hasPlayerProps|bool|Specifies whether the event has player props.|No|-|
|hideLiveScore|bool|Specifies whether the live score of the event is hidden.<br>true: all of the following score fields are returned as 0; null stays null<br>false: return the actual value based on the home/away score of the event at that moment<br>- gameInfo.liveHomeScore, gameInfo.liveAwayScore<br>- basketballInfo (sportType 2) and footballInfo (sportType 3): homeGameScore, awayGameScore, homeOverTimeScore, awayOverTimeScore; footballInfo also: homeCurrentPoint, awayCurrentPoint<br>Only applies to sportType 2, 3, 4, 24, 26, 28, 32, 47; always false for other sports.|No|-|
|hideTimer|bool|Specifies whether the game timer of the event is hidden.<br>true: gameInfo.inPlayTime is returned as "" (an empty string, not null).<br>false: gameInfo.inPlayTime returns the actual game time.|No|-|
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
|homeIconUrl|string|Specifies the URL of the home team image.<br>If the image not found, please change to use default url.<br>{domain}/TeamImg/team_flag_home.png <br>Please replace domain with the domain returned by homeIconUrl |No|-|
|awayId|int|Specifies the identifier of the away team.|Yes|$filter=awayid eq 714227|
|awayName|string|Specifies the name of the away team.|Yes|$filter=contains(awayname,'Lakers')|
|awayIconUrl|string|Specifies the URL of the away team image.<br>If the image not found, please change to use default url.<br>{domain}/TeamImg/team_flag_away.png <br>Please replace domain with the domain returned by awayIconUrl|No|-|

#### **GameInfo**
```
{
	"livePeriod": byte,
	"clockDirection": string,
	"seconds": int,
	"isNeutral": bool,
	"isHt": bool,
	"isBreak": bool,
	"isClosed": bool,
	"inJuryTime": byte,
	"delayLive": bool,
	"gameStatus" byte,
	"inPlayTime": string,
	"liveHomeScore": int,
	"liveAwayScore": int
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|livePeriod|byte|Specifies the current part of the game.<br>If the value is 0, the front end should not be displayed the time. It means the game is at a special time.<br>Only support for:<br>1: Soccer<br>2: Backetball<br>3: Football<br>4: Icehockey<br>9: Badminton<br>24: Handball<br>26: Rugby<br>43: E-Sports|No|—|
|clockDirection|string|Specifies the clock direction. Two values are possible："inc"(counting starts from 0 to end game) and "dec"(counting starts from a specific value and goes down to 0)|No|—|
|seconds|int|Specifies the current game time in seconds.<br>Only support for:<br>1: Soccer<br>2: Backetball<br>3: Football<br>4: Icehockey<br>24: Handball<br>26: Rugby<br>43: E-Sports|No|—|
|isNeutral|bool|Specifies the game is neither hold in home nor away site.|No|—|
|isHt|bool|Specifies the event is in the half time interval.|No|—|
|isBreak|bool|Specifies the game is in break time.|No|—|
|isClosed|bool|Specifies the event has been closed|No|—|
|inJuryTime|byte|Specifies the injury time of the game.|No|—|
|delayLive|bool|Specifies whether the event is delaying.|No|—|
|gameStatus|byte|Specifies the status for the game.<br>1=PRC; 2=PPen; 3=VAR; 4=Penalty; 5=Injury; 6=Sudden Death; 7=HPEN; 8=APEN  |No|—|
|inPlayTime|string|Specifies the steps of the event is going.|No|Applicable to soccer (1)/basketball (2)/American football (3)/ice hockey ball (4)/virtual basketball (134)|
|liveHomeScore|int|Specifies the current score of home team.<br/>(Pingoal matches do not display scores; please refer to streaming.)|No|—|
|liveAwayScore|int|Specifies the current score of away team.<br/>(Pingoal matches do not display scores; please refer to streaming.)|No|—|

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
|currentServe|int|Specifies which team is current server.<br/>0=No Current Serve, 1=home, 2=away |No|—|

#### **BeachVolleyBallInfo**
```
{
	"homeGameScore": int[],
	"awayGameScore": int[],
	"currentSet": int,
	"currentServe": int,
	"playerInjury": int,
	"isRain" bool
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|homeGameScore|int[]|Specifies the number of the point in a set, the Home player got.|No|—|
|awayGameScore|int[]|Specifies the number of the point in a set, the Away player got.|No|—|
|currentSet|int|Specifies the current set.|No|—|
|currentServe|int|Specifies which team is current server.<br/>0=No Current Serve, 1=home, 2=away |No|—|
|playerInjury|int|Specifies which team is injury.<br>0=no one, 1=home, 2=away, 3=both |No|—|
|isRain|bool|Specifies whether the weather is raining. |No|—|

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
| Name| Format | Description                                                                                                             | Queryable | Query Example |
| ------ | ------ |-------------------------------------------------------------------------------------------------------------------------| ------ | ------ |
|bestOfMap|int| Specifies how many maps will be use.                                                                                    |No|—|
|isStartingSoon|bool| Specifies the competition is starting soon.                                                                             |No|—|
|moveBO3Down|bool| Specifies to display a flag in web page.                                                                                |No|—|
|overTimeSession|int| <p>Specifies the information of games.<br></p> [overTimeSession](#overTimeSession) |Yes|$filter=overTimeSession eq 1|
|leagueGroup|string| Specifies the name of the league group.                                                                                 |No|—|
|leagueGroupId|int| Specifies the identifier of the league group.                                                                           |Yes|$filter=leagueGroupId eq 208 <br>[please refer to E-Sports Group](https://github.com/Saba-sports/OddsDirectAPI/wiki/E%E2%80%90Sports%E2%80%90Group%E2%80%90Enumeration)|

#### **overTimeSession**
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


#### **BasketballInfo**
```
{
	"homeGameScore": int[],
	"awayGameScore": int[],
	"latestLivePeriod":int,
	"homeOverTimeScore": int,
	"awayOverTimeScore": int
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|homeGameScore|int[]|Specifies the current score of home team.|No|—|
|awayGameScore|int[]|Specifies the current score of away team.|No|—|
|latestLivePeriod|int|Specifies current period|No|—|
|homeOverTimeScore|int|Specifies the current overtime score of home team.|No|—|
|awayOverTimeScore|int|Specifies the current overtime score of away team.|No|—|
#### **BaseballInfo**
```
{
	"homeGameScore": int[],
	"awayGameScore": int[],
	"homeOverTimeScore": int,
	"awayOverTimeScore": int,
	"baseHasRunner": bool[],
        "currentInning": int,
        "currentBattingTeam": int,
        "currentOuts": int
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|homeGameScore|int[]|Specifies the current score of home team.|No|—|
|awayGameScore|int[]|Specifies the current score of away team.|No|—|
|homeOverTimeScore|int|Specifies the current overtime score of home team.|No|—|
|awayOverTimeScore|int|Specifies the current overtime score of away team.|No|—|
|baseHasRunner|bool[]|Specifies which base has runner.<br>First Item Indicates True If There's a Runner on First Base And So On|No|—|
|currentInning|int|Specifies current inning number|No|—|
|currentBattingTeam|int|Specifies Current Batting Team<br>1=Home，2=Away |No|—|
|currentOuts|int|Specifies current outs in batting team|No|—|
#### **VolleyballInfo**
```
{
	"homeGameScore": int[],
	"awayGameScore": int[],
	"homePointScore":int,
	"awayPointScore":int,
	"currentServe":int, 
	"homeCurrentPoint":int,
	"awayCurrentPoint":int,
	"playerInjury":int,
        "latestLivePeriod":int
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|homeGameScore|int[]|Specifies the number of the point in a set, the Home player got.|No|—|
|awayGameScore|int[]|Specifies the number of the point in a set, the Home player got.|No|—|
|homePointScore|int|Specifies Home Team Total Score|No|—|
|awayPointScore|int|Specifies Away Team Total Score|No|—|
|currentServe|int|Specifies which team is current server.<br/>0=No Current Serve, 1=home, 2=away |No|—|
|homeCurrentPoint|int|Specifies home team score in current period|No|—|
|awayCurrentPoint|int|Specifies away team score in current period|No|—|
|playerInjury|int|Specifies which team is injury.<br>0=no one, 1=home, 2=away, 3=both |No|—|
|latestLivePeriod|int|Specifies current period|No|—|
#### **FootballInfo**
```
{
	"homeGameScore": int[],
	"awayGameScore": int[],
	"homeCurrentPoint":int,
	"awayCurrentPoint":int,
	"homeOverTimeScore":int, 
	"awayOverTimeScore":int
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|homeGameScore|int[]|Specifies the number of the point in a set, the Home player got.|No|—|
|awayGameScore|int[]|Specifies the number of the point in a set, the Home player got.|No|—|
|homeCurrentPoint|int|Specifies home team score in current period|No|—|
|awayCurrentPoint|int|Specifies away team score in current period|No|—|
|homeOverTimeScore|int|Specifies home team score in overtime period|No|—|
|awayOverTimeScore|int|Specifies away team score in overtime period|No|—|
#### **TableTennisInfo**
```
{
	"homeGameScore": int[],
	"awayGameScore": int[],
        "homeCurrentPoint":int,
	"awayCurrentPoint":int,
	"homeSetScore":int,
	"awaySetScore":int,
        "isRain":bool,
        "playerInjury":int,
        "CurrentSet":int,
	"currentServe":int 
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|homeGameScore|int[]|Specifies the number of the point in a set, the Home player got.|No|—|
|awayGameScore|int[]|Specifies the number of the point in a set, the Home player got.|No|—|
|homeCurrentPoint|int|Specifies home team score in current period|No|—|
|awayCurrentPoint|int|Specifies away team score in current period|No|—|
|homeSetScore|int|Specifies how many sets does home team get.|No|—|
|awaySetScore|int|Specifies how many sets does away team get.|No|—|
|isRain|bool|Specifies whether the weather is raining. |No|—|
|playerInjury|int|Specifies which team is injury.<br>0=no one, 1=home, 2=away, 3=both |No|—|
|CurrentSet|int|Specifies the current set. |No|—|
|currentServe|int|Specifies which team is current server.<br/>0=No Current Serve, 1=home, 2=away |No|—|
#### **BadmintonInfo**
```
{
	"homeGameScore": int[],
	"awayGameScore": int[],
        "homeCurrentPoint":int,
	"awayCurrentPoint":int,
	"homeSetScore":int,
	"awaySetScore":int,
        "playerInjury":int,
        "CurrentSet":int,
	"currentServe":int 
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|homeGameScore|int[]|Specifies the number of the point in a set, the Home player got.|No|—|
|awayGameScore|int[]|Specifies the number of the point in a set, the Home player got.|No|—|
|homeCurrentPoint|int|Specifies home team score in current period|No|—|
|awayCurrentPoint|int|Specifies away team score in current period|No|—|
|homeSetScore|int|Specifies how many sets does home team get.|No|—|
|awaySetScore|int|Specifies how many sets does away team get.|No|—|
|playerInjury|int|Specifies which team is injury.<br>0=no one, 1=home, 2=away, 3=both |No|—|
|CurrentSet|int|Specifies the current set. |No|—|
|currentServe|int|Specifies which team is current server.<br/>0=No Current Serve, 1=home, 2=away |No|—|
#### ~~**KabaddiInfo**~~ (Removed)
This object has been removed.
```
{
	"homePoint": int,
	"awayPoint": int,
	"homeFirstHalfPoint": int,
	"homeSecondHalfPoint": int,
	"homeFirstHalfOverTimePoint": int,
	"homeSecondHalfOverTimePoint": int,
	"homeGoldenRaidPoint": int,
	"awayFirstHalfPoint": int,
	"awaySecondHalfPoint": int,
	"awayFirstHalfOverTimePoint": int,
	"awaySecondHalfOverTimePoint": int,
	"awayGoldenRaidPoint": int,
	"turn": int,
	"interrupted": int,
	"latestLivePeriod": int,
	"hideLiveScore": int
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|~~homePoint~~|~~int~~|~~Specifies home team points in current period.~~|~~No~~|—|
|~~awayPoint~~|~~int~~|~~Specifies away team points in current period.~~|~~No~~|—|
|~~homeFirstHalfPoint~~|~~int~~|~~Specifies the first half points of home team.~~|~~No~~|—|
|~~homeSecondHalfPoint~~|~~int~~|~~Specifies the second half points of home team.~~|~~No~~|—|
|~~homeFirstHalfOverTimePoint~~|~~int~~|~~Specifies the first half overtime points of home team.~~|~~No~~|—|
|~~homeSecondHalfOverTimePoint~~|~~int~~|~~Specifies the second half overtime points of home team.~~|~~No~~|—|
|~~homeGoldenRaidPoint~~|~~int~~|~~Specifies the golden raid points of home team.~~|~~No~~|—|
|~~awayFirstHalfPoint~~|~~int~~|~~Specifies the first half points of away team.~~|~~No~~|—|
|~~awaySecondHalfPoint~~|~~int~~|~~Specifies the second half points of away team.~~|~~No~~|—|
|~~awayFirstHalfOverTimePoint~~|~~int~~|~~Specifies the first half overtime points of away team.~~|~~No~~|—|
|~~awaySecondHalfOverTimePoint~~|~~int~~|~~Specifies the second half overtime points of away team.~~|~~No~~|—|
|~~awayGoldenRaidPoint~~|~~int~~|~~Specifies the golden raid points of away team.~~|~~No~~|—|
|~~turn~~|~~int~~|~~Turn.<br/>0=default, 1=home, 2=away~~|~~No~~|—|
|~~interrupted~~|~~int~~|~~Interrupted~~|~~No~~|—|
|~~latestLivePeriod~~|~~int~~|~~Specifies current period.~~|~~No~~|—|
|~~hideLiveScore~~|~~int~~|~~Hide live score.<br/>0=show, 1=hide~~|~~No~~|—|
#### ~~**CricketInfo**~~ (Removed)
This object has been removed.
```
{
  "latestLivePeriod": int,
  "hideLiveScore": int,
  "battingGroupNumber": int,
  "turn": int,
  "firstInnsHomeRuns": int,
  "secondInnsHomeRuns": int,
  "firstInnsHomeWicket": int,
  "secondInnsHomeWicket": int,
  "superOverHomeRuns": int,
  "superOverHomeWicket": int,
  "firstInnsAwayRuns": int,
  "secondInnsAwayRuns": int,
  "firstInnsAwayWicket": int,
  "secondInnsAwayWicket": int,
  "superOverAwayRuns": int,
  "superOverAwayWicket": int,
  "currentOver": int,
  "currentBall": int,
  "lastBall1": string,
  "lastBall2": string,
  "lastBall3": string,
  "lastBall4": string,
  "lastBall5": string,
  "lastBall6": string,
  "lastWicketRuns": int,
  "firstInnsHome4s": int,
  "firstInnsAway4s": int,
  "firstInnsHome6s": int,
  "firstInnsAway6s": int,
  "secondInnsHome4s": int,
  "secondInnsAway4s": int,
  "secondInnsHome6s": int,
  "secondInnsAway6s": int,
  "match4s": int,
  "match6s": int,
  "batsman1Runs": int,
  "batsman2Runs": int,
  "batsmanTurn": int,
  "batsman1Balls": int,
  "batsman1StrikeRate": int,
  "batsman1Fours": int,
  "batsman1Sixes": int,
  "batsman2Balls": int,
  "batsman2StrikeRate": int,
  "batsman2Fours": int,
  "batsman2Sixes": int,
  "firstInnsHomeExtra": int,
  "firstInnsAwayExtra": int,
  "secondInnsHomeExtra": int,
  "secondInnsAwayExtra": int,
  "bowlerTeamId": int,
  "bowlerOver": int,
  "bowlerMaidens": int,
  "bowlerRuns": int,
  "bowlerWickets": int,
  "bowlerEconomyRate": int,
  "hideBowlerInfo": int,
  "hidePhase2Info": int
}
```
| Name | Format | Description | Queryable | Query Example | Notes |
|------|--------|-------------|-----------|----------------|-------|
| ~~latestliveperiod~~ | ~~int~~ | ~~Specifies current period.~~ | ~~No~~ | — | — |
| ~~hidelivescore~~ | ~~int~~ | ~~Hide live score.<br/>0=show, 1=hide<br/>2=hide over/ball，only show runs/wicket<br/>3=hide ball，only show runs/wicket/over~~ | ~~No~~ | — | ~~0=show<br>1=hide (cricketInfo = null, no fields returned)<br>2=hide over/ball, show only runs/wicket (fields hidden: currentOver, currentBall, lastBall1, lastBall2, lastBall3, lastBall4, lastBall5, lastBall6, batsman1Balls, batsman2Balls, bowlerOver)<br>3=hide ball, show only runs/wicket/over (fields hidden: currentBall, lastBall1, lastBall2, lastBall3, lastBall4, lastBall5, lastBall6, batsman1Balls, batsman2Balls)~~ |
| ~~battinggroupnumber~~ | ~~int~~ | ~~Who bats first.<br/>1=home, 2=away~~ | ~~No~~ | — | ~~1=home; 2=away~~ |
| ~~turn~~ | ~~int~~ | ~~Turn.<br/>0=default, 1=home, 2=away~~ | ~~No~~ | — | ~~0=no bowler; 1=home; 2=away~~ |
| ~~firstinnshomeruns~~ | ~~int~~ | ~~Home team 1st innings runs~~ | ~~No~~ | — | — |
| ~~secondinnshomeruns~~ | ~~int~~ | ~~Home team 2nd innings runs~~ | ~~No~~ | — | — |
| ~~firstinnshomewicket~~ | ~~int~~ | ~~Home team 1st innings wickets~~ | ~~No~~ | — | — |
| ~~secondinnshomewicket~~ | ~~int~~ | ~~Home team 2nd innings wickets~~ | ~~No~~ | — | — |
| ~~superoverhomeruns~~ | ~~int~~ | ~~Home team super over runs~~ | ~~No~~ | — | — |
| ~~superoverhomewicket~~ | ~~int~~ | ~~Home team super over wickets~~ | ~~No~~ | — | — |
| ~~firstinnsawayruns~~ | ~~int~~ | ~~Away team 1st innings runs~~ | ~~No~~ | — | — |
| ~~secondinnsawayruns~~ | ~~int~~ | ~~Away team 2nd innings runs~~ | ~~No~~ | — | — |
| ~~firstinnsawaywicket~~ | ~~int~~ | ~~Away team 1st innings wickets~~ | ~~No~~ | — | — |
| ~~secondinnsawaywicket~~ | ~~int~~ | ~~Away team 2nd innings wickets~~ | ~~No~~ | — | — |
| ~~superoverawayruns~~ | ~~int~~ | ~~Away team super over runs~~ | ~~No~~ | — | — |
| ~~superoverawaywicket~~ | ~~int~~ | ~~Away team super over wickets~~ | ~~No~~ | — | — |
| ~~currentover~~ | ~~int?~~ | ~~Current over number~~ | ~~No~~ | — | — |
| ~~currentball~~ | ~~int?~~ | ~~Current ball number~~ | ~~No~~ | — | — |
| ~~lastball1\~6~~ | ~~string?~~ | ~~Last N ball score or state~~ | ~~No~~ | — | — |
| ~~lastwicketruns~~ | ~~int~~ | ~~Runs before last wicket~~ | ~~No~~ | — | — |
| ~~firstinnshome4s~~ | ~~int~~ | ~~Home team 1st innings fours~~ | ~~No~~ | — | — |
| ~~firstinnsaway4s~~ | ~~int~~ | ~~Away team 1st innings fours~~ | ~~No~~ | — | — |
| ~~firstinnshome6s~~ | ~~int~~ | ~~Home team 1st innings sixes~~ | ~~No~~ | — | — |
| ~~firstinnsaway6s~~ | ~~int~~ | ~~Away team 1st innings sixes~~ | ~~No~~ | — | — |
| ~~secondinnshome4s~~ | ~~int~~ | ~~Home team 2nd innings fours~~ | ~~No~~ | — | — |
| ~~secondinnsaway4s~~ | ~~int~~ | ~~Away team 2nd innings fours~~ | ~~No~~ | — | — |
| ~~secondinnshome6s~~ | ~~int~~ | ~~Home team 2nd innings sixes~~ | ~~No~~ | — | — |
| ~~secondinnsaway6s~~ | ~~int~~ | ~~Away team 2nd innings sixes~~ | ~~No~~ | — | — |
| ~~match4s~~ | ~~int~~ | ~~Total match fours~~ | ~~No~~ | — | — |
| ~~match6s~~ | ~~int~~ | ~~Total match sixes~~ | ~~No~~ | — | — |
| ~~batsman1runs~~ | ~~int?~~ | ~~Batsman 1 runs~~ | ~~No~~ | — | — |
| ~~batsman2runs~~ | ~~int?~~ | ~~Batsman 2 runs~~ | ~~No~~ | — | — |
| ~~batsmanturn~~ | ~~int?~~ | ~~Current batsman<br/>0=hide 1=batsman1 2=batsman2~~ | ~~No~~ | — | ~~0=hide (fields not shown: batsman1Runs, batsman2Runs, batsmanturn, batsman1Balls, batsman1StrikeRate, batsman1Fours, batsman1Sixes, batsman2Balls, batsman2StrikeRate, batsman2Fours, batsman2Sixes); 1=batsman1; 2=batsman2~~ |
| ~~batsman1balls~~ | ~~int?~~ | ~~Batsman 1 balls~~ | ~~No~~ | — | — |
| ~~batsman1strikerate~~ | ~~int?~~ | ~~Batsman 1 strike rate~~ | ~~No~~ | — | — |
| ~~batsman1fours~~ | ~~int?~~ | ~~Batsman 1 fours~~ | ~~No~~ | — | — |
| ~~batsman1sixes~~ | ~~int?~~ | ~~Batsman 1 sixes~~ | ~~No~~ | — | — |
| ~~batsman2balls~~ | ~~int?~~ | ~~Batsman 2 balls~~ | ~~No~~ | — | — |
| ~~batsman2strikerate~~ | ~~int?~~ | ~~Batsman 2 strike rate~~ | ~~No~~ | — | — |
| ~~batsman2fours~~ | ~~int?~~ | ~~Batsman 2 fours~~ | ~~No~~ | — | — |
| ~~batsman2sixes~~ | ~~int?~~ | ~~Batsman 2 sixes~~ | ~~No~~ | — | — |
| ~~firstinnshomeextra~~ | ~~int~~ | ~~Home team 1st innings extras~~ | ~~No~~ | — | — |
| ~~firstinnsawayextra~~ | ~~int~~ | ~~Away team 1st innings extras~~ | ~~No~~ | — | — |
| ~~secondinnshomeextra~~ | ~~int~~ | ~~Home team 2nd innings extras~~ | ~~No~~ | — | — |
| ~~secondinnsawayextra~~ | ~~int~~ | ~~Away team 2nd innings extras~~ | ~~No~~ | — | — |
| ~~bowlerteamid~~ | ~~int?~~ | ~~Current bowling team ID~~ | ~~No~~ | — | — |
| ~~bowlerover~~ | ~~int?~~ | ~~Bowler overs~~ | ~~No~~ | — | — |
| ~~bowlermaidens~~ | ~~int?~~ | ~~Bowler maidens~~ | ~~No~~ | — | — |
| ~~bowlerruns~~ | ~~int?~~ | ~~Bowler runs conceded~~ | ~~No~~ | — | — |
| ~~bowlerwickets~~ | ~~int?~~ | ~~Bowler wickets taken~~ | ~~No~~ | — | — |
| ~~bowlereconomyrate~~ | ~~int?~~ | ~~Bowler economy rate~~ | ~~No~~ | — | — |
| ~~hidebowlerinfo~~ | ~~int~~ | ~~Hide bowler info<br/>1=hide 0=show~~ | ~~No~~ | — | ~~0=show; 1=hide (fields hidden: bowlerTeamId, bowlerOver, bowlerMaidens, bowlerRuns, bowlerWickets, bowlerEconomyRate)~~ |
| ~~hidephase2info~~ | ~~int~~ | ~~Hide phase 2 info<br/>1=hide 0=show<br/>currently unused~~ | ~~No~~ | — | ~~Currently not in use~~ |

### **Market**
please reference GetMarkets response