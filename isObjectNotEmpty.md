# isObjectNotEmpty

It the opposite of isObjectEmpty and it will return a boolean, comparing if the object is not empty; 

```
  const { isObjectNotEmpty } = require('simple-object-handler');

  const myObject = {
    firstName: 'John',
    lastName: 'Doe',
  };

  // Returns false;
  if (isObjectNotEmpty(myObject) === false) {
    ...
  }
```