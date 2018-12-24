# 1.x --> 2.x

## Typeahead and Datalist

* PR: [fix(UIForm/Datalist): do not add empty value in title map](https://github.com/Talend/ui/pull/1918)

**Use case**

* you are passing an renderItemContainer props to `Typeahead` or `Datalist`
* you rely on `children` props to condition the render of extra elements

**Previous behavior**

The extra elements are rendered even if the input value is empty (`''`).

**Next behavior**

It won't render anymore if the value is empty (`''`). In this case, children is empty, so you have to replace your implementation with a simpler one : render prop passed as children.

**What to do**

```diff
-function renderItemsContainer({ children }) {
-    return (
-        <div>
-            {children}
-            {children && <button>Click</button>}
-        </div>
-    );
-}

<Typeahead
    {...props}
-    renderItemsContainer={renderItemsContainer}
>
+    (content, {searching, loading, noResult, isShown}) =>(
+        <div>
+            {content}
+            {isShown && <button>Click</button>}
+        </div>
+    )}
</Typeahead>
```

## React-bootstrap upgrade

* PR: [chore: Upgrade react-bootstrap](https://github.com/Talend/ui/pull/1890)

The library has been upgrade from 0.31.5 to 0.32.4.

**What to do**

* Upgrade `react-bootstrap` in your app (you can use `Talend/ui > version > version.js` script to align all lib versions)
* CollapsiblePanel has been adapted to a breaking change
* Check in your app if the components that you use directly from `react-bootstrap` are still ok.