# isObjectEmpty

This function will return a boolean comparing if an object is empty.

For an object be considered as empty it is verified if:

* The variable is valid (not null and not undefined)
* If it has at least one parameter in the object.

```
  const { isObjectEmpty } = require('simple-object-handler');

  const myObject = {
    firstName: 'John',
    lastName: 'Doe',
  };

  //It will return true;
  if (isObjectEmpty(myObject)) {
    ...
  } else {
    ...
  }
```