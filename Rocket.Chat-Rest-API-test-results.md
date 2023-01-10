Welcome to the Rocket.Chat_ES_David_Barrett wiki!

# curl -H "X-Auth-Token: CUb94BiL1FLMR1E-9FuWLak0oynhnWdaL_EeHGs6YfM" \
#      -H "X-User-Id: ekDRMcM5gQ3CP8cWZ" \
#      http://localhost:3000/api/v1/roles.list

# curl -H "X-Auth-Token: CUb94BiL1FLMR1E-9FuWLak0oynhnWdaL_EeHGs6YfM" \
#      -H "X-User-Id: ekDRMcM5gQ3CP8cWZ" \
#      http://localhost:3000/api/v1/channels.list

# curl -H "X-Auth-Token: CUb94BiL1FLMR1E-9FuWLak0oynhnWdaL_EeHGs6YfM" \
#      -H "X-User-Id: ekDRMcM5gQ3CP8cWZ" \
#      http://localhost:3000/api/v1/channels.info?roomId=iJ4Q8KdrzP25D3m67


curl -H "X-Auth-Token: CUb94BiL1FLMR1E-9FuWLak0oynhnWdaL_EeHGs6YfM" \
     -H "X-User-Id: ekDRMcM5gQ3CP8cWZ" \
     -H "Content-type:application/json" \
     http://localhost:3000/api/v1/users.create \
     -d '{"name": "name", "email": "email@user.tld", "password": "anypassyouwant", "username": "uniqueusername"}'
