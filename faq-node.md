## What are Node and NPM?
Essentially, Node busts JavaScript out of its traditional Front-End-only box. It gives us tools to do some really cool stuff - like run a server, access the file system and run command line scripts.

> "It's javascript outside of the browser." - Tommy Marshall

 Gulp is powered by Node.

**Check out the docs: http://nodejs.org/api/**
### What is NPM?
NPM stands for Node Package Manager. It's an online repository of node packages that can be quickly and programmatically installed from the command line, with the `npm` command line interface that comes with Node.

From the command line, in the root of your project:
```
npm install --save underscore
```
This fetches the latest version of underscore from NPM, and downloads the module into a node_modules folder at the root of your project. The `--save` flag automatically adds the package to your `dependencies` object in your `package.json` file. Alternatively, `--save-dev`, or `-D` will save the package to the `devDependencies` object. Use this for things like build tools that are used for development, but don't end up in your compiled JavaScript.

Now, in your JavaScript file:
```
var _ = require('underscore');
// Yay, now I can use underscore!
_.random(0, 9000);
```
