# API Endpoints:
## Room
* `GET` `/room` Gets all rooms
```JSON
{
    "rooms":[
        {
            "roomId":1,
            "title":"Crazy Stream!",
            "viewers":100,
            "streamerId":1,
            "isLive":true
        },
        {
            "roomId":2,
            "title":"Amazing trip",
            "viewers":50,
            "streamerId":2,
            "isLive":false
        },
        {
            "roomId":3,
            "title":"Calm ride",
            "viewers":10,
            "streamerId":3,
            "isLive":true
        },
        {
            "roomId":4,
            "title":"Roof Surfing",
            "viewers":75,
            "streamerId":4,
            "isLive":false
        }
    ]
}
```
* `GET` `/room/live` Gets all rooms that are live
```JSON
{
    "rooms":[
        {
            "roomId":1,
            "title":"Crazy Stream!",
            "viewers":100,
            "streamerId":1,
            "isLive":true
        },
        {
            "roomId":3,
            "title":"Calm ride",
            "viewers":10,
            "streamerId":3,
            "isLive":true
        }
    ]
}
```
* `GET` `/room/:id` Gets the room matching specified ID
```JSON
{
    "roomId":3,
    "title":"Calm ride",
    "viewers":10,
    "streamerId":3,
    "isLive":true
}
```
* `PUT` `/room/:id` Updates the room matching specified ID
```JSON
{
    "roomId":3,
    "title":"NOT Calm ride",
    "viewers":2000,
    "streamerId":3,
    "isLive":true
}
```
## Person
* `GET` `/person` Gets all persons
```JSON
{
    "persons":[
        {
            "personid":1,
            "name":"Harry",
            "publicKey":"OAIlfa;mpgh[fufahlajlnsflANolfhgoawo23iholadfbt24pihtglslba",
            "satochi":0.00009,
            "followedRoomIds":[2,4]
        },
        {
            "personid":2,
            "name":"Herbert",
            "publicKey":"AAO:fa/ajfAigbol24labs;1LAHG",
            "satochi":500.21884875,
            "followedRoomIds":[1]
        },
        {
            "personid":2,
            "name":"Honda",
            "publicKey":"96502Afbf.qhfCVFÄGH23kbrf.AUvg1ou3g5rf.k",
            "satochi":0,
            "followedRoomIds":[1,3]
        }
    ]
}
```
* `GET` `/person/:id` Gets the person matching the specified ID
```JSON
{
    "personid":2,
    "name":"Herbert",
    "publicKey":"AAO:fa/ajfAigbol24labs;1LAHG",
    "satochi":500.21884875,
    "followedRoomIds":[1]
}
```
* `GET` `/person/login` Gets the person depending on the attached signature
```JSON
{
    "personid":2,
    "name":"Herbert",
    "publicKey":"AAO:fa/ajfAigbol24labs;1LAHG",
    "satochi":500.21884875,
    "followedRoomIds":[1]
}
```
* `PUT` `/person/:id` Updates the person matching the specified ID
```JSON
{
    "personid":2,
    "name":"Herbert",
    "publicKey":"AAO:fa/ajfAigbol24labs;1LAHG",
    "satochi":999.9999999999999,
    "followedRoomIds":[1,2,3,4]
}
```
## ChatMessage
* `GET` `/chatmessage` Gets all chatmessages
```JSON
{
    "chatMessages":[
        {
            "messageId":1,
            "personId":1,
            "room":1,
            "message":"Amazing stream!",
            "dateTime":"2022-06-14 15:04:20",
            "hash":"aiophfa;0pfsagaodhgoadhgo;ehoahgpia;hdguo"
        },
        {
            "messageId":2,
            "personId":1,
            "room":1,
            "message":"Great conten!",
            "dateTime":"2022-06-14 15:04:35",
            "hash":"kghgpapgdhbq;hgo;ahego4yho;i4hohg"
        },
        {
            "messageId":3,
            "personId":1,
            "room":2,
            "message":"Other stream is better",
            "dateTime":"2022-06-14 15:05:03",
            "hash":"p;fhapHFpáspf'hagih'3iohphohd;ogfout324h5gi"
        },
        {
            "messageId":4,
            "personId":2,
            "room":1,
            "message":"Good thing I joined this",
            "dateTime":"2022-06-14 15:12:52",
            "hash":"piaha'hf|PHGAP|GHDhapgfhwhaigoihdgoh4ohwioh"
        },
        {
            "messageId":5,
            "personId":3,
            "room":2,
            "message":"Why is nobody watching this?",
            "dateTime":"2022-06-15 00:00:00",
            "hash":"oafhao;fho;h4o;36o3h4ogthsdp;h;i2ufhgt2outfji"
        }
    ]
}
```
* `GET` `/chatmessage/:roomid` Gets all the messages matching the specified ID
```JSON
{
    "chatMessages":[
        {
            "messageId":1,
            "personId":1,
            "room":1,
            "message":"Amazing stream!",
            "dateTime":"2022-06-14 15:04:20",
            "hash":"aiophfa;0pfsagaodhgoadhgo;ehoahgpia;hdguo"
        },
        {
            "messageId":2,
            "personId":1,
            "room":1,
            "message":"Great conten!",
            "dateTime":"2022-06-14 15:04:35",
            "hash":"kghgpapgdhbq;hgo;ahego4yho;i4hohg"
        },
        {
            "messageId":4,
            "personId":2,
            "room":1,
            "message":"Good thing I joined this",
            "dateTime":"2022-06-14 15:12:52",
            "hash":"piaha'hf|PHGAP|GHDhapgfhwhaigoihdgoh4ohwioh"
        }
    ]
}
```
* `POST` `/chatmessage` Adds a new chatmessage to the DB
```JSON
{
            "messageId":6,
            "personId":3,
            "room":2,
            "message":"I am a new message!",
            "dateTime":"2022-06-15 00:00:10",
            "hash":"AGHPAHGOAhohtohsough2oh3orfo;uh2o;4guf"
}
```
## Development
* `POST` `/room` Adds a new room
* `POST` `/person` Adds a new person