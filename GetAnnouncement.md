This API is to get the public message by time frame.

## Request
```http request
GET
URI: /sports/{version}/GetAnnouncement?start=2021-02-01&end=2021-02-05&stickOption=0&language=en
Content-Type: application/json
Accept-Encoding: br, gzip, deflate
X-Forwarded-For: client ip (If using API via proxy)
Authorization: Bearer {JWT token}
```
| Parameter | Format | Mandatory | Description |
| ------ | ------ | ------ | ------ |
|Start|Datetime|Yes|Specifies the date from when. |
|End|Datetime|Yes|Specifies the date end to when.<br>The date is up to 7 days.|
|StickOption|int|--|Specifies which announcements to display. <br> 0 : display all (default)<br>1 : top special announcements <br>2 : normal announcements|
|Language|string|--|Specifies the language.<br>The default language is EN (English).|

## Response
```
[
    {
        "messageId": int,
        "postTime": DateTime,
        "isSticky": bool,
        "message": string
    }
]
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
|messageId|int|Specifies the unique id for the message.|
|postTime|DateTime|Specifies the time of the message been posted.|
|isSticky|bool|Specifies whether the announcement is sticky. |
|message|string|Specifies the message content.|
