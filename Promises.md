These Promises have a `state`, `isPending`, `isFulfilled`, `isRejected` and `isSettled` properties.

## DeferredPromise

A Promise that can be instantiated without any arguments and is resolved or rejected using the `.resolve()` or `.reject()` methods respectively.

```ts
const dp = new DeferredPromise<number>();

dp.then((v) => { /* ... */ });

dp.resolve(42);

dp.then((v) => { /* ... */ });
```

## ExecutablePromise

A Promise that can be instantiated without any arguments and is executed using the `.execute()` method.

```ts
const ep = new ExecutablePromise<number>();

ep.then((v) => { /* ... */ });

ep.execute((resolve, reject) => {
  resolve(42);
});

dp.then((v) => { /* ... */ });
```
