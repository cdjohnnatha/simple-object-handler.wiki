This function is used to clean all null, undefined, empty array, empty objects inside an object and it runs recursively.

A real scenario:

Consider that you want to log the objects from sequelize for example, or for some piece of code but you don't want to consider the empty variables in a log.

```

let complexObject = {
  _firstName: 'great',
  _lastName: null,
  parents: [
    {
      _firstName: 'firstPerson',
      _lastName: undefined,
      _address: undefined
    },
    {
      _firstName: 'firstPerson',
      _lastName: undefined,
      _address: undefined
    },
  ],
  house: {
    _elementTest: {
      _elementDeep: {
        _secondDeeper: null,
      },
    },
  },
  test: {
    _elementTest: {
      _elementDeep: {
        _secondDeeper: null,
      },
      shouldKeep: 'keep',
    },
  },
};

complexObject = removeEmptyFieldsFromObject(complexObject);

/**
*
* The result it will be:
* {
*   _firstName: 'great',
*   parents: [ { _firstName: 'firstPerson' }, { _firstName: 'firstPerson' } ],
*   test: { _elementTest: { shouldKeep: 'keep' } }
* }
*/
console.log(complexObject);
```