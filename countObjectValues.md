It will return a params value quantity in an object.

```
  const { countObjectValues } = require('simple-object-handler');

  const myObject = {
    firstName: 'John',
    lastName: 'Doe',
  };

  /** The function returns 2 */
  countObjectValues(myObject);
```