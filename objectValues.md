# objectValues

It will return an array with all parameters values.

```
  const { objectValues } = require('simple-object-handler');

  const myObject = {
    firstName: 'John',
    lastName: 'Doe',
  };

  /**
  * the function returns ['John', 'Doe'];
  */
  objectValues(myObject);
```