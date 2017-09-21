### Model

Create a file with .js extension in the **api/models** folder

**src/api/models/hello.js**

```javascript

import mongoose from 'mongoose';
const Schema = mongoose.Schema;

const HelloSchema = new Schema({
  greet: {
    type: String,
    required: [true, 'Greet is required.']
  },
  language: {
    type: String,
    required: [true, 'Language is required.']
  }
});

export default mongoose.model('Hello', HelloSchema);

```

More info: http://mongoosejs.com/docs/schematypes.html
