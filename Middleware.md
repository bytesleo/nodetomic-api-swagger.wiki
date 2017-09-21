The middleware is in: **/src/auth/services/mw.js**

Obtain the required roles from a router <a href="https://github.com/kevoj/nodetomic-api-swagger/wiki/Routers">View Routers</a>   

```javascript

let requiredRoles = req.swagger.operation["x-security-scopes"];

```


Example of extracting token and redis information:

```javascript

// decode token, this includes the dataToken
let session = await r.verify(token);

// decode token, this includes the dataToken and dataSession stored in redis
let session = await r.verify(token, true); 


```

More info: <a href="https://github.com/kevoj/redis-jwt">redis-jwt</a>