A `package.json` file contains meta data about your app or module. Most importantly, it includes the list of dependencies to install from npm when running `npm install`. If you're familiar with Ruby, it's similar to a Gemfile. Browserify also uses this file for some configuration. 
```json
{
	"devDependencies": {
		"browserify": "~3.36.0",
		"gulp": "~3.6.0"
	},
	"dependencies": {
		"backbone": "~1.1.2",
		"jquery": "~2.1.0"
	}
}
```

The docs (as they relate to releasing modules through NPM): https://docs.npmjs.com/files/package.json
