## Appointments Endpoints
### get all appointments of a single user
* endpoint: `/api/users/:userId/appointments`
* method: "GET"
* notes
  * authorization header needed

### post new appointment
* endpoint: `/api/users/appointments`
* method: "POST"
* notes
  * authorization header needed

request body sample
```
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

### cancel appointment
* endpoint: `/api/users/appointments/:appointmentId/cancel`
* method: "PUT"
* notes
  * authorization header needed