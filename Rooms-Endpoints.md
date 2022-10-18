## Rooms Endpoints
### get all rooms 
- endpoint: `/api/rooms/`
- method:"GET"

response body sample
```json
[
    {
        "_id": "6334eaf064e8a6df4ed2221c",
        "name": "Amazon Room",
        "type": "classroom",
        "floor": 3,
        "description": "This room has AC",
        "picture_url": "http://res.cloudinary.com/ditucvfmr/image/upload/v1664919008/attendance/rooms/6334eaf064e8a6df4ed2221c.png",
        "total_seats": 30
    },
    {
        "_id": "6335e24c64e8a6df4ed2223f",
        "name": "Facebook Room",
        "type": "classroom",
        "floor": 3,
        "description": "This room has a projector",
        "picture_url": "https://trtrtewfergregertyuifghj.jpg",
        "total_seats": 20
    },
    {
        "_id": "6335f9fc3ae83c2f014f3127",
        "name": "Amazon room ~ 1st Floor",
        "type": "classroom",
        "floor": 1,
        "description": "This class location is at first floor and next to elevator.",
        "picture_url": "",
        "total_seats": 30,
        "__v": 0
    },
    {
        "_id": "6335fe33ee26feba6c20f4e3",
        "name": "Amazon room ~ 1st Floor",
        "type": "classroom",
        "floor": 1,
        "description": "This class location is at first floor and next to elevator.",
        "picture_url": "",
        "total_seats": 30,
        "__v": 0
    }
]
```

  

### get information of specific single room
- endpoint: `/api/rooms/:roomId`
- method:"GET"

response body sample
```json
{
    "room": {
        "_id": "6335fe33ee26feba6c20f4e3",
        "name": "Amazon room ~ 1st Floor",
        "type": "classroom",
        "floor": 1,
        "description": "This class location is at first floor and next to elevator.",
        "picture_url": "",
        "total_seats": 30,
        "__v": 0,
        "nextAvailableTime": "2022-10-19 08:00"
    }
}
```



### make room
- endpoint: `/api/rooms/`
- method:"POST"
- notes
  - authorization header needed
  

### change room's photo
- endpoint: `/api/rooms/:roomId/update-photo`
- method:"POST"
- notes
  - authorization header needed
  - send image to server by FormData and the keyname should be `photo`


response data sample
```json
{
    "room": {
        "_id": "6334eaf064e8a6df4ed2221c",
        "name": "Amazon Room",
        "type": "classroom",
        "floor": 3,
        "description": "This room has AC",
        "picture_url": "http://res.cloudinary.com/ditucvfmr/image/upload/v1664919008/attendance/rooms/6334eaf064e8a6df4ed2221c.png",
        "total_seats": 30
    },
    "message": "room photo is updated successfully!!!"
}
```


### update room's information
- endpoint: `/api/rooms/:roomId`
- method:"PUT"
- notes
  - authorization header needed

### delete room
- endpoint: `/api/rooms/:roomId`
- method:"DELETE"
- notes
  - authorization header needed