## Auth Endpoints
### sign up
* endpoint: `/api/auth/signup`
* method: "POST"

request body sample
```
{
    "username": "john1234"
    "full_name": "john doe",
    "email": "jd@test.com",
    "password": "jd123456"
}
```
response body sample
```
{
    "message": "User created!",
    "result": {
        "username": "john1234",
        "full_name": "john doe",
        "password": "$2b$10$TNgORatbX9i5.eZGqGIrWuT2FBEDHaF5xdy2nBafSV2f/jHJ9dyii",
        "email": "jd@test.com",
        "role": [],
        "_id": "634ddfoij44e2682cdcd7196",
        "__v": 0
    }
}
```

### login
* endpoint: `/api/auth/login`
* method: "POST"

request body sample
```
{
    "email": "jd@test.com",
    "password": "jd123456"
}
```

### forgot password
* endpoint: `/forgot-password`
* method: "POST"
* notes
  * request sent from forgot-password form

request body sample
```
{
    "email": "jd@test.com"
}
```

### reset password
* endpoint: `/forgot-password/:token`
* method: "POST"
* notes
  * used inside email

request body sample
```
{
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
}
```

### create new password
* endpoint: `/new-password`
* method: "POST"

request query params
```
token: token in the link sent with email
```
request body sample
```
{
    "_id": "633210456e4b9c4aacf9a451", // user id
    "password", "john4321" // new password
}
```

### sign up with Google
* endpoint: `/google-signup`
* method: "POST"

request body sample
```
{
    "email": "jd@test.com"
    "accessToken": "token from google"
}
```

### login with Google
* endpoint: `/google-login`
* method: "POST"

request body sample
```
{
    "email": "jd@test.com"
    "accessToken": "token from google"
}
```

### set password (after signup with Google)
* endpoint: `/google-login`
* method: "POST"
* notes
  * authorization header needed

request body sample
```
{
    "email": "jd@test.com"
    "newPassword": "jD123456"
}