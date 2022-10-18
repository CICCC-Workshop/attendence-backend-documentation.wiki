## Appointments Endpoints
### get all appointments of a single user
* endpoint: `/api/users/:userId/appointments`
* method: "GET"
* notes
  * authorization header needed

response body sample
```json
[
  [
    {
      "month": 10,
      "date": 1,
      "options": [
        {
          "time": "9:00 AM",
          "isAvailable": true
        },
        {
          "time": "10:00 AM",
          "isAvailable": true
        },
        {
          "time": "11:00 AM",
          "isAvailable": false
        },
        {
          "time": "12:00 PM",
          "isAvailable": true
        },
        {
          "time": "1:00 PM",
          "isAvailable": true
        },
        {
          "time": "2:00 PM",
          "isAvailable": false
        },
        {
          "time": "3:00 PM",
          "isAvailable": true
        },
        {
          "time": "4:00 PM",
          "isAvailable": true
        }
      ]
    },
    {
      "month": 10,
      "date": 2,
      "options": [
        {
          "time": "9:00 AM",
          "isAvailable": true
        },
        {
          "time": "10:00 AM",
          "isAvailable": true
        },
        {
          "time": "11:00 AM",
          "isAvailable": false
        },
        {
          "time": "12:00 PM",
          "isAvailable": false
        },
        {
          "time": "1:00 PM",
          "isAvailable": true
        },
        {
          "time": "2:00 PM",
          "isAvailable": false
        },
        {
          "time": "3:00 PM",
          "isAvailable": true
        },
        {
          "time": "4:00 PM",
          "isAvailable": true
        }
      ]
    },
  ...
  ...
  ...
  ]
]
```

### post new appointment
* endpoint: `/api/users/appointments`
* method: "POST"
* notes
  * authorization header needed

request body sample
```json
{
    "created_by": "633218ce558dd4d6970078a9", // id of user creating appointment
    "target_user": "63321859558dd4d6970078a0", // id of user being created appointment with
    "datetime": 1664298000000 // timestamp of starting time
}
```

### confirm new appointment
* endpoint: `/api/users/appointments/:appointmentId/confirm`
* method: "PUT"
* notes
  * authorization header needed

response body sample
```json
{
    "message": "appointment is now confirmed",
    "appointment": {
        "_id": "632cdc72c1d7431f03a2d415",
        "created_by": "62fc23e54b05a98e219ed59a",
        "target_user": "63067c73e7103049128e527d",
        "datetime": 1662307200000,
        "status": "Active",
        "__v": 0
    }
}
```

### cancel appointment
* endpoint: `/api/users/appointments/:appointmentId/cancel`
* method: "PUT"
* notes
  * authorization header needed

response body sample
```json
{
    "message": "appointment is now canceled",
    "appointment": {
        "_id": "632cdc72c1f7221f03a2d415",
        "created_by": "62fc23e74b05a98e179ed59a",
        "target_user": "63067c74e7108049128e527d",
        "datetime": 1662307200000,
        "status": "Canceled",
        "__v": 0
    }
}
```