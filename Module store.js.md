### Table of Contents

-   [Store][1]
    -   [Parameters][2]
    -   [find][3]
        -   [Parameters][4]
        -   [Examples][5]
    -   [findAll][6]
        -   [Parameters][7]
    -   [save][8]
        -   [Parameters][9]
    -   [remove][10]
        -   [Parameters][11]
    -   [drop][12]
        -   [Parameters][13]

## Store

Creates a new client side storage object and will create an empty
collection if no collection already exists.

### Parameters

-   `name` **[string][14]** The name of our DB we want to use
-   `callback` **[function][15]** Our fake DB uses callbacks because in
    real life you probably would be making AJAX calls

### find

Finds items based on a query given as a JS object

#### Parameters

-   `query` **[object][16]** The query to match against (i.e. {foo: 'bar'})
-   `callback` **[function][15]** The callback to fire when the query has
    completed running

#### Examples

```javascript
db.find({foo: 'bar', hello: 'world'}, function (data) {
 // data will return any items that have foo: bar and
 // hello: world in their properties
});
```

### findAll

Will retrieve all data from the collection

#### Parameters

-   `callback` **[function][15]** The callback to fire upon retrieving data

### save

Will save the given data to the DB. If no item exists it will create a new
item, otherwise it'll simply update an existing item's properties

#### Parameters

-   `updateData` **[object][16]** The data to save back into the DB
-   `callback` **[function][15]** The callback to fire after saving
-   `id` **[number][17]** An optional param to enter an ID of an item to update

### remove

Will remove an item from the Store based on its ID

#### Parameters

-   `id` **[number][17]** The ID of the item you want to remove
-   `callback` **[function][15]** The callback to fire after saving

### drop

Will drop all storage and start fresh

#### Parameters

-   `callback` **[function][15]** The callback to fire after dropping the data

[1]: #store

[2]: #parameters

[3]: #find

[4]: #parameters-1

[5]: #examples

[6]: #findall

[7]: #parameters-2

[8]: #save

[9]: #parameters-3

[10]: #remove

[11]: #parameters-4

[12]: #drop

[13]: #parameters-5

[14]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String

[15]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function

[16]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object

[17]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number
