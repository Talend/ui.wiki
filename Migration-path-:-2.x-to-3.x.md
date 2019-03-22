# Summary

* [UIForm](#uiform): trigger properties return
* [Form](#form): deprecated
* [CMF](#CMF): remove event from onEvent and cmf.bootstrap has no default settings url anymore

# UIForm

* PR: [#2040 feat(UIForm): trigger properties management from ComponentForm to UIForm](https://github.com/Talend/ui/pull/2040)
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

```diff
function onTrigger({ properties, errors, schema, trigger }) {
    // code that doesn't alter properties, but alter errors
    // ...

-    return Promise.resolve({ properties, errors });
+    return Promise.resolve({ errors });
}
```

# Form

* PR: [#282 chore(TUI-364): remove react-jsonschema-form dep](https://github.com/Talend/ui/pull/2082)

The form can use uischema as object from the lib [react-jsonschema-form](https://www.github.com/mozilla-services/react-jsonschema-form). This is deprecated, you should now use UIForm schema.

For compatibility we deprecate it during 3.0 it will be removed in 4.0

# CMF

* PR: [#2081 fix(cmf): remove automatic event from onEvent](https://github.com/Talend/ui/pull/2081)

Avoid to generate SyntheticEvent automatically by providing an empty object instead of nested object with potential circular dependencies.

If you need data from the event initial, implement your own handler and extract your data to build your own minimum meaningful payload

```snippet
// before
const submitButtonProps = {
	type: 'submit',
	label: 'Select that',
	onClickDispatch: { type: SUBMIT_ACTION },
};

// after
const submitButtonProps = dispatch => {
	const dispatchSubmit = e =>
		dispatch({ type: SUBMIT_ACTION, payload: { target: e.target } });
	return {
		type: 'submit',
		label: 'Select that',
		onClick: dispatchSubmit,
	};
};
```

* PR: [#2110 feat(cmf): allow bootstrap without settings](https://github.com/Talend/ui/pull/2110)

`cmf.bootstrap` doesn't have a default settingsURL value anymore. Without settingsURL, no settings will be fetched.  

To set back the previous behavior, you just need to pass the settingsURL
```javascript
// before
cmf.bootstrap({
    // attributes without settingsURL
});

// after
cmf.bootstrap({
    settingsURL: '/settings.json'
});