The middleware is in: **/src/auth/services/mw.js**

**Params:**
* **req:** request
* **authOrSecDef:** authOrSecDef
* **token:** Token from header Authorization
* **cb:** callback

### Points of interest

**x-security-scopes**:

Obtain the required roles from a <a href="https://github.com/kevoj/nodetomic-api-swagger/wiki/Routers">Router</a>   

```javascript

let requiredRoles = req.swagger.operation["x-security-scopes"];
// -> ['admin','user']

```

**verify**:

Example of extracting token and redis information:

```javascript

// decode token, this includes the dataToken
let session = await r.verify(token);

// decode token, this includes the dataToken and dataSession stored in redis
let session = await r.verify(token, true); 


```

More info: <a href="https://github.com/kevoj/redis-jwt">redis-jwt</a>