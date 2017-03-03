## Overview

This page documents the approach used to facilitate the creation concrete editors.

## Concepts and Definitions

The following are important concepts used throughout the remainder of this document:

* _Model_ - Some portion of the new, NextGen content model.  From the perspective of the course-editor, there are many different types of models, such as a course model or a workbook page model, or an organization model. A model is made up of various pieces of _content_. 
* _Content_ - A part of a _model_.  For instance, a simple workbook page model could be comprised of two pieces of content: a title and body.
* _Content Type_ - The pieces of content that comprise a model have defined types. The type of content is used to determine how the system should allow a user to edit that content.
* _Document_ - An instance of a _model_

So, a _document_ is an instance of a _model_. The _model_ is a composition of various _content_, each of which has a _content type_ associated with it. 


## Components and Responsibilities

### `EditorManager.tsx`

The `EditorManager` component is the top level React component that manages data access (initial retrieval, persistence, and listening), document locking, and factory-ing out concrete document editors instances.

### Document editors

Document editors are React components designed to allow a user to edit instances of models. 

### Content editors

Content editors are React components designed to allow editing of singular pieces of content of a model. Document editors should be designed in a way that they delegate editing implementation to a collection of content editors.

### Model wrappers

Model wrappers are immutable, type safe classes that provide access to the various document models. It is likely 
that these classes could eventually be generated from some external schema, but for now these are manually created 
and can be found in `src/data/models.ts`.

### Content wrappers

Content wrappers are immutable, type safe classes that provide access to the various content types. Similar to
document model wrappers, these likely will be generated in the future.  
