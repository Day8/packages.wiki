Packaging up a JavaScript library for use in ClojureScript is usually not too difficult.

The following list goes through the process, step-by-step:

*****

### 0. Fork this repository and create a branch

You'll do your work in this branch in order to submit the package later.

*****

### 1. Find the library's source code

This will usually be via a service like GitHub, CDNJS or the library's homepage. A zip file with the source is fine.

*****

### 2. Create a directory structure for the package

Use the library's name (without "js" or ".js") as the top-level directory and create the following directory structure:

```
<library_name>
└── resources
    └── cljsjs
        └── <library_name>
            └── common
```

*****

### 3. Add an externs file for the library

If you aren't familiar with externs, read about [what they are and how to create them](https://github.com/cljsjs/packages/wiki/Creating-an-externs-file).

Add your externs file to the following location:

<pre>
&lt;library_name&gt;
└── resources
    └── cljsjs
        └── &lt;library_name&gt;
            └── common
               └── <strong>&lt;library_name&gt;.ext.js</strong>
</pre>

**Note:** In addition to your externs file, any additional assets (css, images) that ship with the JS library can be added to the common directory.

*****

### 4. Add `boot.build` and `README.md` files

These can be copied from existing packages to get started.

#### `build.boot`

This file will describe how the package can be built and should reside in the library's top-level directory.

All builds should minimally contain the following:

- a **version** `(def +version+ "X.Y.Z-0")`
  We use the library's version for the first semver digits major.minor.patch and we append a hyphen and a cljsjs revision count (starting at zero).
- a **pom file** `(task-options! pom {...})`
- a **package task** `(deftask package [] ...)`

#### `README.md`

This file should reside in the library's top-level directory and contain the following:

- the package's name
- and a placeholder for the version number.
- any specific instructions for its usage

**Consult existing library packages for examples of how to write these files.**

*****
 
### 5. Install your package locally and try it out

You can try to install your package now with the following command:

```
boot package build-jar
```

Try to require it in a ClojureScript project and see that the expected global variables (eg `js/React`) exist in the compiled build's page. For best results, test with both `{:optimizations :none}` and `{:optimizations :advanced}` compilations.

*****

### 6. Submit a Pull Request

That's it!

*****

If you have any problems, consider asking for help at `#clojurescript` on freenode or submitting an Issue here.