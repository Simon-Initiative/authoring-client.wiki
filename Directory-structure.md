## Top level

* `assets` - static assets needed for web application
* `couch` - CouchDB specific configuration and bootstrapping
* `proxy` - Front end proxy configurations
* `src` - Application source code
* `test` - Application unit tests

## `src` directory

* `actions` - Redux action creators
* `activity` - Draft.js activities. Left over from the original proof of concept, will be refactored.
* `components` - General application components
* `data` - Data schema and access 
* `editors` - Editor implementations
    * `document` - Top level document editors.  Each editor should exist in a subdirectory.
        * `workbook` - Workbook page editor
        * `course` - Course editor
        * `common` - Common components and utilities
    * `content` - Content based sub-editors. 
        * `common` - Common components and utilities 
* `reducers` - Redux reducer implementations. Each reducer should be defined in a subdirectory
* `utils` - application wide utilities

## `src` dependency graph

The following image depicts the dependencies that should be enforced within the code. The arrows indicate
an allowed dependency between code in the various directories or components depicted.  For instance,
the presence of the arrow between `reducers` and `actions` indicates that it is acceptable for code in
`reducers` to use or depend on code in directory `actions`. With no arrow between them, it is not acceptable for 
code in `editors/document` to depend on or use code in `data` - or vice versa.

While not explicitly stated by the following diagram, the only code that should subscribe to global
application Redux state is `Main.tsx` or code within the `components` directory. 

[[https://github.com/Simon-Initiative/course-editor/blob/master/dependencies.png|alt=dependencies]]
