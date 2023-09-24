These Promises have a `state`, `isPending`, `isFulfilled`, `isRejected` and `isSettled` properties.

## DeferredXPromise

A Promise that can be instantiated without any arguments and is resolved or rejected using the `.resolve()` or `.reject()` methods respectively.

```ts
const dp = new DeferredXPromise<number>();

// ...

dp.then((v) => { /* ... */ });

// ...

dp.resolve(42);

// ...

dp.then((v) => { /* ... */ });
```

## ExecutableXPromise

A Promise that can be instantiated without any arguments and is executed using the `.execute()` method.

```ts
const ep = new ExecutableXPromise<number>();

// ...

ep.then((v) => { /* ... */ });

// ...

ep.execute((resolve, reject) => {
  // ...
  resolve(42);
});

// ...

dp.then((v) => { /* ... */ });
```
