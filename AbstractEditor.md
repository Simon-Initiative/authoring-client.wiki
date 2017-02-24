# AbstractEditor

## Overview

The `AbstractEditor` component and related components facilitate and simplify the creation of the different editors that the system will need to provide. When used to build an actual editor, these components provide a consistent implementation of an extended component lifecycle, document persistence, and undo/redo.

## Rationale

The course editor will allow end users to author and edit a wide variety of course material. Since this material ranges from highly structured entities (e.g. a multiple choice question) to more free form text (e.g. the content of a workbook page), it is clear that a singular editor implementation is not feasible, but rather a collection of editors will need to be created. 

## Design

The `AbstractEditor` React component is an abstract class that a concrete editor implementation extends. Extension of `AbstractEditor` requires the specification of three generic types: the persistence strategy, the component properties and the component state.  The latter two types are simply the interfaces that define the props that he concrete editor defines and internal component state that the editor uses.  Both of these interfaces must extend `AbstractEditorProps` and `AbstractEditorState`, respectively. The persistence strategy defines the approach that the concrete editor will use for saving the changes made by an end user. 

### Persistence Strategies

The strategy and approach for saving data is decoupled from `AbstractEditor` via persistence strategies. Two persistence strategies currently exist.  They are defined in classes `DeferredPersistenceStrategy` and `ImmediatePersistenceStrategy`.  

The deferred strategy is a lock-based, exclusive write strategy that waits until a user has paused editing to save a document. It is more suitable for use in editors where a user is making many, rapid changes (like typing text in a WYSIWYG editor).  After acquiring a write lock editors that employ this strategy can then safely persist data as often as they need.  

The immediate strategy is not lock-based. It uses an optimistic approach where it simply will attempt to save a document and if that attempt is rejected by the backend (due to another, interleaved edit by another user), the strategy will fetch the latest version of the document and apply the change to that document and retry the save.  This strategy is more suitable for editors where there are only limited, structured ways that edits can be made.  For instance, imagine an editor that allows the end user to add or remove existing multiple choice questions to a question pool.  This pool editor really has two operations: add and remove. An optimistic locking strategy works here.  If user A attempts to add a question but user B interleaves with another edit the save made by user A will be rejected because the revision that it attempted its save against is no longer the current revision.  The strategy refetches the document and reapplies the save that user A was attempting and resubmits, effectively merging user A's and user B's changes.

### Future work

* Inclusion of undo / redo
* Separation of lock strategy from the temporal semantics of the strategy. This may eventually be necessary if we build a concrete editor that needs lock-based, immediate saving. 
