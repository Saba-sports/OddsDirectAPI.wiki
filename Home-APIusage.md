### Http Pull
For example, you make the following call use /events endpoint

```
GET /SportsBook/GetEvents?query=$filter=sporttype eq 1&includeMarkets=&language=cs
Host: licevo.oneops.net:9000
Accept: application/json
Authorization: Bearer {JWT token}
```

The response will provide the current snapshot of the targeted data:
```
{
"sports": [{...},{...},{...},{...},{...},{...},{...},{...},{...},{...}],
"leagues": [{...},{...},{...},{...},{...},{...},{...},{...},{...},{...}],
"events": [{...},{...},{...},{...},{...},{...},{...},{...},{...},{...}],
"markets": [{...},{...},{...},{...},{...},{...},{...},{...},{...},{...}],
"outrights": [{...},{...},{...},{...},{...},{...},{...},{...},{...},{...}],
}
```

### HTTP parameters
| Parameter | Description |
| ------ | ------ |
| query | Specific the query parameters for using odata query format |
| from | Specific the start date of the data. It can be inputed seperately |
| until | Specific the end date of the data. It can be inputed seperately |
| language | Specific the language of the response context  |
| includeMarkets | This parameter is only used in **/GetEvents** to specify whether it is necessary to return the market information. <br /> **If the parameter of includeMarkets does not include in the query parameters, market information will be responsed by default.** <br /> **includeMarkets = $filter=bettype eq 128;** Market information is returned with conditions specified by parameters. <br /> **includeMarkets = none;** Market information is not returned by default |

###Odata Query
A query is part of a URL that is used to request specific data.

#### **support odata options**
| Parameter | Description | Example |
| ------ | ------ | ------ |
|$filter | Allows filtering a collection of resources that are addressed by a request URL | $filter=sporttype eq 1|
|$orderby| Allows requesting resources in either ascending or descending order <br>- ASC： the data from smallest to largest <br>- DESC： the data form largest to smallest | $orderby=sporttype desc|
|$top | Allows requesting a specific number of top results to be included in the result | $top=100|
|$skip | Allows requesting a number of items to be skipped and not included in the result | $Skip=50|
|& | Allows combining the options in a query | $filter=sporttype eq 1&$top=50|

#### **support odata options**
| Parameter | Description | Example |
| ------ | ------ | ------ |
| eq | Equal | $filter=sporttype eq 1|
| ne | Not equal | $filter=sporttype ne 2|
| lt | Less than | $filter=bettype lt 20|
| le | Less than or equal | $filter=bettype le 20|
| gt | Greater than | $filter=bettype gt 20|
| ge | Greater than or equal | $filter=bettype ge 20|
| in | in | $filter=sporttype in (1,2)|
| or | Logical or | $filter=sporttype eq 1 or sporttype eq 2|
| and | Logical and | $filter=sporttype eq 1 and isparlay eq true|