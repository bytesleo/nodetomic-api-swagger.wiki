### lib

Initialization of the library in:
**/src/lib/redis-jwt/index.js**

### session

When you log in correctly the information arrives here:
**/src/auth/services/session.js**

```javascript

 // Create session in redis-jwt
    const token = await r.sign(user._id.toString(), {
      ttl,
      dataSession: { headers: res.req.headers }, // save data in REDIS (Private)
      //dataToken: {}, // save data in Token (Public)
    });


```

