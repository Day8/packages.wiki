## Why do we need externs?

When a ClojureScript project uses external JS libraries, the external references to those libraries will be munged when compiling in Advanced Optimizations mode.  This is the result of the Google Closure compiler aggressively minifying the ClojureScript compiler output.

Since the majority of Javascript libraries do not follow Google Closure's coding standards for advanced optimization, they cannot simply be included with ClojureScript compiler output.  Thus, an externs file for an external JS library is required to take advantage of this advanced optimization.

## What are externs exactly?

An externs file is a normal Javascript file that only contains functions and variable *declarations*.  Declared functions have empty bodies, and declared variables can be `var` statements without assignment or set to `{}`.

```js
function hello() {}
var world;
```

The function and variable declarations can contain optional annotations in the form of JSDoc comment tags.  This is mainly useful for us to tell Google Closure which functions are constructors for defining types, and if a variable is of a specific type.

```js
/** @interface */
function Foo() {}
Foo.prototype.bar = function() {};
```

```js
/** @type {!Foo} */
var foo;
```

## Examples

- [Chance externs](https://github.com/cljsjs/packages/blob/master/chance/resources/cljsjs/common/chance.ext.js)
- [csv externs](https://github.com/cljsjs/packages/blob/master/csv/resources/cljsjs/common/csv.ext.js)
- [d3 externs](https://github.com/cljsjs/packages/blob/master/d3/resources/cljsjs/common/d3.ext.js)
- [firebase externs](https://github.com/cljsjs/packages/blob/master/firebase/resources/cljsjs/common/firebase.ext.js)
- [hammer externs](https://github.com/cljsjs/packages/blob/master/hammer/resources/cljsjs/common/hammer.ext.js)
- [jquery externs](https://github.com/cljsjs/packages/blob/master/jquery/resources/cljsjs/common/jquery.ext.js)
- [moment externs](https://github.com/cljsjs/packages/blob/master/moment/resources/cljsjs/common/moment.ext.js)
- [openlayers externs](https://github.com/cljsjs/packages/blob/master/openlayers/resources/cljsjs/common/openlayers.ext.js)
- [pikaday externs](https://github.com/cljsjs/packages/blob/master/pikaday/resources/cljsjs/common/pikaday.ext.js)
- [react externs](https://github.com/cljsjs/packages/blob/master/react/resources/cljsjs/common/react.ext.js)

## Where can I find existing externs?

https://code.google.com/p/closure-compiler/wiki/ExternsForCommonLibraries

## How to generate externs automatically?

## How are some of the externs generated with so many annotations?

[advanced compilation externs]:https://developers.google.com/closure/compiler/docs/api-tutorial3#externs
[annotations]:https://developers.google.com/closure/compiler/docs/js-for-compiler