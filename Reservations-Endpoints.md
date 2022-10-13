## Reservations Endpoints
### get all reservations
* endpoint: `/api/rooms/reservations`
* method: "GET"
* notes
  * authorization header needed

### get all reservations of single room
* endpoint: `/api/rooms/:roomId/reservations`
* method: "GET"
* notes
  * authorization header needed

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

### cancel reservation
* endpoint: `/api/rooms/reservations/:reservationId/cancel`
* method: "PUT"
* notes
  * authorization header needed