Welcome to the Rocket.Chat_ES_David_Barrett wiki!

List Roles:
curl -H "X-Auth-Token: CUb94BiL1FLMR1E-9FuWLak0oynhnWdaL_EeHGs6YfM" -H "X-User-Id: ekDRMcM5gQ3CP8cWZ" http://localhost:3000/api/v1/roles.list

{
  "roles": [
    {
      "_id": "admin",
      "scope": "Users",
      "description": "Admin",
      "mandatory2fa": false,
      "name": "admin",
      "protected": true
    },
    {
      "_id": "moderator",
      "scope": "Subscriptions",
      "description": "Moderator",
      "mandatory2fa": false,
      "name": "moderator",
      "protected": true
    },
    {
      "_id": "leader",
      "scope": "Subscriptions",
      "description": "Leader",
      "mandatory2fa": false,
      "name": "leader",
      "protected": true
    },
    {
      "_id": "owner",
      "scope": "Subscriptions",
      "description": "Owner",
      "mandatory2fa": false,
      "name": "owner",
      "protected": true
    },
    {
      "_id": "user",
      "scope": "Users",
      "description": "",
      "mandatory2fa": false,
      "name": "user",
      "protected": true
    },
    {
      "_id": "bot",
      "scope": "Users",
      "description": "",
      "mandatory2fa": false,
      "name": "bot",
      "protected": true
    },
    {
      "_id": "app",
      "scope": "Users",
      "description": "",
      "mandatory2fa": false,
      "name": "app",
      "protected": true
    },
    {
      "_id": "guest",
      "scope": "Users",
      "description": "",
      "mandatory2fa": false,
      "name": "guest",
      "protected": true
    },
    {
      "_id": "anonymous",
      "scope": "Users",
      "description": "",
      "mandatory2fa": false,
      "name": "anonymous",
      "protected": true
    },
    {
      "_id": "livechat-agent",
      "scope": "Users",
      "description": "Livechat Agent",
      "mandatory2fa": false,
      "name": "livechat-agent",
      "protected": true
    },
    {
      "_id": "livechat-manager",
      "scope": "Users",
      "description": "Livechat Manager",
      "mandatory2fa": false,
      "name": "livechat-manager",
      "protected": true
    },
    {
      "_id": "63b9f25a0360b1d12ee99114",
      "name": "test_role",
      "scope": "Users",
      "description": "test role",
      "protected": false,
      "mandatory2fa": false
    }
  ],
  "success": true
                                                              
-------------------------------------------------------------------------------

List Channels:

curl -H "X-Auth-Token: CUb94BiL1FLMR1E-9FuWLak0oynhnWdaL_EeHGs6YfM" -H "X-User-Id: ekDRMcM5gQ3CP8cWZ" http://localhost:3000/api/v1/channels.list

{
  "channels": [
    {
      "_id": "GENERAL",
      "ts": "2022-12-31T21:24:14.042Z",
      "t": "c",
      "name": "general",
      "usernames": [],
      "msgs": 4,
      "usersCount": 4,
      "default": true,
      "_updatedAt": "2023-01-10T21:25:40.283Z"
    },
    {
      "_id": "iJ4Q8KdrzP25D3m67",
      "fname": "hr",
      "customFields": {},
      "description": "Human Resources room",
      "broadcast": false,
      "encrypted": false,
      "federated": false,
      "name": "hr",
      "t": "c",
      "msgs": 0,
      "usersCount": 2,
      "u": {
        "_id": "ekDRMcM5gQ3CP8cWZ",
        "username": "dbb"
      },
      "ts": "2023-01-07T22:24:47.610Z",
      "ro": false,
      "default": false,
      "sysMes": true,
      "_updatedAt": "2023-01-07T22:24:47.642Z"
    }
  ],
  "count": 2,
  "offset": 0,
  "total": 2,
  "success": true
}

------------------------------------------------------------------

Channel Information:

curl -H "X-Auth-Token: CUb94BiL1FLMR1E-9FuWLak0oynhnWdaL_EeHGs6YfM" -H "X-User-Id: ekDRMcM5gQ3CP8cWZ" http://localhost:3000/api/v1/channels.info?roomId=iJ4Q8KdrzP25D3m67

{
  "channel": {
    "_id": "iJ4Q8KdrzP25D3m67",
    "fname": "hr",
    "customFields": {},
    "description": "Human Resources room",
    "broadcast": false,
    "encrypted": false,
    "federated": false,
    "name": "hr",
    "t": "c",
    "msgs": 0,
    "usersCount": 2,
    "u": {
      "_id": "ekDRMcM5gQ3CP8cWZ",
      "username": "dbb"
    },
    "ts": "2023-01-07T22:24:47.610Z",
    "ro": false,
    "default": false,
    "sysMes": true,
    "_updatedAt": "2023-01-07T22:24:47.642Z"
  },
  "success": true
}

-----------------------------------------------------------

Create New User:

curl -H "X-Auth-Token: CUb94BiL1FLMR1E-9FuWLak0oynhnWdaL_EeHGs6YfM" -H "X-User-Id: ekDRMcM5gQ3CP8cWZ" -H "Content-type:application/json" http://localhost:3000/api/v1/users.create -d '{"name": "Joe Sample", "email": "joe@yahoo.com", "password": "mypassword", "username": "jsample"}'

{
  "user": {
    "_id": "GDDCvENQxAH7BEajS",
    "createdAt": "2023-01-10T21:53:20.998Z",
    "username": "jsample",
    "emails": [
      {
        "address": "joe@yahoo.com",
        "verified": false
      }
    ],
    "type": "user",
    "status": "offline",
    "active": true,
    "_updatedAt": "2023-01-10T21:53:21.088Z",
    "__rooms": [
      "GENERAL"
    ],
    "roles": [
      "user"
    ],
    "name": "Joe Sample",
    "settings": {}
  },
  "success": true
}

------------------------------------------------
