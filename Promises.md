These Promises have 
Has the `state`, `isFulfilled`, `isRejected` and `isSettled` properties.
## DeferredPromise

A Promise that can be instantiated without any arguments.
Is resolved or rejected using the `.resolve()` or `.reject()` methods respectively.


```ts
const dp = new DeferredPromise<number>();

dp.then((v) => { /* ... */ });

dp.resolve(42);

dp.then((v) => { /* ... */ });
```

## ExecutablePromise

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
