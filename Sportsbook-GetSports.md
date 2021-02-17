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
|sportName|string|Specifies the name of the sport.|No|—|
|gameCount|int|Specifies the amount of the event.|No|—|
|parlayGame|int|Specifies the amount of the parlay’s event.|No|—|
