
# Introduction

This documentation is for outlining the API endpoints that may be called on an active deep.ditch web application instance.

## Notes

This is an HTTP REST API. The requests are made via HTTP.

### JSON Input
The application expects JSON input and thus the following header must be set:

```
  -H 'Accept: application/json'
```

### JSON Output
The application will return a JSON response in all cases.

### Authorization header
For protected routes, you must specify your API Token (a JWT which can be generated from within the deep.ditch web application) in the header of your request:

```
  -H 'Authorization: Bearer eyJ0eX(...).eyJpc3M(...).9ZVcDHGyF(...)' 
```

### Endpoint Documentation Format

**Name of Endpoint**
- **Description:** Describes what the endpoint is to be used for
- **Verb:** The HTTP verb to be used for the request (i.e. GET, POST, etc)
- **Endpoint:** All API endpoints are prefixed with '/api/' and followed by a unique name, i.e. '/api/login'
- **Controller**: The controller within our codebase that would handle this request

**Request Header:**

States the parameters that must be set in the header for this HTTP request

**Minimum Role**: 

Any valid JWT for the deep.ditch web application will have an associated role: 
General User
Organization Administrator
Model Training Application

An Organization Administrator is a special role which may perform all of the actions a General User can.
Any API Token generated in the deep.ditch web application has the role of "Organization Administrator".

A Model Training Application role only allows specific actions, and cannot perform all of the actions that a general user can.

**Request Header:** 

The `Content-Type` header is always required:

```
Content-Type: application/json 
```

If the API Endpoint requires authorization, an authorization token must be set as well:

```
Authorization: Bearer eyJ0eXAiO...
```

**Request Input** 

Must be provided as JSON input

In this document, we will specify what input types are being expected and what input types may be required or optional. For example:

```
{
  "name": string, required
  "email": string, required
  "password": string, required
  "organization": string, optional
}
```

**Request Response**

The JSON output of a successful request as well as the HTTP status code that you should expect:
```
Content-Type: application/json
status: 200
{
  "message": "Successfully logged out"
}
```

**Error Response(s)**
- Description of possible response
```
Content-Type: application/json
status: 401
{
  "error": "Unauthenticated."
}
```

***

