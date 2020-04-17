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

You can be asking yourself why to use this if you can use:

```
Object.keys(object)
```

But consider that you have a giant code or giant code in a front end where you are handling with object keys. In that case, it will be not so a pretty code, so a good reason it would be creating beautiful and clean code.