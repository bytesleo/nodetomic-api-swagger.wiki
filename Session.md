When you log in correctly the information arrives here: <a href="https://github.com/kevoj/nodetomic-api-swagger/blob/develop/src/auth/services/session.js" >/src/auth/services/session.js</a>

### Params

* **err:** errors
* **user:** user from data base
* **res:** response

### Points of interest

#### Calculate ttl by user roles

```javascript

let ttl = calc(time(config.roles, user.roles), 'max');

```

More info: <a href="https://github.com/kevoj/role-calc">role-calc</a>

#### Create session in redis-jwt

```javascript

 const token = await r.sign(user._id.toString(), { // id user
   ttl: '15 minutes',// examples: 50 seconds, 10 minutes, 5 hours, 3 days
   dataSession: { obj }, // save data in REDIS (Private)
   dataToken: { obj }, // save data in Token (Public)
});

```
More info: <a href="https://github.com/kevoj/redis-jwt">redis-jwt</a>

### Note
* The generated token will be returned for the client to store in localstorage or cookies
* The token will be sent in the "Authorization" header on each request from client, to see how to extract it and validate, see <a href="https://github.com/kevoj/nodetomic-api-swagger/wiki/Middleware" >Middleware</a>


