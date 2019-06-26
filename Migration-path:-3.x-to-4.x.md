# summary

* [Form](#form): deprecated

# Form

* PR: [#282 chore(TUI-364): deprecate react-jsonschema-form](https://github.com/Talend/ui/pull/2082)

`Old forms` use react-jsonSchema-form library from Mozilla. This lib is pulled and integrated in `@talend/react-forms`, even if it is not used anymore by most of the apps.

This PR deprecates the old forms and will be removed in 5.0. It can still be used partially, with extra configuration and changes in your codebase.

If you already use UIForm, everything will still work.

**Include react-jsonSchema-form again**

You need to set a variable `process.env.FORM_MOZ = true`, available during project build.  

A simpler solution would be to use `@talend/scripts-core` (and its presets) in version 1.1.0+.  
Then you can pass the variable in the npm script
```json
{
    "scripts": {
        "start": "FORM_MOZ=true talend-scripts start",
        "build": "FORM_MOZ=true talend-scripts build",
    }
}
```

**The imports have changed**

```diff
- import Form from '@talend/react-forms/lib/Form'
+ import Form from '@talend/react-forms/lib/deprecated/Form'
-import { customWidgets } from '@talend/react-forms';
+import { customWidgets } from '@talend/react-forms/lib/deprecated';
-import { renderActionIcon } from '@talend/react-forms';
+import { renderActionIcon } from '@talend/react-forms/lib/deprecated';
-import { renderActions } from '@talend/react-forms';
+import { renderActions } from '@talend/react-forms/lib/deprecated';
-import { DataPropTypes } from '@talend/react-forms';
+import { DataPropTypes } from '@talend/react-forms/lib/deprecated';
-import { ActionsPropTypes } from '@talend/react-forms';
+import { ActionsPropTypes } from '@talend/react-forms/lib/deprecated';
```

**Compatibility mode (props.uiform) is no longer available**

Before this PR you can use previous uiSpec (uiSchema as object {} notation to extends jsonschema) and ask Form component to migrate the old uiSpec to the new one using a boolean props uiform.

This feature has been removed because it has never been usable. (lots of bug founds and way to much hard to maintain)

```javascript
<Form data={{jsonSchema: {...}, uiSchema: {}} uiform />
```

If you do that you will now have an error message displayed.  
You have 2 choices :
* remove props.uiform, the old form will be rendered
* migrate your schema to the UIForm schema shape
