### Table of Contents

-   [Template][1]
    -   [show][2]
        -   [Parameters][3]
        -   [Examples][4]
    -   [itemCounter][5]
        -   [Parameters][6]
    -   [clearCompletedButton][7]
        -   [Parameters][8]

## Template

Sets up defaults for all the Template methods such as a default template

### show

Creates an <li> HTML string and returns it for placement in your app.

NOTE: In real life you should be using a templating engine such as Mustache
or Handlebars, however, this is a vanilla JS example.

#### Parameters

-   `data` **[object][9]** The object containing keys you want to find in the
                         template to replace.

#### Examples

```javascript
view.show({
id: 1,
title: "Hello World",
completed: 0,
});
```

Returns **[string][10]** HTML String of an <li> element

### itemCounter

Displays a counter of how many to dos are left to complete

#### Parameters

-   `activeTodos` **[number][11]** The number of active todos.

Returns **[string][10]** String containing the count

### clearCompletedButton

Updates the text within the "Clear completed" button

#### Parameters

-   `completedTodos` **\[type]** The number of completed todos.

Returns **[string][10]** String containing the count

[1]: #template

[2]: #show

[3]: #parameters

[4]: #examples

[5]: #itemcounter

[6]: #parameters-1

[7]: #clearcompletedbutton

[8]: #parameters-2

[9]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object

[10]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String

[11]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number
