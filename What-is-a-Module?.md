Confused about this `module.exports = ...` business? This is an implementation of the Common JS modules spec. If you're familiar with RequireJS, which is an implementation of the AMD module spec, it's the same idea— just a different (I think nicer) syntax. Modules are a way to organize your code into separate files that export a chunk of code that other files can `require`. This can be anything—a function, a string, array, etc.

##### AMD / RequireJS Modules (for reference only)
```js
require([
	'./thing1',
	'./thing2',
	'./thing3'
], function(thing1, thing2, thing3) {
	// Tell the module what to return/export
	return function() {
		console.log(thing1, thing2, thing3);
	};
});
```

##### Common JS / Node, Browserify Modules (what we're talking about)
```js
var thing1 = require('./thing1');
var thing2 = require('./thing2');
var thing3 = require('./thing3');

// Tell the module what to return/export
module.exports = function() {
	console.log(thing1, thing2, thing3);
};
```
This works too:
```js
module.exports = function() {
	console.log(require('./thing1'), require('./thing2'), require('./thing3'))
};
```

The first time you `require('someModule')`, that instance gets cached, and each future `require('someModule')` will refer to that original instance. That way, no matter how many different files `require('someModule')`, it will only be included once in your combined js.

If you're referencing a module installed to your `node_modules` folder, you can reference the name directly.
```js
var Backbone = require('backbone');
```
If you want to require a regular file in your tree, use a relative path, starting with `./`.
```js
var BaseView = require('./views/base');
```

By default, you can omit `.js`, `.node`, and `.json` extensions. If you're using Browserify, you can use the `extensions` option to add to this list. I recommend looking through the [Node Module Documentation](http://nodejs.org/api/modules.html) to understand the different way requires can be resolved. Also check out [globals](http://nodejs.org/api/globals.html).
