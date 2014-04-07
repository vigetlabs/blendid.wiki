Gulp is a fast and intuitive streaming build tool built on Node.js. Check out [their website](http://gulpjs.com) and [docs](https://github.com/gulpjs/gulp/tree/master/docs) to get started. If you're familiar with Grunt, it's similar, but has some advantages. Here's some of the sweet stuff you try out with this repo.

- [Compile CoffeeScript](https://github.com/greypants/gulp-starter/blob/master/package.json#L15) (with [source maps](https://github.com/greypants/gulp-starter/blob/master/gulp/tasks/browserify.js#L13)!)
- [Compile Handlebars Templates](https://github.com/greypants/gulp-starter/blob/master/package.json#L16)
- [Compile SASS with Compass](https://github.com/greypants/gulp-starter/blob/master/gulp/tasks/compass.js#L8)
- [LiveReload](https://github.com/greypants/gulp-starter/blob/master/gulp/tasks/compass.js#L17)
- [`require` non-CommonJS code, with dependencies](https://github.com/greypants/gulp-starter/blob/master/package.json#L19)
- [Set up module aliases](https://github.com/greypants/gulp-starter/blob/master/package.json#L10)
- [Run a static Node server (with logging)](https://github.com/greypants/gulp-starter/blob/master/gulp/tasks/serve.js)
- [Pop open your app in a Browser](https://github.com/greypants/gulp-starter/blob/master/gulp/tasks/open.js)
- [Report Errors through Notification Center](https://github.com/greypants/gulp-starter/blob/master/gulp/tasks/browserify.js#L14)
- [Image processing](https://github.com/greypants/gulp-starter/blob/master/gulp/tasks/images.js#L11)
