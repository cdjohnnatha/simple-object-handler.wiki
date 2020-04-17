It will check if a variable is considered empty. To be considered empty it will be verified:

* Is not undefined;
* Is not null;
* Is not an empty string;

This is a function that is used internally in other functions such as removeEmptyFieldsFromObject;

```
  const { isParamEmpty } = require('simple-object-handler');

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