# AbstractEditor

## Overview

The `AbstractEditor` and related components facilitate and simplify the creation of the different editors that the system will need to provide. When used to build an actual editor, these components provide a consistent implementation of an extended component lifecycle, document locking, document persistence, and undo/redo.

## Rationale

The course editor will allow end users to author and edit a wide variety of course material. Since this material ranges from highly structured entities (e.g. multiple choice questions) to more free form text (e.g. the content of a workbook page), it is clear that a singular editor implementation is not feasible, but rather a collection of editors will need to be created. 

## Design

The `AbstractEditor` React component is an abstract class that a concrete editor implementation extends. Extension of `AbstractEditor` requires the specification of two generic types: the component properties and the component state. In addition, a concrete editor must specify a persistence strategy, which defines the approach that the concrete editor will use for saving the changes made by an end user. The machinery for properly exercising the persistence strategy is encapsulated primarily within the base `AbstractEditor` component.

### Model driven locking

Depending on the type of the content being displayed, the `AbstractEditor` component enforces one of two locking approaches to facilitate (or prevent) concurrent editing. The various content model interfaces, as defined in `src/data/content.ts`, can choose to extend interface `Lockable`.  When the `AbstractEditor` component detects that the type of content being displayed implements the `Lockable` interface, the component will acquire a write lock on the document before editing is allowed.  Until the write lock is acquired, the component will place the document in a read-only mode.  When the `AbstractEditor` component encounters content models that do not implement interface `Lockable`, a write lock is not required and the component allows editing to begin immediately. 

### Persistence Strategies

The strategy and approach for saving data is decoupled from `AbstractEditor` via persistence strategies. Two persistence strategies currently exist.  They are defined in classes `DeferredPersistenceStrategy` and `ImmediatePersistenceStrategy`.  

The deferred strategy attempts to wait until a user has paused editing to save a document. It is more suitable for use in editors where a user is making many, rapid changes (like typing text in a WYSIWYG editor).  The deferred strategy has two configurable parameters: the length of time for a user pause (aka the quiet period) and a maximum time to defer saving.  These values default to two and five seconds, respectively. 

The immediate strategy will simply attempt to save a document after each user initiated change. If that attempt fails due to a conflict, the strategy will fetch the latest version of the document and reapply the change to that document and attempt to save again.  This strategy is more suitable for editors where there are only limited, structured ways that edits can be made.  For instance, imagine an editor that allows the end user to add or remove existing multiple choice questions to a question pool.  This pool editor really has two operations: add and remove. An optimistic locking strategy works well here.  If user A attempts to add a question but user B interleaves with another edit the save made by user A will be rejected because the revision that it attempted its save against is no longer the current revision.  The strategy refetches the document and reapplies the save that user A was attempting and resubmits, effectively merging user A's and user B's changes.

### Future work

* Inclusion of undo / redo
* Merging of persistence strategies. Setting the quiet period to zero in the `DeferredPersistenceStrategy` effectively allows it to operate as the `ImmediatePersistenceStrategy`.  
