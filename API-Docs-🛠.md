## Register 

Register a user to use the application

`/api/register` 
`POST`

### Input
`Content-Type:` `application/json`
```
{
  name: userName,
  email: email,
  password: password,
  organization: organizationName
}
```

### Response
`Content-Type:` `application/json`
```
{
  "user": {
    "id": 12,
    "name": "Docs",
    "email": "docs@deep.ditch",
    "role": "user",
    "created_at": {
      "date": "2018-10-20 17:50:37.000000",
      "timezone_type": 3,
      "timezone": "UTC"
    },
    "updated_at": {
      "date": "2018-10-20 17:50:37.000000",
      "timezone_type": 3,
      "timezone": "UTC"
    },
    "organization": {
      "id": 1,
      "name": "Default Organization",
      "address": "123 Woodward Ave",
      "city": "Detroit",
      "state": "Michigan",
      "zip": 48202,
      "created_at": null,
      "updated_at": null
    }
  }
}
```
### Error Response
#### Email has already been registered
```
{
  "message": "The given data was invalid.",
  "errors": {
    "email": [
      "The email has already been taken."
    ]
  }
}
```
#### Email is invalid
```
{
  "message": "The given data was invalid.",
  "errors": {
    "email": [
      "You must provide a valid email address."
    ]
  }
}
```
#### Password is of insufficient length
```
{
  "message": "The given data was invalid.",
  "errors": {
    "password": [
      "The password must be at least 10 characters."
    ]
  }
}
```

Login returns a jwt token which we'll use in React 

### Register
```
curl -X POST \
  http://127.0.0.1:8000/api/register \
  -H 'x-requested-with: XMLHttpRequest' \
  -F email=admin@admin.com \
  -F name=Administrator \
  -F password=admin@admin.com \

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
  http://127.0.0.1:8000/api/road-damage/42 \
  -H 'authorization: Bearer eyJ0eXAiOiJKV1QiLCJh....' 
```

```
{
  "data": {
    "id": 42,
    "user_id": 4,
    "latitude": 42.344605,
    "longitude": -83.282709,
    "image": "http://localhost/storage/roaddamage/bQvjrb2e41cYupachvUsx5anue5S5O3dYGIHfDAe.png",
    "created_at": {
      "date": "2018-09-28 04:37:37.000000",
      "timezone_type": 3,
      "timezone": "UTC"
    },
    "updated_at": {
      "date": "2018-09-28 04:37:37.000000",
      "timezone_type": 3,
      "timezone": "UTC"
    },
    "organization": {
      "id": 1,
      "name": "Defautlt Organization",
      "address": "123 Woodward Ave",
      "city": "Detroit",
      "state": "Michigan",
      "zip": 48202,
      "created_at": null,
      "updated_at": null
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
    "id": 46,
    "user_id": 4,
    "latitude": "44.344605",
    "longitude": "-82.282709",
    "image": "http://localhost/storage/roaddamage/36EgOZQxt5WXQBpROhf0Z0yxDEQEHvFSj0LTaLdP.png",
    "created_at": {
      "date": "2018-09-28 04:45:09.000000",
      "timezone_type": 3,
      "timezone": "UTC"
    },
    "updated_at": {
      "date": "2018-09-28 04:45:09.000000",
      "timezone_type": 3,
      "timezone": "UTC"
    },
    "organization": {
      "id": 1,
      "name": "Defautlt Organization",
      "address": "123 Woodward Ave",
      "city": "Detroit",
      "state": "Michigan",
      "zip": 48202,
      "created_at": null,
      "updated_at": null
    }
  }
}

````
