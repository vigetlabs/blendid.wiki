## Using Browserify with Gulp'

### Using Gulp with Browserify
- Transforms
	- CoffeeScript
	- HandleBars
	- Browserify-shim
- Aliases
- Shims: Requiring non-commonjs code
- LiveReload
- Compass
- Static Server
- Notifications
- Processing Files

### Transforms
```
var coffeeView = require('./view.coffee')
var handlebarsTemplate = require('/template.hbs')
var jqueryPlugin = require('./vendor/plugin.js')
```
Browserify transforms allow you to preprocess various file types before bundling the file, allowing you to treat things like CoffeeScript and Handlebars Templates like native JS. There are [tons of them](https://github.com/substack/node-browserify/wiki/list-of-transforms), and it's pretty easy to write your own. So cool!
