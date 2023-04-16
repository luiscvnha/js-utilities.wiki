## isNullish

Checks if a value is [nullish](https://developer.mozilla.org/en-US/docs/Glossary/Nullish) (`null` or `undefined`).

## isNullishOrEmpty

Checks if a value is [nullish](https://developer.mozilla.org/en-US/docs/Glossary/Nullish) or an empty string or array.

## isNullishOrWhitespace

Checks if a value is [nullish](https://developer.mozilla.org/en-US/docs/Glossary/Nullish) or a string that consists only of white-space characters.

## typeOf

Same as the `typeof` operator, but returns the class name if the value is an object.

## isClickOnScrollbar

Checks if a MouseEvent was triggered by clicking on a scrollbar.

## delayed

```ts
window.addEventListener("resize", delayed(() => {
  // ...
}, 500))
```
