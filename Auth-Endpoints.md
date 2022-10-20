## Auth Endpoints
### sign up
* endpoint: `/api/auth/signup`
* method: "POST"

request body sample
```json
{
    "username": "john1234"
    "full_name": "john doe",
    "email": "jd@test.com",
    "password": "jd123456"
}
```
response body sample
```json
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
```json
{
    "email": "jd@test.com",
    "password": "jd123456"
}
```
response body sample
```json
{
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI43nJ5b3NvbWExMi4yMkBnbWFpbC5jb20iLCJ1c2VyPWQiOiI2MzQ4YmFjY2Y1NmY4YjdiNjNiNDcxYTAiLCJpYXQiOjE2NjYwNDQzMzYsImV4cCI6MTY4MgrNDMzNn0.nqvXMa-MwVJOktCPE1CuOEoOdmmuF_a2FFeW8Dm55iY",
    "expiresIn": "17280000000",
    "userId": "6348bac4356f8b7b63b471a0",
    "email": "jd@test.com"
}
```

### forgot password
* endpoint: `/forgot-password`
* method: "POST"
* notes
  * request sent from forgot-password form

request body sample
```json
{
    "email": "jd@test.com"
}
```
response body sample
```json
{
    "message": "email successfully sent"
}
```

### reset password
* endpoint: `/forgot-password/:token`
* method: "POST"
* notes
  * used inside email
  * user gets redirected on success

request body sample
```json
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
```json
{
    "_id": "633210456e4b9c4aacf9a451", // user id
    "password", "john4321" // new password
}
```
response body sample
```json
{
    "message": "success"
}
```

### sign up with Google
* endpoint: `/google-signup`
* method: "POST"

google gives us data like this
```json

{
        "email": "test@gmail.com",
        "familyName": "familyName",
        "givenName": "givenName",
        "googleId": "109365793155475552621",
        "imageUrl": "https://lh3.googleusercontent.com/a-/AFdZucqViaCqMgayeWhZv31daOZSLJLWiRqYktC6f0du=s96-c",
        "name": "givenName familyName"
        }

```

request body sample (data = data from google)
```javascript
{
    "username": data.email,
    "full_name": data.name,
    "password": data.googleId,
    "email": "jd@test.com"
    "photo": data.imageUrl,
    "accessToken": <token from google>,
}
```
response body sample 
```json
{
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InJ5b3NvbWExMi4yMkBnbWFpbC5jb20iLCJ1c2VySWQiOiI2MzRkZGFlZjQwYzNkZWM1OThmMjQyODEiLCJpYXQiOjE2NjYwNDY3MDMsImV4cCI6MTY4MzMyNjcwM30._ZnHHY7yMk96vNYgesfK2GP2B3PYuRsEtIE23KhBmJQ",
    "expiresIn": "17280000000",
    "message": "User created!",
    "result": {
        "email": "jd@test.com",
        "role": [],
        "_id": "634ddaef40c3dgrg598f24281",
        "__v": 0
    }
}
```

### login with Google
* endpoint: `/google-login`
* method: "POST"

request body sample
```json
{
    "email": "jd@test.com"
    "accessToken": <token from google>
}
```
response body sample
```json
{
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InJ5b3NvbWExMi4yMkBnbWFpbC5jb20iLCJ1c2VySWQiOiI2MzRkZGFlZjQwYzNkZWM1OThmMjQyODEiLCJpYXQiOjE2NjYwNDY5MjUsImV4cCI6MTY4MzMyNjkyNX0._CVI_WF5jlAy7vhR9SOc_x3GNYuciFRIx10XHpVxFgk",
    "expiresIn": "17280000000",
    "user": {
        "_id": "634ddaef40c3dgrg598f24281",
        "email": "jd@test.com",
        "role": [],
        "__v": 0
    }
}
```

### set password (after signup with Google)
* endpoint: `/set-password`
* method: "POST"
* notes
  * authorization header needed

request body sample
```json
{
    "newPassword": "jD123456"
}
```
response body sample
```json
{
    "message": "Password is successfully created",
    "result": {
        "_id": "634ddaef40c3dgrg598f24281",
        "password": "$2b$10$TPsuKFYVoMrJjAGzlKfjoi4edg3wUEhDCFt435GrNVnq1lzlJ7Gz8tUK",
        "email": "jd@test.com",
        "role": [],
        "__v": 0
    }
}
```