### Controller

Create a file with .js extension in the <a href="https://github.com/kevoj/nodetomic-api-swagger/tree/develop/src/api/controllers">/src/api/controllers</a> folder

**src/api/controllers/hello.js**

```javascript

import { result, notFound, error } from 'express-easy-helper';
import Hello from '../models/hello';

export function list(req, res) {
  return Hello.find().exec()
        .then(notFound(res))
        .then(result(res))
        .catch(error(res));
}

```

More info <a href="https://github.com/kevoj/express-easy-helper">express-easy-helper</a>