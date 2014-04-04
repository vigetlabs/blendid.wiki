Check out [their website](http://gulpjs.com)— they sum it up pretty well. It's like Grunt in a lot of ways, but is faster, and (for me at least) easier to use. Check out [the docs](https://github.com/gulpjs/gulp/tree/master/docs) to get started.

Basically, you create a `gulpfile.js` file in the root of your project, and define some tasks within it. A basic `gulpfile` might look something like this:

```
var gulp = require('gulp');

gulp.task('stylesheets', function(){ ... });
gulp.task('javascripts', function(){ ... });
gulp.task('default', ['stylesheets', 'javascripts']);
```
The `default` task defined at the bottom of the file is what gets run when you run `gulp` from the command line in your project directory. Notice that tasks can take either a function, or an array of other tasks to execute. `default` does the latter.

Now you *could* define all these tasks right in your gulpfile... but it's going to start to get kind of long. Because gulp uses node, we can `require('./other/files')`, and break this out into something a little more maintainable.

Here's what *my* `gulpfile.js` looks like:
```js
var gulp = require('./gulp')([
	'browserify',
	'compass',
	'images',
	'open',
	'watch',
	'serve'
]);

gulp.task('build', ['browserify', 'compass', 'images']);
gulp.task('default', ['build', 'watch', 'serve', 'open']);
```

### Break it down.
![](gulpfile.png)
