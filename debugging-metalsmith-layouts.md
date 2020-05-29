# Debugging Metalsmith-layouts

This plugin just returns null. It worked before, but maybe that was of some forgotten changes in a node module's code.

It starts here: node_modules\metalsmith-layouts\lib\index.js line 42.
variable `transformer` holds `jstransformer-nunjucks`
`locals` holds the metalsmith file being worked on as an javascript object.
`layoutPath` holds the nunjucks template to be used.

If you step into `renderFileAsync` you go to node_modules\jstransformer\index.js which is the basic wrapper around `jstransformer-nunjucks`.
Jstransformer is a normalizer of different template engines by making wrappers for each engine, offering a unified API.

`jstransformer`'s `renderFileAsync` now checks whether `this` (in this case this is the `transformer` that holds `jstransformer-nunjucks`) has one of the following methods: `renderFileAsync`, `renderFile`, `render` or `renderAsync`. It doesn't so it returns whatever `compileFileAsync` comes up with, and the results of that method are put inside an object with two keys: `body` and `dependencies`. `compileFileAsync` should come up with a compiled template function `fn` that can be called with the parameter `locals` to render the template with the contents of the current file. The results of that render are put in the `body` key of an object, and any dependencies are passed along in the `dependencies` key of that same object.
That object is put through `normalizeAsync` and the results are returned to the original method call in node_modules\metalsmith-layouts\lib\index.js line 42.

`compileFileAsync` does a similar thing, it tries to see whether `this` has one of the following methods: `compileFileAsync`, `compileFile`, `renderFile`. It doesn't, so it defaults to the final part of this conditional statement. In this part it reads the template file (e.g. /layouts/post.njk) and calls the either `this._tr.compileAsync` or `this.compile` (the latter in the case of nunjucks) with the template as a string and the options (being the nunjucks date filter and the nunjucks loader). `this.compile` checks whether a render function is available, in which case it returns a function `fn` with `locals` as a parameter, which returns the body of the normalized value of the render function called with the template (str), the options and the `locals` parameter. In the case of nunjucks (which offers a compile function) it returns the normalized version (through `normalizeFn`) of the compile function.

The results of this compile should be the template object render method bound to the template object itself. The return value (a function) is put through `tr.normalizeFnAsync` and bound to `this` which (still) holds the `transformer`.

So the result of `jstransformer-nunjucks` is the template object's render function bound to the template object itself. That is put through `normalizeFn`. The result of that is put through `normalizeFnAsync`. The result of that is put through `normalizeAsync` which in turn puts it through `normalize`

normalizeFn puts the result in an object like this: {fn: result, dependencies: []}.
normalizeFnAsync directly resolves and then tries to resolve fn, if that's a Promise based function. So it turns every function into a Promise based function, making it useable in a async setting. (nodeify and denodeify is used to 'make it easier to ineroperate with node.js code. If the callback parameter is not a function, it simply returns the promise without any changes. If the callback is a function, it is called and undefined is returned.' source: <https://www.promisejs.org/api/>)
`normalizeAsync` does the same as `normalizeFnAsync` but instead of checking whether `fn` is a promise based function, it checks whether `body` is promise based function.
`normalize` just hammers everything in the {fn: result, dependencies: []} format or throws an error if that isn't possible.

The above describes how everything is supposed to work, but obviously it doesn't work as it is supposed to.

Error thrown: 'Invalid result object from transform.' from the normalize method. (which is the final step) It receives a proper object {fn: result, dependencies: []}, but `result.body` is `null` instead of a string containing the result of the rendered template. So why is the body `null`?

NormalizeAsync receives a weird object, whether something with a body was to be expected.

```javascript
Promise {\_40: 0, \_65: 0, \_55: null, …}
\_40:0
\_55:null
\_65:0
\_72:null
```

Template home:

```nunjucks
{% set body_class = "home" %}
{% set page_title = name %}
{% extends "_layout.njk" %}

{% block content %}

<main>
  {% include "components/_aside.njk" %}
</main>
{% endblock %}
```

Stringified home locals:

```json
{
  "version": "0.1",
  "name": "Neumann SSG",
  "description": "A demonstration static site built using Neumann SSG",
  "author": "Gijs van Dam",
  "contact": "https://twitter.com/gijswijs",
  "domain": "http://localhost:3000",
  "rootpath": "/",
  "layout": "home.njk",
  "contents": "<h2>Kijk eens aan, wat een klus was dat!</h2>\n\n<p><a href=\"posts/first-post/\">First post</a></p>\n<p><a href=\"posts/first-post/\">Second post</a></p>\n",
  "mode": "4444",
  "stats": { "mode": 100644 },
  "srcUrl": "index.md",
  "path": "",
  "collection": []
}
```
