It will check if a variable is an object. It will be checked if:

* Is a valid variable;
* The variable type of is an object;
* It will check if is not an Array because it would be considered as an object in JavaScript;

```
  const { isObject } = require('simple-object-handler');

  const myObject = {};
  const myArr = [];
  const myString = '';

  /** The function returns true */
  isObject(myObject);

  /** The function returns false */
  isObject(myArr);

  /** The function returns false */
  isObject(myString);
```