### Lib

Initialization of the library in:
**/src/lib/redis-jwt/index.js**

### Session

When you log in correctly the information arrives here: **/src/auth/services/session.js**

### Custom data in redis and the token

```javascript

// Create session in redis-jwt
 const token = await r.sign(user._id.toString(), {
 ttl,
 dataSession: { obj }, // save data in REDIS (Private)
 dataToken: { obj }, // save data in Token (Public)
});

```
More info: <a href="https://github.com/kevoj/redis-jwt">redis-jwt</a>

