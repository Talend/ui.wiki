# HTML coding style

## HTML at first

UX/UI mockups must not lead the markup.

HTML should be done at first.

## Buttons

Avoid using `input["button"]`, `input["submit"]` and `role="button"` if it's not needed. Prefer `<button>`.

Avoid using `onClick` handler on others elements than clickable ones.

> https://github.com/evcohen/eslint-plugin-jsx-a11y/blob/master/docs/rules/no-static-element-interactions.md

## Key Values

You should use Definition List to display keys and their values.

```html
<dl>
  <dt>Filename</dt>
  <dd>Lorem ipsum dolor</dd>
  <dt>Authors</dt>
  <dd>Name 1</dd>
  <dd>Name 2</dd>
</dl>
```

## 