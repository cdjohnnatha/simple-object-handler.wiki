It will return a keys quantity in an object.

```
  const { countObjectKeys } = require('simple-object-handler');

  const myObject = {
    firstName: 'John',
    lastName: 'Doe',
  };

  /** The function returns 2 */
  countObjectKeys(myObject);
```