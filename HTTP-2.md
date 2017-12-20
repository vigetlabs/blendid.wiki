If you would like to take advantage of [HTTP/2 multiplexing](https://stackoverflow.com/a/36519379/2031343) for your stylesheets and scripts, this is the task for you! This task sets up limited global CSS file that goes on every page with universal styles, such as header, footer, buttons, typography, etc, while parsing out individual components that have access to the overall project configuration styles (variables, functions, mixins, etc) to be loaded only with their respective HTML template.

Javascript will function similarly, only importing the necessary scripts on a per-module basis.

#### To Use HTTP/2 Upgrade
After running line 3 ( `yarn run blendid -- init` ) run:

```bash
yarn run blendid -- http2-upgrade
```

Note that you must have your server set to HTTP/2 otherwise you will be sending unnecessary requests to your HTTP/1.1 server, slowing it down.

Also note that this upgrade only works with the standard default init task. It may work with the Drupal and Craft init tasks, but will definitely break if used with the Rails init task. *If not paired with the default init task, use at your own risk!*

For more information:
- [HTTP/2 README](https://github.com/vigetlabs/blendid/blob/master/extras/http2/src/stylesheets/components/README.md)
- [the benefits of HTTP/2](https://www.viget.com/articles/getting-started-with-http-2-part-1)
- [managing and delivering assets using HTTP/2](https://www.viget.com/articles/managing-css-js-http-2)