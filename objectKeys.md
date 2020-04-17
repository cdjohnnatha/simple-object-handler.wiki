# objectKeys

It will return an array with all params key name as a string.

```
  const { objectKeys } = require('simple-object-handler');

  const myObject = {
    firstName: 'John',
    lastName: 'Doe',
  };

  /**
  * the function returns ['firstName', 'lastName'];
  */
  objectKeys(myObject);
```