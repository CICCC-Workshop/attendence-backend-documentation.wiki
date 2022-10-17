## Users Endpoints
### get user info
* endpoint: `/api/user/me`
* method: "GET"
* notes
  * authorization header needed

request body sample
```
no request body required
```
response body sample
```
{
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCL9.eyJlbWDpbCI6InJ5c3NAdGVzdC5lbWFpbCIsKnVzZXJJZPI2IjYzMzIxM2RkYzkwMzExNGJhNTYwMjkzMiIsImlhdCI6MTY2NjA0NzM5NywiZXhwIjoxNjgzMzW3Mzk3fQ.SfsVCh92G3KMwjoMTEcbTa8rak7JI9EbYEmxoM9nB_A",
    "user": {
        "_id": "643213orc903214ca3202932",
        "password": "$2b$10$TPsuKFYVoMrJjAGzlKh6Kedg4wUEhDCFgH5GrNVnq1lzlJ7Gz8tUK",
        "email": "jd@test.email",
        "role": [],
        "__v": 0
    },
    "appointments": [],
    "reservations": [
        {
            "_id": "65488f460e724fcdc1942f43",
            "type": "weekly",
            "room_id": "6334raf062e8a6df4ed2321c",
            "status": "Pending",
            "start_date": "2022-10-13",
            "end_date": "2022-10-14",
            "start_time": "11:00",
            "end_time": "12:30",
            "duration": 12,
            "__v": 0
        },
        {
            "_id": "6348972ad6f24623e332b5c6",
            "type": "weekly",
            "room_id": "6334raf062e8a6df4ed2321c",
            "status": "Pending",
            "start_date": "2022-10-11",
            "end_date": "2022-10-12",
            "start_time": "11:00",
            "end_time": "12:30",
            "duration": 12,
            "__v": 0
        },
        {
            "_id": "6348976df2f24638e332b5d0",
            "type": "weekly",
            "room_id": "6334eaf564e5a6df4ed2221c",
            "status": "Pending",
            "start_date": "2022-10-20",
            "end_date": "2022-10-21",
            "start_time": "16:00",
            "end_time": "17:30",
            "duration": 12,
            "__v": 0
        }
    ]
}
```

### update user info
* endpoint: `/api/user/information-update`
* method: "PUT"
* notes
  * authorization header needed

request body sample
```
{
    "full_name": "john doe",
    "email": "jd@test.com",
    "current_program": "WMAD",
    "social": "{
      "discord": "", // discord link
      "slack": "", // slack link
      "linkedin": "" // linkedin link
    }",
}
```
response body sample
```
{
    "social": {
        "discord": "mydiscordlink",
        "slack": "myslacklink",
        "linkedin": "mylinkedlink"
    },
    "_id": "634ddaef40c3dec598f24281",
    "email": "ryosoma12.22@gmail.com",
    "role": [],
    "__v": 0,
    "full_name": "john doe",
    "current_program": "WMAD"
}
```

### update user photo
* endpoint: `/api/user/update-photo`
* method: "POST"
* notes
  * authorization header needed
* request body
  * (Content-type: form-data)
  * key name: `photo`

response body sample
```
{
    "message": "user photo is updated successfully!!",
    "user": {
        "social": {
            "discord": "mydiscordlink",
            "slack": "myslacklink",
            "linkedin": "mylinkedlink"
        },
        "_id": "634ddaef40c3dec238f24281",
        "email": "jd@test.email",
        "role": [],
        "__v": 0,
        "full_name": "john doe",
        "current_program": "WMAD",
        "photo": "http://res.cloudinary.com/thepathandfilenamefortheupdatedimage.jpg"
    }
}
```