

# OAuth

TODO: add documentation



# Basic access authentication

While not recommended for production, basic auth can be useful for testing and development. Users are stored with their username and password in the mongo database.

Enable with basic auth using: `shock-server --basic=true`

Add admin and normal user to database:
```bash
docker exec -ti test_shock-mongo_1 bash

use ShockDB;
db.Users.insert({ username: "admin", password: "secret" , shock_admin: true }) 
db.Users.insert({ username: "user1", password: "secret" , shock_admin: false }) 
db.Users.findOne()
```

For each user create base64-encoded credentials that can be used to access Shock.
```bash
echo -n 'admin:secret' | base64
curl -H 'Authorization: YWRtaW46c2VjcmV0'  <shock-api>/node...
```






