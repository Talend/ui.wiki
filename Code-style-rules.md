To add a rule please use header level 2 so we can link to it.
All rules should show or link an example.

## Prefer function over arrow function

The arrow function doesn't replace the function. They exists to make 'this' easily available and simplify one liner style declarations.

### KO

```javascript
const total = (x, y) => {
    return x + y;
};
```

### OK

```javascript
function sum(x, y) {
    return x + y;
}
```

```javascript
numbers.map((x) => x * 2);
```