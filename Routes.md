## GET, parsing the response and loading the page

The files in `/views/` are HTML documents in which it is written how the page should be formatted and displayed.
`<% = name%>` are nested codes; they are like the `%d` of C. The values ​​they have to take are taken from a GET (in the `routes.js` file) and are placed there by the `document.js` file.

### Example routes.js
`routes.js` works like a MUX

```javascript
 app.get ("/ document", (req, res) => {
    document.send_page (req, res, [couch], ...); // send_page is mapped to document
});
```


## Example document.js
`document.js` must contain:

operations on data (`GET`, `POST`, stuff with the Database ...)
rendering of the updated page

```javascript
const document = function (req, res, [couch], ...) {
        var x = ... // variable x
var y = ... // variable y
// x is also a variable which is in the HTML document (.ejs)

// operations with x and y

res.render ('document.ejs', {x: x, y: y, ...}); // I render the changes made in the 'document.ejs' page, loading the mapped changes with 'x: x', 'y: y', etc etc
}

module.exports.send_page = document; // export the 'document' function as send_page -> calling send_page will call do
```
