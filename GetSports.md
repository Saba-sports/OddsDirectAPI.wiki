This API is to get how many events count and parlay count for each sport. 

## Request
```http request
GET  /Sports/{version}/GetSports?until=2021-02-28&language=cs
Accept: application/json
Authorization: Bearer {JWT token}
```

| Parameter | Description |
| ------ | ------ |
| query | Specific the query parameters for using odata query format |
| from | Specific the start date of the data. It can be inputted separately |
| until | Specific the end date of the data. It can be inputted separately |
| language | Specific the language of the response context |

## Response
```
{    
    "sports": Sport[]   
} 
```
| Name| Format | Description |
| ------ | ------ | ------ |
| sports | Sport array| Specifies the information of sport |

### **Sport**
```
{  
    "sportType": int  
    "sportName": string,  
    "gameCount": int,
    "parlayGame": int  
} 
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|sportType|int|Specifies the identifier of the sport.|Yes|$filter=sporttype eq 1|
|sportName|string|Specifies the name of the sport.|Yes|$filter=sportname eq 'soccer'|
|gameCount|int|Specifies the amount of the event.|No|—|
|parlayGame|int|Specifies the amount of the parlay’s event.|No|—|
