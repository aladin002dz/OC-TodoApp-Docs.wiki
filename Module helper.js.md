### Table of Contents

- window.qs
  - Parameters
- window.qsa
  - Parameters
- window.$on
  - Parameters
- window.$delegate
  - Parameters
- window.$parent
  - Parameters

### window.qs

Get element(s) by CSS selector.

### window.qsa

Get all element(s) by CSS selector.

### window.$on

addEventListener wrapper.

### window.$delegate

Attach a handler to event for all elements that match the selector, now or in the future, based on a root element.

### window.$parent

Find the element's parent with the given tag name:

```html
$parent(qs('a'), 'div');
```
