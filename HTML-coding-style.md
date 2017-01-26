# HTML coding style

## HTML at first

Keep in minds to design your HTML at first according to HTML5 semantics.  
> https://developer.mozilla.org/en-US/docs/Web/HTML/Element

UX/UI mockups must not lead the markup.  
Please, choose wisely your elements.
> http://html5doctor.com/downloads/h5d-sectioning-flowchart.pdf

## Buttons

Avoid using `input["button"]`, `input["submit"]` and `role="button"` if it's not needed. Prefer `<button>`.

## Button handlers

Avoid using `onClick` handler on others elements than clickable ones.

If you force the cursor with `style="cursor: pointer"` or if you get `eslint-plugin-jsx-a11y` warnings, you probably do something wrong!

> https://github.com/evcohen/eslint-plugin-jsx-a11y/blob/master/docs/rules/no-static-element-interactions.md

## Key-values

You should use Definition List to display keys and their values.

> https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dl

```html
<dl>
  <dt>Filename</dt>
  <dd>Lorem ipsum dolor</dd>
  <dt>Authors</dt>
  <dd>Name 1</dd>
  <dd>Name 2</dd>
</dl>
```
## Inline input

Inline editing should be within `<form>`.

> https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input

Don't miss `<label>`, `aria-label=""` or `aria-labelledBy=""` for inline inputs.