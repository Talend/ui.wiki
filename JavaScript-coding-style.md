# JavaScript coding style

* [Naming](#naming)
* [Function declaration](#function-declaration)
* [Object creation](#object-creation)
* [Ternary](#ternary-operation)

There are two way to check your coding style and have your contribution merged.
* ESLINT your code change shouldn't add any new warning/error
* Peers reviews

## Naming

### Variables

In general, a variable name should indicate in a clear and short word (or group of words) what it contains. This implies to be readable and understandable in correct english the data without necessarily reading all the code.  

**Bad**
```javascript
// this is not explicit enough. Code below using d var won't be that understandable.
const d = [dataset1, dataset2];
```

**Good**
```javascript
const datasets = [dataset1, dataset2];
```

You will have cases where you need to have multiple variables containing the same type of elements. Depending on the case, add a qualifier or a context to the main word.

**Bad**
```javascript
// this is not good english
const datasetsFiltered = [dataset3, dataset6];

// this one neither, the main word is the context
const datasetsMyPicker = [dataset3, dataset6];
```

**Good**
```javascript
// this is english readable
const filteredDatasets = [dataset3, dataset6];

// the main word is datasets with a context before
const myPickerDatasets = [dataset3, dataset6];
```

### Functions

In general, the function should indicate what it does. It should be short if possible, beginning with a non-conjugated verb and followed by a qualifying phrase or word.  

**Bad**
```javascript
// this is not precise enough, we don't need to look at the implementation to know how it is filtered/transformed
function filter(datasets) {}
function transform(datasets) {}

// the verb is conjugated which doesn't indicate an action
function filteredByName(datasets) {}
```

**Good**
```javascript
function filterByName(datasets) {}
function setModificationDate(datasets) {}
```

But the wording can vary depending on the usage.

### Callback functions

Component or function callbacks must begin with `on` followed by the non-conjugated verb.

**Bad**
```javascript
<MyComponent submit={() => {}} />
```

**Good**
```javascript
<MyComponent onSubmit={() => {}} />
```

### Predicate functions

The goal of the predicate naming is to make the usage code more english readable.

**Bad**
```javascript
const checkDatasetIsDraft = dataset => {}

// this is bad because the usage is not readable
if (checkDatasetIsDraft(dataset)) {}

const filteredDatasets = datasets.filter(checkDatasetIsDraft);
```

**Good**
```javascript
const isDraft = dataset => {}

// those are readable
if (isDraft(dataset)) {}

const filteredDatasets = datasets.filter(isDraft);
```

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
