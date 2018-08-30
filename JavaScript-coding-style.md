# JavaScript coding style

There are two way to check your coding style and have your contribution merged.
* ESLINT your code change shouldn't add any new warning/error
* Peers reviews

## Function declaration

### Inner function
**Rule**
Avoid inner function creation, i.e. a function inside another function and having it called. Try to have your function created as close as possible to the Global Execution Context. 

**Why**
* Performance (https://jsfiddle.net/cateland/vdekrwrL/)
* For complex functions, they are hidden and can't be extracted to be tested.

### Lambda aka Arrow function

**Rule**
Avoid lambda when
* it is complex
* it is affected to a variable and used in several places

**Why**
* It doesn't increase readability
* If an error happen inside, the function name will not appear on the error stacktrace.

KO

```javascript
const total = (x, y) => {
    return x + y;
};
```

OK

```javascript
function sum(x, y) {
    return x + y;
}
```

```javascript
numbers.map((x) => x * 2);
```

### Pure function

**Rule**
Avoid as much as possible non-pure function.

**Why**
It's harder to test, and less predictable in it's computation result.

## Object creation

**Rule**
For most object creation try avoiding the use of a constructor. Use object literal instead.

**Why**
Performance (https://jsfiddle.net/cateland/mdp7krLz/8/)

## Ternary operation

**Rule**
Avoid using ternary expression if it needs to fit on more than one line

**Why**
Ternary is less human readable than if statement. When too long, it becomes really hard to read.

KO
```javascript
const reduction = isInDatabase() || isCustomerBirthday() && hasMoreThan18() ? getAdultReduction() * 5 : getBaseReduction();
```

OK
```javascript
const reduction = isNewCustomer() ? 10 : 0;
```
