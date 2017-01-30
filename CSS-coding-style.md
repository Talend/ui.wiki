# CSS coding style

## Increase click area

Good practice could be to increase click area.

```css
button {
  position: relative;
}

button:after {
  position: absolute;
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;
  content: '';
}
```

In addition, it could be to use to render a table row clickable.
Let's imagine a `<table>`, with `<button>` in its first cell of each row.

```css
table {
  overflow: hidden;

  tr:hover {
    td:first-child {
      position: relative;

      button:before {
        position: absolute;
        top: 0;
        right: 0;
        bottom: 0;
        left: 0;
        content: '';
        width: 100vw;
      }
    }
  }
}
```

Ok but let's imagine we have others buttons in others cells

```css
table {
  overflow: hidden;

  tr:hover {
    td:first-child {
      position: relative;

      button:before {
        position: absolute;
        top: 0;
        right: 0;
        bottom: 0;
        left: 0;
        content: '';
        width: 100vw;
      }
    }
  }

  td.actions {
    button {
      position: relative;
      z-index: 1;
    }
  }
}
```