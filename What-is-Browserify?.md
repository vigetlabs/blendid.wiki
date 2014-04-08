> "Browserify lets you require('modules') in the browser by bundling up all of your dependencies."

>\- *[Browserify.org](http://browserify.org/)*


[Browserify](browserify.org) (in the simplest use case) looks at a single JavaScript file, and follows the `require` dependency tree, and bundles them into a new file. It does this using the Common JS `require` pattern, just like Node, and enables you to `require` packages installed via NPM! You can use Browserify on the command line, or use its API in Node (using Gulp in this case).

#### Basic API example with Gulp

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

**gulpfile.js**
```js
var browserify = require('browserify');
var gulp = require('gulp');
var source = require('vinyl-source-stream');

gulp.task('browserify', function() {
	return browserify('./src/javascript/app.js').bundle()
		// vinyl-source-stream makes the bundle compatible with gulp
		.pipe(source('bundle.js')) // Desired filename
		// Output the file
		.pipe(gulp.dest('./build/'));
});
```
Running `app.js` through `browserify()` would:

1. See that `app.js` requires `hideElement.js`
2. See that `hideElement.js` requires a module called `jquery`
3. Bundle together jQuery, hideElement.js, and app.js into one file.
