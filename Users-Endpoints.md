## Users Endpoints
### get user info
* endpoint: `/api/user/me`
* method: "GET"
* notes
  * authorization header needed

request body sample
```
{
    "username": "john1234"
    "full_name": "john doe",
    "email": "jd@test.com",
    "password": "jd123456"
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

### update user photo
* endpoint: `/api/user/update-photo`
* method: "POST"
* notes
  * authorization header needed
* request body
  * (Content-type: form-data)
  * key name: `photo`