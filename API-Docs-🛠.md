Login returns a jwt token which we'll use in React 

### Register
```
curl -X POST \
  http://127.0.0.1:8000/api/register \
  -H 'x-requested-with: XMLHttpRequest' \
  -F email=admin@admin.com \
  -F name=Administrator \
  -F password=admin@admin.com
```

returns 
```
{
  "success": true,
  "data": [
    "Registration success."
  ]
}
```

^ maybe we want to return the token here by default

### Login

```
curl -X POST \
  http://127.0.0.1:8000/api/login \
  -H 'x-requested-with: XMLHttpRequest' \
  -F email=admin@admin.com \
  -F password=admin@admin.com
```

returns

```
{
  "access_token": "eyJ0eXAiOiJKV...",
  "token_type": "bearer",
  "expires_in": 3600
}
```

### Logout:

This one is a GET with an authorization header

```
curl -X GET \
  http://127.0.0.1:8000/api/logout \
  -H 'authorization: Bearer eyJ0eXAiOiJKV1QiLCJh...' ```
```

```
{
  "message": "Successfully logged out"
}
```

If you provide an invalid token:

```
{
  "error": "Unauthenticated."
}
```

### GETing a road damage

You need to send a (valid) token in the headers, if not: 

```
$ curl  http://127.0.0.1:8000/api/road-damage/12 
{
  "error": "Unauthenticated."
}
```

if you do: 

```
curl -X GET \
  http://127.0.0.1:8000/api/road-damage/12 \
  -H 'authorization: Bearer eyJ0eXAiOiJKV1QiLCJh....' 
```

```
{
  "data": {
    "id": 12,
    "user_id": 1008,
    "latitude": 42.344605,
    "longitude": -83.282709,
    "image": "http://localhost/storage/roaddamage/m6nn2zgMO9uCYhjVWKssDbk6TbBvg4wYScHQDcuP.jpeg",
    "created_at": {
      "date": "2018-09-16 20:08:17.000000",
      "timezone_type": 3,
      "timezone": "UTC"
    },
    "updated_at": {
      "date": "2018-09-16 20:08:17.000000",
      "timezone_type": 3,
      "timezone": "UTC"
    }
  }
}
```

To insert:

```
curl -X POST \
  http://127.0.0.1:8000/api/road-damage/new \
  -H 'authorization: Bearer eyJ0eXAiO...' \
  -F 'image=@/Users/hassanbazzi/Downloads/image.png' \
  -F latitude=42.344605 \
  -F longitude=-83.282709 \
```
Notice how we are no longer sending the user ID manually (very bad security wise). Instead the user id is grabbed from the token 🔐

returns

```
{
  "data": {
    "id": 41,
    "user_id": 1,
    "latitude": "42.344605",
    "longitude": "-83.282709",
    "image": "http://localhost/storage/roaddamage/KJudYUp5aNndDEDTpkcXZUODTdSIKylENBCEiRSR.png",
    "created_at": {
      "date": "2018-09-23 17:01:55.000000",
      "timezone_type": 3,
      "timezone": "UTC"
    },
    "updated_at": {
      "date": "2018-09-23 17:01:55.000000",
      "timezone_type": 3,
      "timezone": "UTC"
    }
  }
}
````
