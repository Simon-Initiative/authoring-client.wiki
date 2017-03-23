## Gulp

Gulp is a JavaScript automation library. Gulp is used by the `course-editor` to define build tasks and to
express and manage the dependencies between those build tasks.  Think of it as `ant` or `make` for JavaScript.

A single `Gulpfile.js`, located at the root of the repository, defines all of the build tasks.  Most of these
build tasks are not meant to be invoked directly by a developer. To see a list of the build tasks that a 
developer should call directly simply do:

```
$ gulp
```

That will output the following help message:

```
Available tasks are:
------------------------------------------------------
dev        - runs project in webpack dev server
dist       - builds the webpack dist version of project
test       - runs all unit tests
test-dist  - runs tests then builds dist
------------------------------------------------------
```

## `gulp dev`

The `dev` task is meant to create an environment where the developer can run the application in a development
oriented mode. It does two things: First it compiles and bundles the project source code and assets. Then it
starts up a web server to serve the compiled and bundled application so that the developer can access the running
application via their browser.

The `dev` task leverages webpack to accomplish bundling and compilation.  Webpack, which is configured through the 
`webpack.dev.js` file, identifies all internal file dependencies and all external third party dependencies
by parsing application source code to find and follow all `import` and `require` statements. As each dependent
file is identified webpack checks it against a preconfigured (in webpack.dev.js) set of webpack file loaders. 
These loaders instruct webpack what to do with each file type. TypeScript source files with extension `.ts`, for 
instance, are configured to have the `ts-loader` loader and then the `babel` loader run over them prior to 
bundling. This defines a pipeline that essentially runs the file through the TypeScript and then the Babel 
compiler. 

After all resources have been identified and compiled, Webpack bundles them into one single file - `bundle.js`, 
which is referenced from `index.html` via a static script include.

Finally, the `dev` task starts up a web server to serve the now compiled and bundled application.  This web
server, provided by the webpack tool, allows for hot code reloading.

## `gulp dist`

The `dist` task is similar to `dev` except that it does not run the webpack dev server. It also uses a different
configuration (`webpack.dist.js`) that allows us to apply production level settings (e.g. code minification).

## `gulp test`

The `test` task runs the Jest unit testing tool over the application's unit tests and outputs a report. Running
`jest --watch` in a command window will run Jest in a mode where it watches for changes in application source
code and automatically re-runs the unit tests.

## `gulp test-dist`

This is a task created specifically for the Jenkins build system. It is a combination of the `test` and `dist`
tasks. 