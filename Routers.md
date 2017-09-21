### Swagger (Router)

src/api/**swagger/hello.yaml**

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

src/api/**swagger/hello.yaml**

```yaml

/api/hello:
  x-swagger-router-controller: hello 
  get:
    operationId: list
    security:
      - Bearer: []
    x-security-scopes:
      - admin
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
 * **get:** REST operations (get, post, put, delete, patch)

