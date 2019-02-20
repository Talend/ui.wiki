# Summary

* [UIForm](#uiform): trigger properties return

# UIForm

* PR: []()
The form triggers return can return properties (form data).

In 2.x,
- it can be an object or a modifier function
- the object overrides the form properties **only in ComponentForm**, not UIForm
- the modifier is applied in UIForm

In 3.x, we manage the trigger properties return only in UIForm.
- if properties is an object, it overrides the UIForm data
- if properties is a function, it apply that function on the UIForm data
- the trigger properties return is no longer managed by ComponentForm

**What is the impact on your code ?**

It impacts your code only if you use UIForm directly (not ComponentForm), and perform triggers.  
Your trigger should returns only what needs to be changed (properties, errors, ...). It was a mistake from the beginning to always return the properties it receives, but they were not handled at the time.
If you don't need to update something in the form, don't return it.

```javascript
function onTrigger({ properties, errors, schema, trigger }) {
    // code that don't alter properties, but alter errors
    // ...

-    return Promise.resolve({ properties, errors });
+    return Promise.resolve({ errors });
}
```