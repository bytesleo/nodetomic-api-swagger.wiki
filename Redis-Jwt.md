### Lib

Initialization of the library in:
**/src/lib/redis-jwt/index.js**

### Session

When you log in correctly the information arrives here: **/src/auth/services/session.js**

### Custom data in redis and the token

```javascript

// Create session in redis-jwt
 const token = await r.sign("507f191e810c19729de860ea", {
   ttl: '15 minutes',// examples: 50 seconds, 10 minutes, 5 hours, 3 days, 1 year ...
   dataSession: { obj }, // save data in REDIS (Private)
   dataToken: { obj }, // save data in Token (Public)
});

```
More info: <a href="https://github.com/kevoj/redis-jwt">redis-jwt</a>

