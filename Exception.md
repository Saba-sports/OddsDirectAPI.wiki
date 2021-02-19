### The Response Format of The Exception.
```
{
  "statusCode": int,  
  "errorCode": string,  
  "message": string, 
}
```
### Status Codes
| HTTP Code | Description |
| ------ | ------ |
| 200 | Successful HTTP request. The response depends on the requested data.|
| 400 | The server cannot process the request. The reason might be incorrect syntax, invalid request, etc.|
| 401 | The authentication has failed. |
| 403 | The request is valid, but the server refuses the action. The user might not have the necessary permissions for a resource or may need an account of some sort. |
| 500 | Unexpected condition occurred. |

### SportBook Error Codes
| Error Code| Message | Description | 
| ------ | ------ | ------ |
| E001 | Internal Server Error | The server encountered an unexpected condition that prevented it from fulfilling the request. |
| E002 | Invalid parameter input | The parameter input are invalid or not support. |
| E003 | Invalid OData query attributes | The Odata query attributes are invalid or not support. |
| UM99 | System is under maintenance | System is under maintenance. |

### Betting Error Codes
| Error Code| Message | Description | 
| ------ | ------ | ------ |
| B001 | Internal Server Error | The server encountered an unexpected condition that prevented it from fulfilling the request.|
| B002 | Customer Not Found | The system can not find the customer information.|
| B003 | Duplicated Transaction Id | The transaction Id of vendor is duplicated|
| B004 | Invalidate Vendor Id | The vendor Id is invalidated. |
| B005 | Event closed or Invalid market ID | The Invalid market Id or event is been closed.|
| B006 | E-Sport Status Changed | [**E-Sport Only**] Event Status change between **In-Play** and **Starting Soon**.|
| B007 | Score Changed | The score has been changed.|
| B008 | Point Changed | The point has been changed.|
| B009 | Point Expired | The point is expired. |
| B010 | Odds Changed | The odds has been changed.|
| B011 | Odds Suspend | The odds is changing n**ow.|
| B012 | Odds Error | The odds is wrong. |
| B013 | Stake Problem | The stake is over maximum bet or under minimum bet.|
| B014 | Over Max Bet | The total bet for this event exceeds the maximum.|
| B015 | Price Closed | The price is closed and the market is temporarily closed.|
| B016 | Market Closed | The market is closed.|
| B017 | Insufficient balance | Insufficient customer balance.|
| B018 | Disabled Bet | The customer has some problems to bet. |
| B019 | Transaction Id Not Found | The system can not find the transaction Id. |
| B020 | SportType is Invalid | The sport type is invalid. |
| B021 | Under Parlay Count | The parlay game counts are under minimum count. |
| B022 | Lucky Parlay Error | Some problems in lucky parlay. |
| UM99 | System is under maintenance | System is under maintenance.|
