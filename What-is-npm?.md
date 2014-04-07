NPM stands for Node Package Manager. It's an online repository of node packages that can be quickly and programmatically installed from the command line, with the `npm` command line interface that comes with Node.

#### Example:
From the command line, in the root of your project:
```
npm install --save underscore
```
This fetches the latest version of underscore from NPM, and downloads the module into a `node_modules` folder at the root of your project. The `--save` flag automatically adds the package to your `dependencies` object in your [`package.json`](https://github.com/greypants/gulp-starter/wiki/What-is-package.json%3F) file. Alternatively, `--save-dev`, or `-D` will save the package to the `devDependencies` object. Use this for things like build tools that are used for development, but don't end up in your compiled JavaScript.

In your js file:
```
var _ = require('underscore');
// Yay, now I can use underscore!
_.random(0, 9000);
```

Every module saved to your `node_modules` folder is `require`-able in your JavaScript modules via Node or Browserify. 