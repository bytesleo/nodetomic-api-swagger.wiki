### Socket

Create a file with .js extension in the <a href="https://github.com/kevoj/nodetomic-api-swagger/tree/develop/src/api/sockets">/src/api/sockets</a> folder

**src/api/sockets/hello.js**

```javascript

export let socket = null;
export let io = null;

// Constructor
export default (_socket, _io) => {
    socket = _socket;
    io = _io;
    on();
}

// Here should be all events 'on'
export function on() {
  // Listen 'example'
    socket.on('example', function (data) {
  // Emit to cool
      emit('cool', data);
    });
}

// Emit events
export function emit(event, data) {
    io.emit(event, data);
}

```

### Controller + Socket

**src/api/controllers/hello.js**

```javascript

import { result } from 'express-easy-helper';
import { emit } from '../sockets/hello';

export function test(req, res) {

  emit('hello','world');
  return result(res, 'Socket emitted!');

}

```

More info https://socket.io/docs