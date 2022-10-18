## Reservations Endpoints
### get all reservations
* endpoint: `/api/rooms/reservations`
* method: "GET"
* notes
  * authorization header needed

response body sample
```
[
    {
        "_id": "63488f660e724fcdc1942f73",
        "type": "weekly",
        "room_id": "6334eaf064e8a6df4ed2221c",
        "status": "Pending",
        "start_date": "2022-10-13",
        "end_date": "2022-10-14",
        "start_time": "11:00",
        "end_time": "12:30",
        "duration": 12,
        "__v": 0
    },
    {
        "_id": "63488f660e724fcdc1942f73",
        "type": "non-weekly",
        "room_id": "6334eaf064e8a6df4ed2221c",
        "status": "Pending",
        "start_date": "2022-10-16",
        "end_date": "2022-10-16",
        "start_time": "13:00",
        "end_time": "14:30",
        "duration": null,
        "__v": 0
    }
```

### get all reservations of single room
* endpoint: `/api/rooms/:roomId/reservations`
* method: "GET"
* notes
  * authorization header needed

response body sample
```
[
    {
        "_id": "63488f660e724fcdc1942f73",
        "type": "weekly",
        "room_id": "6334eaf064e8a6df4ed2221c",
        "status": "Pending",
        "start_date": "2022-10-13",
        "end_date": "2022-10-14",
        "start_time": "11:00",
        "end_time": "12:30",
        "duration": 12,
        "__v": 0
    },
    {
        "_id": "63488f660e724fcdc1942f73",
        "type": "non-weekly",
        "room_id": "6334eaf064e8a6df4ed2221c",
        "status": "Pending",
        "start_date": "2022-10-16",
        "end_date": "2022-10-16",
        "start_time": "13:00",
        "end_time": "14:30",
        "duration": null,
        "__v": 0
    }
```

### post new reservation
* endpoint: `/api/rooms/reservations`
* method: "POST"
* notes
  * authorization header needed

request body sample
```
// weekly
{
    "roomId": "6335e24c64e8a6df4ed2223f",
    "type": "weekly",
    "startDate": "2022-10-03",
    "endDate": "2022-10-07",
    "startTime": "11:00",
    "endTime": "12:30",
    "duration": 12 //the number of weeks
}
// non_weekly
{
    "room_id": "6335e24c64e8a6df4ed2223f",
    "type": "non_weekly",
    "start_date": "2022-10-04",
    "end_date": "2022-10-06",
    "start_time": "12:00",
    "end_time": "14:00",
    "duration": null
}
```

### confirm new reservation
* endpoint: `/api/rooms/reservations/:reservationId/confirm`
* method: "PUT"
* notes
  * authorization header needed

response body example
```
{
    "message": "reservation is now confirmed",
    "reservation": {
        "_id": "6348972af6f24630e232b5c6",
        "type": "weekly",
        "room_id": "6334eaf024e8a6df4ed4421c",
        "status": "Active",
        "start_date": "2022-10-11",
        "end_date": "2022-10-12",
        "start_time": "11:00",
        "end_time": "12:30",
        "duration": 12,
        "__v": 0
    }
}
```

### cancel reservation
* endpoint: `/api/rooms/reservations/:reservationId/cancel`
* method: "PUT"
* notes
  * authorization header needed

response body example
```
{
    "message": "reservation is now canceled",
    "reservation": {
        "_id": "6348972af6f24630e232b5c6",
        "type": "weekly",
        "room_id": "6334eaf024e8a6df4ed4421c",
        "status": "Active",
        "start_date": "2022-10-11",
        "end_date": "2022-10-12",
        "start_time": "11:00",
        "end_time": "12:30",
        "duration": 12,
        "__v": 0
    }
}
```