# Table of Contents
### Authorization
  - [Login](#login)
  - [Register](#register)
  - [Logout](#logout)
  - [Get Current User](#get-current-user)
### User Management
  - [Get Users in Organization](#get-users-in-organization)
  - [Get Pending Invitations](#get-pending-invitations)
  - [Invite a User](#invite-a-user)
  - [Revoke Invitation](#revoke-invitation)
  - [Remove a User](#remove-a-user)
### Road Damage
  - [Get List of Road Damages](#get-list-of-road-damages)
  - [Get Verified Damage Images](#get-verified-damage-images)
  - [Get A Road Damage](#get-a-road-damage)
  - [Report Road Damage](#report-road-damage)
  - [Change Verification of Road Damage Report](#change-verification-of-report)
  - [Change Status Label of Road Damage](#change-status-of-road-damage)
### API Keys
  - [Get API Tokens](#get-api-tokens)
  - [Generate an API Token](#generate-an-api-token)
  - [Expire an API Token](#expire-an-api-token)
### Machine Learning Models
  - [Upload a Machine Learning Model](#upload-a-new-machine-learning-model)
  - [Get Latest Machine Learning Model](#get-latest-machine-learning-model)

***

# Authorization

## Login
- **Description:** A user can login 
- **Verb:** `POST` 
- **Endpoint:** `/api/login`
- **Controller**: `AuthController`
- **Minimum Role**: None

**Request Header:**

`Content-Type: application/json`

**Request Input:**

```
{
  "email": string, required
  "password": string, required, minimum 10 characters
}
```
**Request Response:**

```
Content-Type: application/json
status: 200
{
"user": {
    "id": 12,
    "name": "Docs",
    "email": "docs@deep.ditch",
    "role": "user",
    "created_at": { ... },
    "updated_at": { ... },
    "organization": {
      "id": 1,
      "name": "Organization Name",
      "address": "123 Woodward Ave",
      "city": "Detroit",
      "state": "Michigan",
      "zip": 48202,
      "created_at": { ... },
      "updated_at": { ... }
    }
  },
  "access_token": "eyJ0eX..."
}
```
**Error Response(s):** 

- Incorrect credentials
```
Content-Type: application/json 
status: 422
{
 "error": "Invalid email or password!"
}
```

## Register
- **Description:** Register a user to use the application 
- **Verb:** `POST` 
- **Endpoint:** `/api/register` 
- **Controller**: `AuthController`
- **Minimum Role**: None

**Request Header:**

`Content-Type: application/json`

**Request Input:**

```
{
  "name": "userName",
  "email": "email",
  "password": "password",
  "organization": "organizationName"
}
```

**Request Response:**

```
Content-Type: application/json
status: 200
{
  "user": {
    "id": 12,
    "name": "Docs",
    "email": "docs@deep.ditch",
    "role": "user",
    "created_at": { ... },
    "updated_at": { ... },
    "organization": {
      "id": 1,
      "name": "Default Organization",
      "address": "123 Woodward Ave",
      "city": "Detroit",
      "state": "Michigan",
      "zip": 48202,
      "created_at": { ... },
      "updated_at": { ... }
    }
  }
}
```

**Error Response(s):**

- Email has already been registered
```
Content-Type: application/json 
status: 422
{
  "message": "The given data was invalid.",
  "errors": {
    "email": [
      "The email has already been taken."
    ]
  }
}
```
- Email is invalid
```
Content-Type: application/json 
status: 422
{
  "message": "The given data was invalid.",
  "errors": {
    "email": [
      "You must provide a valid email address."
    ]
  }
}
```
- Password is of insufficient length
```
Content-Type: application/json 
status: 422
{
  "message": "The given data was invalid.",
  "errors": {
    "password": [
      "The password must be at least 10 characters."
    ]
  }
}
```

## Logout
- **Description:** Invalidate the JWT provided in the header
- **Verb:** `GET` 
- **Endpoint:** `/api/logout` 
- **Controller**: `AuthController`
- **Minimum Role**: General User

**Request Header:**

```
  -H 'Accept: application/json'
  -H 'Authorization: Bearer eyJ0eX(...).eyJpc3M(...).9ZVcDHGyF(...)' 
```

**Request Header:** 

```
Content-Type: application/json
Authorization: Bearer eyJ0eXAiO...
```

**Request Input** 

```
{
}
```

**Request Output**

```
Content-Type: application/json 
status: 200
{
  "message": "Successfully logged out"
}
```

**Error Response(s)**

- No token provided or expired token provided
```
Content-Type: application/json 
status: 401
{
  "error": "Unauthenticated."
}
```

## Get Current User

- **Description:** Use the token in the header to get the current user information
- **Verb:** `GET` 
- **Endpoint:** `/api/me` 
- **Controller**: `AuthController`
- **Minimum Role**: General User

**Request Header:**

```
Content-Type: application/json
Authorization: Bearer eyJ0eXAiO...
```

**Request Input**
```
{
}
```

**Response Output**

```
Content-Type: application/json
status: 200
{
}
```

**Error Response(s)**
- No token provided or expired token provided
```
Content-Type: application/json 
status: 401
{
  "error": "Unauthenticated."
}
```

## Get Users in Organization
- **Description:** Get the users in the organization associated with the user in the token specified in the request header
- **Verb:** `GET` 
- **Endpoint:** `/api/user` 
- **Controller**: `UserController`
- **Minimum Role**: Organization Administrator

**Request Header:**

```
Content-Type: application/json
Authorization: Bearer eyJ0eXAiO...
```

**Request Input**
```
{
  email: string, optional, email to filter output by
  name: string, optional, name to filter output by,
  role: string, optional, role to filter output by (user, admin, ml-trainer)
}
```

**Response Output**

```
Content-Type: application/json
status: 200
{
  "users": [
    {
      "id": 4,
      "name": "Administrator",
      "email": "admin@admin.com",
      "role": "admin",
      "created_at": { ... },
      "updated_at": { ... },
      "organization": {
        "id": 1,
        "name": "Default Organization",
        "address": "123 Woodward Ave",
        "city": "Detroit",
        "state": "Michigan",
        "zip": 48202,
        "created_at": { ... },
        "updated_at": { ... }
      }
    },
      ...
    },
     {
      "id": 12,
      "name": "Docs",
      "email": "docs@deep.ditch",
      "role": "admin",
      "created_at": { ... },
      "updated_at": { ... },
      "organization": {
        "id": 1,
        "name": "Default Organization",
        "address": "123 Woodward Ave",
        "city": "Detroit",
        "state": "Michigan",
        "zip": 48202,
        "created_at": { ... },
        "updated_at": { ... }
      }
    }
  ]
}
```

**Error Response(s)**
- No results found
```
Content-Type: application/json 
status: 422
{
  "error": "No users found."
}
```
- No token provided or expired token provided
```
Content-Type: application/json 
status: 401
{
  "error": "Unauthenticated."
}
```

## Get Pending Invitations
- **Description:** Get the pending invitations associated with your organization
- **Verb:** `GET` 
- **Endpoint:** `/api/user/invite` 
- **Controller**: `UserController`
- **Minimum Role**: Organization Administrator

**Request Header:**

```
Content-Type: application/json
Authorization: Bearer eyJ0eXAiO...
```

**Request Input**
```
{
}
```

**Response Output**
A list of pending invitations
```
Content-Type: application/json
status: 200
{
  "pending_invitations": [
    {
      "id": 6,
      "email": "invit@ation.com",
      "created_at": { ... },
      "updated_at": { ... },
      "organization": {
        "id": 1,
        "name": "Default Organization",
        "address": "123 Woodward Ave",
        "city": "Detroit",
        "state": "Michigan",
        "zip": 48202,
        "created_at": { ... },
        "updated_at": { ... }
      }
    },
    {
	    ...
    },
    {
      "id": 9,
      "email": "me@hassanb.com",
      "created_at": { ... },
      "updated_at": { ... },
      "organization": {
        "id": 1,
        "name": "Default Organization",
        "address": "123 Woodward Ave",
        "city": "Detroit",
        "state": "Michigan",
        "zip": 48202,
        "created_at": { ... },
        "updated_at": { ... }
      }
    }
  ]
}
```

**Error Response(s)**

## Invite a User
- **Description:** Send an email invitation to an email address inviting the email addresses owner to register to the system and be joined to the organization
- **Verb:** `POST` 
- **Endpoint:** `/api/user/invite/new` 
- **Controller**: `UserController`
- **Minimum Role**: Organization Administrator

**Request Header:**

```
Content-Type: application/json
Authorization: Bearer eyJ0eXAiO...
```

**Request Input**
```
{
  email: string, required, email of user to invite
}
```

**Response Output**
A list of pending invitations including the new one
```
Content-Type: application/json
status: 200
{
  "pending_invitations": [
    {
      "id": 6,
      "email": "invit@ation.com",
      "created_at": { ... },
      "updated_at": { ... },
      "organization": {
        "id": 1,
        "name": "Default Organization",
        "address": "123 Woodward Ave",
        "city": "Detroit",
        "state": "Michigan",
        "zip": 48202,
        "created_at": { ... },
        "updated_at": { ... }
      }
    },
    {
	    ...
    },
    {
      "id": 9,
      "email": "me@hassanb.com",
      "created_at": { ... },
      "updated_at": { ... },
      "organization": {
        "id": 1,
        "name": "Default Organization",
        "address": "123 Woodward Ave",
        "city": "Detroit",
        "state": "Michigan",
        "zip": 48202,
        "created_at": { ... },
        "updated_at": { ... }
      }
    }
  ]
}
```

**Error Response(s)**
- User already invited
```
Content-Type: application/json 
status: 422
{
  "message": "The given data was invalid.",
  "errors": {
    "email": [
      "The email has already been taken."
    ]
  }
}

```
- Invalid email
```
Content-Type: application/json 
status: 422
{
  "message": "The given data was invalid.",
  "errors": {
    "email": [
      "The email must be a valid email address."
    ]
  }
}
```

## Revoke Invitation
- **Description:** Revoke an email invitation by ID
- **Verb:** `POST` 
- **Endpoint:** `/api/user/invite/revoke` 
- **Controller**: `UserController`
- **Minimum Role**: Organization Administrator

**Request Header:**

```
Content-Type: application/json
Authorization: Bearer eyJ0eXAiO...
```

**Request Input**
```
{
  invite_id: integer, required, ID of invitation to revoke
}
```

**Response Output**
The updated list of invitations with the invite_id specified  removed
```
Content-Type: application/json
status: 200
{
  "pending_invitations": [
    {
      "id": 9,
      "email": "me@hassanb.com",
      "created_at": { ... },
      "updated_at": { ... },
      "organization": {
        "id": 1,
        "name": "Default Organization",
        "address": "123 Woodward Ave",
        "city": "Detroit",
        "state": "Michigan",
        "zip": 48202,
        "created_at": { ... },
        "updated_at": { ... }
      }
    },
    {
	   ...
    },
  ]
}
```

**Error Response(s)**
- Invitation doesn't exist
```
Content-Type: application/json 
status: 404
{
  "message": "Invitation does not exist.",
}

```
- Invalid ID (wrong type, i.e. string given)
```
Content-Type: application/json 
status: 422
{
  "message": "The given data was invalid.",
  "errors": {
    "invite_id": [
      "The provided invite ID must be an integer."
    ]
  }
}
```

## Get List of Road Damages
- **Description:** Get a list of road damage instances with the specified filters. The endpoint returns damages that match all criteria. 
 **Verb:** `GET` 
- **Endpoint:** `/api/road-damage` 
- **Controller**: `RoadDamageController`
- **Minimum Role**: General User

**Request Header:**

```
Content-Type: application/json
Authorization: Bearer eyJ0eXAiO...
```

**Request Input**
```
{
  filters: {
    roadname: (string, optional),
    label: (string, optional),
    verified: (bool, optional),
    falsePositive: (bool, optional),
  }
}
```

**Response Output**
```
Content-Type: application/json
status: 200

{
  "roaddamage": [
    {
      "id": 1,
      "user_id": 4,
      "organization": {
        "id": 1,
        "name": "Default Organization",
        "address": "123 Woodward Ave",
        "city": "Detroit",
        "state": "Michigan",
        "zip": 48202,
        "created_at": { ... },
        "updated_at": { ... }
      },
      "position": {
        "latitude": 42.357233,
        "longitude": -83.066589,
        "direction": "N",
        "street_name": "Anthony Wayne (Northbound)"
      },
      "type": "D00",
      "verified": true,
      "label": "wont-fix",
      "false_positive": false,
      "image": "http://localhost/storage/roaddamage/QzYfDja0NefhoXlarBXKdsRJ8i9OvjP03cDModeI.jpeg",
      "reports": [
          {
            "id": 2,
            "user_id": 3,
            "damage_id": 1,
            "type": "D00",
            "verified": "true",
            "confidence": 0.670134,
            "latitude": 42.357231,
            "longitude": -83.066519,
            "image": "http://localhost/storage/roaddamage/QzYfDja0NefhoXlarBXKdsRJ8i9OvjP03cDModeI.jpeg",
            "created_at": { ... },
            "updated_at": { ... },
          },
          ...
      ],
      "created_at": { ... },
      "updated_at": { ... },
    },
    ...
  ]
}    
```

**Error Response(s)**
-  No road damages found 
```
Content-Type: application/json 
status: 404
{
  "message": "No road damage instances found.",
}
```
## Get Verified Damage Images
- **Description:** Returns damage images that have been verified after a specified date. A damage image is verified if its associated report has been marked verified by a user.
 **Verb:** `GET` 
- **Endpoint:** `/api/road-damage/verified-images` 
- **Controller**: `RoadDamageController`
- **Minimum Role**: Model Training Application

**Request Header:**

```
Content-Type: application/json
Authorization: Bearer eyJ0eXAiO...
```

**Request Input**
```
{ 
  after: (required, string i.e. "2018-01-01")
}
```

**Response Output**
```
Content-Type: application/json
status: 200
[
  {
    "type": "D11",
    "url": "http://localhost:8000/storage/damage_5bd4b945c10d32.01532707.jpeg"
  },
] 
```

**Error Response(s)**
-  No images after given date found 
```
Content-Type: application/json 
status: 404
{
  "message": "No images found.",
}
```
-  Invalid timestamp 
```
Content-Type: application/json 
status: 422
{
  "message": "The given data was invalid.",
  "errors": {
    "after": [
      "The provided timestamp is invalid."
    ]
  }
}
```

## Get A Road Damage
- **Description:** Returns a road damage given by ID in the URL
 **Verb:** `GET` 
- **Endpoint:** `/api/road-damage/{id} (required, integer)` 
- **Controller**: `RoadDamageController`
- **Minimum Role**: General User

**Request Header:**

```
Content-Type: application/json
Authorization: Bearer eyJ0eXAiO...
```

**Request Input**
In the URL, see Endpoint above.

**Response Output**
```
Content-Type: application/json
status: 200
{
  "id": 1,
  "user_id": 4,
  "organization": { ... },
  "position": {
    "latitude": 42.357233,
    "longitude": -83.066589,
    "direction": "N",
    "street_name": "Anthony Wayne (Northbound)"
  },
  "type": "D00",
  "verified": true,
  "label": "wont-fix",
  "false_positive": false,
  "image": "http://localhost/storage/roaddamage/QzYfDja0NefhoXlarBXKdsRJ8i9OvjP03cDModeI.jpeg",
  "reports": {
    "reports": [
      {
        "id": 2,
        "user_id": 3,
        "damage_id": 1,
        "type": "D00",
        "verified": "true",
        "confidence": 0.670134,
        "latitude": 42.357231,
        "longitude": -83.066519,
        "image": "http://localhost/storage/roaddamage/QzYfDja0NefhoXlarBXKdsRJ8i9OvjP03cDModeI.jpeg",
        "created_at": { ... },
        "updated_at": { ... },
      },
      ...
    ]
  },
  "created_at": { ... },
  "updated_at": { ... }
}
```

**Error Response(s)**
-  Road damage with provided ID does not exist 
```
Content-Type: application/json 
status: 404
{
  "message": "Road damage with provided ID does not exist",
}
```

## Report Road Damage
- **Description:** The mobile application uploads damage reports
- **Verb:** `POST` 
- **Endpoint:** `/api/road-damage/new`
- **Controller**: `RoadDamageController`
- **Minimum Role**: General User

**Request Header:**

```
Content-Type: application/json
Authorization: Bearer eyJ0eXAiO...
```

**Request Input**
```
{
  "location": {
    "latitude": 42.357276,
    "longitude": -83.066493
  },
  "direction": "NE", (required, string, One of <"N", "NE", "E", "SE", "S", "SW", "W", "NW">))
  "damages": [
    {
      "type": "D01",  (required, string, one of <'D00','D01','D10','D11','D20','D40','D43','D44'>)
      "confidence": 0.7 (required, float[0-1])
    },
    {
      "type": "D01",
      "confidence": 0.6
    },
    {
      "type": "D11",
      "confidence": 0.3
    },
    {
      "type": "D01",
      "confidence": 0.7
    }
  ],
  "image" : "/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAsICAgICAsICAsQCwkLEBMOCwsOExYS..." (an image base64_encoded, can be jpg, png, gif)
}
```

**Response Output**
```
Content-Type: application/json
status: 200
{
  "data": [
    {
      "id": 1,
      "user_id": 12,
      "position": {
        "latitude": 42.357276,
        "longitude": -83.066493,
        "direction": "NE",
        "streetname": "TODO"
      },
      "type": "D01",
      "verified": false,
      "label": "pending-repair",
      "false_positive": false,
      "image": "http://localhost/storage//storage/damage_5bd3530997b2c8.98353437.jpeg",
      "reports": [
        {
          "id": 1,
          "user_id": 12,
          "roaddamage_id": 1,
          "type": "D01",
          "verified": "unverified",
          "confidence": 0.7,
          "latitude": 42.357276,
          "longitude": -83.066493,
          "image": "http://localhost/storage//storage/damage_5bd34e35b0d795.09157709.jpeg",
          "created_at": "{...}",
          "updated_at": "{...}"
        },
        {
          "id": 2,
          "user_id": 12,
          "roaddamage_id": 1,
          "type": "D01",
          "verified": "unverified",
          "confidence": 0.6,
          "latitude": 42.357276,
          "longitude": -83.066493,
          "image": "http://localhost/storage//storage/damage_5bd34e35b0d795.09157709.jpeg",
          "created_at": "{...}",
          "updated_at": "{...}"
        },
        {
          "id": 4,
          "user_id": 12,
          "roaddamage_id": 1,
          "type": "D01",
          "verified": "unverified",
          "confidence": 0.7,
          "latitude": 42.357276,
          "longitude": -83.066493,
          "image": "http://localhost/storage//storage/damage_5bd34e35b0d795.09157709.jpeg",
          "created_at": "{...}",
          "updated_at": "{...}"
        },
        {
          "id": 6,
          "user_id": 12,
          "roaddamage_id": 1,
          "type": "D01",
          "verified": "unverified",
          "confidence": 0.7,
          "latitude": 42.35727693,
          "longitude": -83.06649312,
          "image": "http://localhost/storage//storage/damage_5bd35135a9a716.02161672.jpeg",
          "created_at": "{...}",
          "updated_at": "{...}"
        },
        {
          "id": 7,
          "user_id": 12,
          "roaddamage_id": 1,
          "type": "D01",
          "verified": "unverified",
          "confidence": 0.6,
          "latitude": 42.35727693,
          "longitude": -83.06649312,
          "image": "http://localhost/storage//storage/damage_5bd35135a9a716.02161672.jpeg",
          "created_at": "{...}",
          "updated_at": "{...}"
        },
        {
          "id": 9,
          "user_id": 12,
          "roaddamage_id": 1,
          "type": "D01",
          "verified": "unverified",
          "confidence": 0.7,
          "latitude": 42.35727693,
          "longitude": -83.06649312,
          "image": "http://localhost/storage//storage/damage_5bd35135a9a716.02161672.jpeg",
          "created_at": "{...}",
          "updated_at": "{...}"
        },
        {
          "id": 10,
          "user_id": 12,
          "roaddamage_id": 1,
          "type": "D01",
          "verified": "unverified",
          "confidence": 0.7,
          "latitude": 42.357276,
          "longitude": -83.066493,
          "image": "http://localhost/storage//storage/damage_5bd3530997b2c8.98353437.jpeg",
          "created_at": "{...}",
          "updated_at": "{...}"
        },
        {
          "id": 11,
          "user_id": 12,
          "roaddamage_id": 1,
          "type": "D01",
          "verified": "unverified",
          "confidence": 0.6,
          "latitude": 42.357276,
          "longitude": -83.066493,
          "image": "http://localhost/storage//storage/damage_5bd3530997b2c8.98353437.jpeg",
          "created_at": "{...}",
          "updated_at": "{...}"
        },
        {
          "id": 13,
          "user_id": 12,
          "roaddamage_id": 1,
          "type": "D01",
          "verified": "unverified",
          "confidence": 0.7,
          "latitude": 42.357276,
          "longitude": -83.066493,
          "image": "http://localhost/storage//storage/damage_5bd3530997b2c8.98353437.jpeg",
          "created_at": "{...}",
          "updated_at": "{...}"
        }
      ],
      "created_at": "{...}",
      "updated_at": "{...}"
    },
    {
      "id": 2,
      "user_id": 12,
      "position": {
        "latitude": 42.357276,
        "longitude": -83.066493,
        "direction": "NE",
        "streetname": "TODO"
      },
      "type": "D11",
      "verified": false,
      "label": "pending-repair",
      "false_positive": false,
      "image": "http://localhost/storage//storage/damage_5bd3530997b2c8.98353437.jpeg",
      "reports": [
        {
          "id": 3,
          "user_id": 12,
          "roaddamage_id": 2,
          "type": "D11",
          "verified": "unverified",
          "confidence": 0.3,
          "latitude": 42.357276,
          "longitude": -83.066493,
          "image": "http://localhost/storage//storage/damage_5bd34e35b0d795.09157709.jpeg",
          "created_at": "{...}",
          "updated_at": "{...}"
        },
        {
          "id": 8,
          "user_id": 12,
          "roaddamage_id": 2,
          "type": "D11",
          "verified": "unverified",
          "confidence": 0.3,
          "latitude": 42.35727693,
          "longitude": -83.06649312,
          "image": "http://localhost/storage//storage/damage_5bd35135a9a716.02161672.jpeg",
          "created_at": "{...}",
          "updated_at": "{...}"
        },
        {
          "id": 12,
          "user_id": 12,
          "roaddamage_id": 2,
          "type": "D11",
          "verified": "unverified",
          "confidence": 0.3,
          "latitude": 42.357276,
          "longitude": -83.066493,
          "image": "http://localhost/storage//storage/damage_5bd3530997b2c8.98353437.jpeg",
          "created_at": "{...}",
          "updated_at": "{...}"
        }
      ],
      "created_at": "{...}",
      "updated_at": "{...}"
    }
  ]
}
```

**Error Response(s)**
-  Invalid latitude or longitude 
```
Content-Type: application/json 
status: 422
{
  "message": "The given data was invalid.",
  "errors": {
    "latitude": [
      "The provided latitude value is invalid."
    ]
  }
}
```
- Invalid direction
```
Content-Type: application/json 
status: 422
{
  "message": "The given data was invalid.",
  "errors": {
    "direction": [
      "The provided direction is invalid."
    ]
  }
}
```
- Invalid type
```
Content-Type: application/json 
status: 422
{
  "message": "The given data was invalid.",
  "errors": {
    "type": [
      "The provided type is invalid."
    ]
  }
}
```
- Invalid image data
```
Content-Type: application/json 
status: 422
{
  "message": "The given data was invalid.",
  "errors": {
    "image": [
      "The provided image data is invalid."
    ]
  }
}
```
- Invalid confidence (not between 0-1)
```
Content-Type: application/json 
status: 422
{
  "message": "The given data was invalid.",
  "errors": {
    "confidence": [
      "The provided confidence value is invalid."
    ]
  }
}
```
## Change Verification of Road Damage Report
- **Description:** A user can verify a damage report. Marking a damage report as human verified results in the subsequent image being used for continuous training of the model. Marking a damage reports status label simply updates the current status of the road damage instance in terms of its fix status.
- **Verb:** `POST` 
- **Endpoint:** `/api/road-damage/report/{id (report ID)/edit`
- **Controller**: `RoadDamageController`
- **Minimum Role**: General User

**Request Header:**
```
Content-Type: application/json
Authorization: Bearer eyJ0eXAiO...
```

**Request Input**
```
{
  verified: (required, string <verified,unverified,false-positive>)
}
```

**Response Output**
```
Content-Type: application/json
status: 200
{
  "id": 2,
  "user_id": 3,
  "damage_id": 1,
  "type": "D00",
  "verified": "true",
  "confidence": 0.670134,
  "latitude": 42.357231,
  "longitude": -83.066519,
  "image": "http://localhost/storage/roaddamage/QzYfDja0NefhoXlarBXKdsRJ8i9OvjP03cDModeI.jpeg",
  "created_at": { ... },
  "updated_at": { ... },
}
```

**Error Response(s)**
- Road damage report doesn't exist
```
Content-Type: application/json 
status: 404
{
  "message": "Report does not exist.",
}

```
- Invalid ID (wrong type, i.e. string given)
```
Content-Type: application/json 
status: 422
{
  "message": "The given data was invalid.",
  "errors": {
    "report_id": [
      "The provided report ID must be an integer."
    ]
  }
}
```

## Change Status Label of Road Damage
- **Description:** Marking a damage reports status label simply updates the current status of the road damage instance in terms of its fix status.
- **Verb:** `POST` 
- **Endpoint:** `/api/road-damage/{id (road damage ID)/edit`
- **Controller**: `RoadDamageController`
- **Minimum Role**: General User

**Request Header:**
```
Content-Type: application/json
Authorization: Bearer eyJ0eXAiO...
```

**Request Input**
```
{
  status: (required, string <pending-repair,repairing,done,wont-do>)
}
```

**Response Output**
See [Get A Road Damage](#get-a-road-damage)

**Error Response(s)**
See [Get A Road Damage](#get-a-road-damage)

## Generate an API Token
- **Description:** An organization’s administrator will be able to generate unique and persistent API tokens. These tokens will be required for external software clients to access the API.
 **Verb:** `POST` 
- **Endpoint:** `/api/token/new`
- **Controller**: `ApiTokenController`
- **Minimum Role**: Organization Administrator

**Request Header:**

```
Content-Type: application/json
Authorization: Bearer eyJ0eXAiO...
```

**Request Input**
```
{
  name: (required, string, min 3 characters max 255 characters)
}
```

**Response Output**
```
Content-Type: application/json
status: 200
{
  token: eyJ0eXAiO...
}
```

**Error Response(s)**
-  Invalid name
```
Content-Type: application/json 
status: 422
{
  "message": "The given data was invalid.",
  "errors": {
    "name": [
      "The provided name is invalid."
    ]
  }
}
```
## Expire an API Token
- **Description:** An organization’s administrator can expire an existing API token. Once expired, the API token can no longer be used to access the API.
- **Verb:** `POST` 
- **Endpoint:** `/api/token/expire`
- **Controller**: `ApiTokenController`
- **Minimum Role**: Organization Administrator

**Request Header:**
```
Content-Type: application/json
Authorization: Bearer eyJ0eXAiO...
```

**Request Input**
```
{
  token_id: (required, integer)
}
```

**Response Output**
```
Content-Type: application/json
status: 200
{
  success: true
}
```

**Error Response(s)**

- Invalid ID (wrong type, i.e. string given)
```
Content-Type: application/json 
status: 422
{
  "message": "The given data was invalid.",
  "errors": {
    "token_id": [
      "The provided token ID must be an integer."
    ]
  }
}
```

## Get API Tokens
- **Description:** Get the list of API token IDs and names. The token itself is not provided. 
- **Verb:** `POST` 
- **Endpoint:** `/api/token`
- **Controller**: `ApiTokenController`
- **Minimum Role**: Organization Administrator

**Request Header:**
```
Content-Type: application/json
Authorization: Bearer eyJ0eXAiO...
```

**Request Input**
```
{
}
```

**Response Output**
```
Content-Type: application/json
status: 200
{
  "invites": [
    {
      "id": 1,
      "name": "MDOT Load Balancer"
    },
    {
      ...
    },
  ]
}
```

**Error Response(s)**

- No API tokens
```
Content-Type: application/json 
status: 404
{
  "message": "No API tokens found"
}
```

## Upload a New Machine Learning Model
- **Description:** Upload a machine learning model
- **Verb:** `POST` 
- **Endpoint:** `/api/machine-learning/upload-model`
- **Controller**: `MachineLearningController`
- **Minimum Role**: Model Training Application

**Request Header:**
```
Content-Type: application/json
Authorization: Bearer eyJ0eXAiO...
```

**Request Input**
NOTE: unlike other endpoints, this expects  image data and thus form-data must be passed:

**Sample curl request**

```
curl -X POST 
http://127.0.0.1:8000/api/machine-learning/upload-model 
-H 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.**' 
-H 'content-type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW' 
-H 'x-requested-with: XMLHttpRequest' 
-F model=@/Users/hassanbazzi/Downloads/RoadDamageModel.mlmodel
```

**Response Output**
```
Content-Type: application/json
status: 200
{
    "data": {
        "id": 10,
        "path": "models/ofDjt3NTB1wgvnMV9L7bOtGMiSpYN3qzlR1YrZ7y.mlmodel",
        "url": "http://127.0.0.1:8000/models/ofDjt3NTB1wgvnMV9L7bOtGMiSpYN3qzlR1YrZ7y.mlmodel",
        "created_at": {
            "date": "2018-11-11 23:47:48.000000",
            "timezone_type": 3,
            "timezone": "UTC"
        },
        "updated_at": {
            "date": "2018-11-11 23:47:48.000000",
            "timezone_type": 3,
            "timezone": "UTC"
        }
    }
}
```

**Error Response(s)**

## Get Latest Machine Learning Model
- **Description:** Get the latest machine learning model (.mlmodel file). 
- **Verb:** `GET` 
- **Endpoint:** `/api/machine-learning/latest-model`
- **Controller**: `MachineLearningController`
- **Minimum Role**: General User

**Request Header:**
```
Content-Type: application/json
Authorization: Bearer eyJ0eXAiO...
```

**Request Input**
```
{
}
```

**Response Output**
```
Content-Type: application/json
status: 200
{
    "data": {
        "id": 10,
        "path": "models/ofDjt3NTB1wgvnMV9L7bOtGMiSpYN3qzlR1YrZ7y.mlmodel",
        "url": "http://127.0.0.1:8000/models/ofDjt3NTB1wgvnMV9L7bOtGMiSpYN3qzlR1YrZ7y.mlmodel",
        "created_at": {
            "date": "2018-11-11 23:47:48.000000",
            "timezone_type": 3,
            "timezone": "UTC"
        },
        "updated_at": {
            "date": "2018-11-11 23:47:48.000000",
            "timezone_type": 3,
            "timezone": "UTC"
        }
    }
}

```
If the model file's name has changed since the previous request, this indicates that the model has been updated. Clients should store the model for reuse rather than repeatedly downloading the same model. 

**Error Response(s)**

- No model available
```
Content-Type: application/json 
status: 404
{
  "message": "No machine learning models found"
}
```