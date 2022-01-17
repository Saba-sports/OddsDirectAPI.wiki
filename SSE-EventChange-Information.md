```
[
   {
      eventId, 
      eventStatus,
      globalShowTime,
      hasLiveMarket,
      marketCount,
      marketCategories,
      gameInfo: {
          livePeriod,
          seconds,
          isNeutral,
          isHt,
          isBreak,
          isClosed,
          inJuryTime,
          gameStatus,
          inPlayTime,
          delayLive,
          liveHomeScore,
          liveAwayScore
      },
      soccerInfo: {
           homeRedCard,
           awayRedCard,
           homeYellowCard,
           awayYellowCard
       },
      tennisInfo: {
           homeGameScore,
           awayGameScore,
           homePointScore,
           awayPointScore,
           currentSet,
           currentServe
       },
       beachVolleyBallInfo:{
           homeGameScore,
           awayGameScore,
           currentSet,
           currentServe,
           playerInjury,
           isRain,
       },
       eSportInfo:{
           isStartingSoon
       }
   }
]
```

| Name| Format | Description |
| ------ | ------ | ------ |
|eventId|int|Specifies the identifier of the event.|
|eventStatus|string|Specifies the status of the event.<br>running/closed/postponed/ deleted|
|globalShowTime|DateTime|Specifies the start time for the event. (time zone GMT+0)|
|hasLiveMarket|bool|Specifies the event has a live market.|
|marketCount|int|Specifies the amount of markets for each event.|
|marketCategories|int[]|Specifies the categories of all markets for each event.<br>0: None <br>1: FullTime <br>2: Half <br>3: Corners /Bookings <br>4: Intervals <br>5: Specials <br>6: Players <br>7: FastMarket <br>8: Quarter <br>9: ExtraTime <br>10: Penalty <br>11-19: E-Sports Map 1-9 |
|gameInfo|GameInfo|Specifies the information of the game.|
|soccerInfo|SoccerInfo|Specifies the information of the soccer.|
|tennisInfo|TennisInfo|Specifies the information of the tennis.|
|beachVolleyBallInfo|BeachVolleyBallInfo|Specifies the information of the beach volleyball.|
|eSportInfo|ESportInfo|Specifies the information of the E-Sport.|

#### GameInfo

| Name| Format | Description |
| ------ | ------ | ------ |
|livePeriod|byte|Specifies the current part of the game.<br>If the value is 0, the front end should not be displayed the time. <br>It means the game is at a special time. |
|seconds|int|Specifies the current game time in seconds.|
|isNeutral|bool|Specifies the game is neither hold in home nor away site.|
|isHt|bool|Specifies the event is in the half time interval.|
|isBreak|bool|Specifies the game is in break time.|
|isClosed|bool|Specifies the event has been closed|
|inJuryTime|byte|Specifies the injury time of the game.|
|delayLive|bool|Specifies whether the event is delaying.|
|gameStatus|byte|Specifies the status for the game.<br>1=PRC; 2=PPen; 3=VAR; 4=Penalty; 5=Injury; 6=Sudden Death |
|inPlayTime|string|Specifies the steps of the event is going.|
|liveHomeScore|int|Specifies the current score of home team.|
|liveAwayScore|int|Specifies the current score of away team.|

#### SoccerInfo

| Name| Format | Description |
| ------ | ------ | ------ |
|homeRedCard|byte|Specifies the number of red cards of Home’s.|
|awayRedCard|byte|Specifies the number of red cards of Away’s.|
|homeYellowCard|byte|Specifies the number of yellow cards of Home’s.|
|awayYellowCard|byte|Specifies the number of yellow cards of Away’s.|

#### TennisInfo

| Name| Format | Description |
| ------ | ------ | ------ |
|homeGameScore|int[]|Specifies the number of the point in a set, the Home player got.|No|—|
|awayGameScore|int[]|Specifies the number of the point in a set, the Away player got.|No|—|
|homePointScore|string|Specifies the Home’s point of current game.|No|—|
|awayPointScore|string|Specifies the Away’s point of current game.|No|—|
|currentSet|int|Specifies the current set.|No|—|
|currentServe|int|Specifies which team is current server.|No|—|

#### BeachVolleyBallInfo

| Name| Format | Description |
| ------ | ------ | ------ |
|homeGameScore|int[]|Specifies the number of the point in a set, the Home player got.|No|—|
|awayGameScore|int[]|Specifies the number of the point in a set, the Away player got.|No|—|
|currentSet|int|Specifies the current set.|No|—|
|currentServe|int|Specifies which team is the current server.|No|—|
|playerInjury|int|Specifies which team is injury.<br>0=no one, 1=home, 2=away, 3=both |No|—|
|isRain|bool|Specifies whether the weather is raining. |No|—|

#### ESportInfo

| Name| Format | Description |
| ------ | ------ | ------ |
|isStartingSoon|bool|Specifies the competition is starting soon.|No|—|