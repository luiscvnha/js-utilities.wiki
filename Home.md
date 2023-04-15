# Promises

1. DeferredPromise

  A Promise that can be instantiated without any arguments.
  Is resolved or rejected using the `.resolve()` or `.reject()` methods respectively.
  Has the `state`, `isFulfilled`, `isRejected` and `isSettled` properties.

  ```ts
  const dp = new DeferredPromise<number>();

  dp.then((v) => { /* ... */ });

  dp.resolve(42);

  dp.then((v) => { /* ... */ });
  ```

2. ExecutablePromise

  A Promise that can be instantiated without any arguments.
  Is executed using the `.execute()` method.
  Has the `state`, `isFulfilled`, `isRejected` and `isSettled` properties.

  ```ts
  const ep = new ExecutablePromise<number>();

  ep.then((v) => { /* ... */ });

  ep.execute((resolve, reject) => {
    resolve(42);
  });

  dp.then((v) => { /* ... */ });
  ```

# Helpers
1. isNullish

  Checks if a value is [nullish](https://developer.mozilla.org/en-US/docs/Glossary/Nullish) (`null` or `undefined`).

2. isNullishOrEmpty

  Checks if a value is [nullish](https://developer.mozilla.org/en-US/docs/Glossary/Nullish) or an empty string or array.

3. isNullishOrWhitespace

  Checks if a value is [nullish](https://developer.mozilla.org/en-US/docs/Glossary/Nullish) or a string that consists only of white-space characters

4. typeOf

  Same as the `typeof` operator, but returns the class name if the value is an object.
