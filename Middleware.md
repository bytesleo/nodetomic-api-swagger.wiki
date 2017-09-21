The middleware is in: <a href="https://github.com/kevoj/nodetomic-api-swagger/blob/develop/src/auth/services/mw.js" >/src/auth/services/mw.js</a>

### Params

* **req:** request
* **authOrSecDef:** authOrSecDef
* **token:** Token from header Authorization
* **cb:** callback

### Points of interest

#### x-security-scopes

Obtain the required roles from a <a href="https://github.com/kevoj/nodetomic-api-swagger/wiki/Routers">Router</a>   

```javascript

let requiredRoles = req.swagger.operation["x-security-scopes"];
// -> ['admin','user']

```

#### Verify Token

Example of extracting token , see <a href="https://github.com/kevoj/nodetomic-api-swagger/wiki/Session">session</a>

```javascript

// decode token, this includes the dataToken
let session = await r.verify(token);

// decode token, this includes the dataToken and dataSession stored in redis
let session = await r.verify(token, true); 

```

#### Verify Roles

Role Comparison, see <a href="https://github.com/kevoj/role-calc" >role-calc</a>

```javascript

// Verify Roles
has(requiredRoles, _user.roles)

```

