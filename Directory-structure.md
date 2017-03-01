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

[[https://github.com/Simon-Initiative/course-editor/blob/master/dependencies.png|alt=dependencies]]
