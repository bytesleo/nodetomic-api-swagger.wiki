### Swagger (Router)
Create a file with .yaml extension in the <a href="https://github.com/kevoj/nodetomic-api-swagger/tree/develop/src/api/swagger">/src/api/swagger</a> folder

**src/api/swagger/hello.yaml**
```yaml

/api/hello:
  x-swagger-router-controller: hello 
  get:
    operationId: list
    tags:
      - Hello
    summary: Get list Hello's
    description: Returns all hello
    responses:
      200:
        description: Success
      404:
        description: Not found
      500:
        description: Error

```

### Swagger (Router + middleware)
Create a file with .yaml extension in the <a href="https://github.com/kevoj/nodetomic-api-swagger/tree/develop/src/api/swagger">/src/api/swagger</a> folder

**src/api/swagger/hello.yaml**
```yaml

/api/hello:
  x-swagger-router-controller: hello 
  get:
    operationId: list
    security:
      - Bearer: []
    x-security-scopes:
      - admin
      - other
    tags:
      - Hello
    summary: Get list Hello's
    description: Returns all hello
    responses:
      200:
        description: Success
      404:
        description: Not found
      500:
        description: Error

```

#### Options

* **/api/hello:** url example http://localhost:3000/api/hello
* **x-swagger-router-controller:** <a href="https://github.com/kevoj/nodetomic-api-swagger/wiki/Controllers">controller name</a> in src/api/controllers/**hello.js**
* **get:** REST operations (get, post, put, delete, patch)
* **operationId** name method from src/api/controllers/**hello.js**
* **security:** middleware
* **x-security-scopes:** roles required
* **tags:** tag for docs to swaggger
* **summary:** summary for docs to swagger
* **description:** description for docs to swagger
* **responses** states of possible responses
