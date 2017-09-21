### Session

When you log in correctly the information arrives here: **/src/auth/services/session.js**

**Example:**

```javascript

// Create session in redis-jwt
 const token = await r.sign("507f191e810c19729de860ea", { // id user
   ttl: '15 minutes',// examples: 50 seconds, 10 minutes, 5 hours, 3 days
   dataSession: { obj }, // save data in REDIS (Private)
   dataToken: { obj }, // save data in Token (Public)
});

// The generated token will be returned for the client to store in localstorage or cookies

```
More info: <a href="https://github.com/kevoj/redis-jwt">redis-jwt</a>

