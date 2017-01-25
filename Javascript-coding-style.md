# Javascript coding style

There are two way to check your coding style and have your contribution merged.
1st ESLINT your code change shouldn't add any new warning/error when run
2nd peers reviews

## Function declaration

### Avoid inner function creation
When the content of the function is complex, they are hidden and can't be extracted to be tested.

### Avoid lambda
When the content of the lambda is complex, because if an error happen inside the function name will not appear on the error stacktrace.

### Avoid inner function creation
Avoid inner function creation inside another function and having it called, try to have your function created as close as possible as the Global Execution Context its really faster. (https://jsfiddle.net/cateland/vdekrwrL/)

### write pure function
Avoid as much as possible unpure function, its harder to test, and less predictible in its computation result.

## Object creation
For most object creation try avoiding the use of a constructor, object literral are a lot faster.
(https://jsfiddle.net/cateland/mdp7krLz/8/)

## ternary operation
Avoid using ternary expression if it need to fit on more than one line. Its about code readability.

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