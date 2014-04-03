## What is Browserify?
Browserify (in the simplest use case) looks at a single JavaScript file, and follows the `require` dependency tree, and bundles them into a new file. It does this using the Common JS `require` pattern, just like Node. In fact, this lets you use node packages in the browser!

> "Browserify lets you require('modules') in the browser by bundling up all of your dependencies."

>\- *[Browserify.org](http://browserify.org/)*

Here is a contrived example:

**app.js**
```js
var hideElement = require('./hideElement');

hideElement('#some-id');
```

**hideElement.js**
```js
var $ = require('jquery');
module.exports = function(selector) {
	return $(selector).hide();
};
```
Running app.js through browserify would:
1. See that `app.js` requires `hideElement.js`
2. See that `hideElement.js` requires a module called `jquery`
3. Bundle together jQuery, hideElement.js, and app.js
