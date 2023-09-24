## isNullish
```
isNullish(value: any): boolean
```

Checks if a value is [nullish](https://developer.mozilla.org/en-US/docs/Glossary/Nullish) (`null` or `undefined`).


## isNullishOrEmpty
```
isNullishOrEmpty(value: any): boolean
```

Checks if a value is [nullish](https://developer.mozilla.org/en-US/docs/Glossary/Nullish) or an empty string or array.


## isNullishOrWhitespace
```
isNullishOrWhitespace(value: any): boolean
```

Checks if a value is [nullish](https://developer.mozilla.org/en-US/docs/Glossary/Nullish) or a string that consists only of white-space characters.


## sameValueZero
```
sameValueZero(x: any, y: any): boolean
```

SameValueZero equality algorithm. SameValueZero only differs from `===` by treating `NaN` as equivalent, and only differs from `Object.is()` by treating `-0` as equivalent to `0`.


## typeOf
```
typeOf(value: any): string
```

Same as the `typeof` operator, but returns the class name if the value is an object.


## isClickOnScrollbar
```
isClickOnScrollbar(click: MouseEvent): boolean
```

Checks if a MouseEvent was triggered by clicking on a scrollbar.


## delayed
```
delayed(callback: () => void, ms: number): () => void
```

Wraps an event handler with logic that makes it execute only after `ms` milliseconds have passed since the event was last triggered.

e.g.:
```ts
window.addEventListener("resize", delayed(() => {
  // ...
}, 500))
```


## isIterable
```
isIterable(value: any): boolean
```

Checks if a value is [Iterable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol).


## isAsyncIterable
```
isAsyncIterable(value: any): boolean
```

Checks if a value is [AsyncIterable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#the_async_iterator_and_async_iterable_protocols).


## isArrayLike
```
isArrayLike(value: any): boolean
```

Checks if a value is [ArrayLike](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Indexed_collections#working_with_array-like_objects).
