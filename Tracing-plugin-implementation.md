Here you will find implementations details

## Projects

Tracing functionality consists of following projects:

* _org.erlide.tracing_ - represents tracing "feature" that groups other plugins
* _org.erlide.tracing.core_ - plugin that provides all Java classes that interact with Eclipse through its extension points
* _org.erlide.tracing.erlang_ - plugin that provides Erlang helper functions for this feature (mainly used for interaction with ttb)
* _org.erlide.tracing.help_ - plugin that provides help pages for this feature (it contributes to Eclipse's help system)
* _org.erlide.tracing.site_ - project that is used for creating update site content
* _org.erlide.tracing.ttbe_ - plugin that contains ttbe code (extended version of ttb that is not included in OTP yet)

## Feature architecture

This feature provides three new views:

* _Erlang tracing control panel_ - UI for ttb, using it user can select processes and nodes that should be traced, set flags, create trace patterns,
* _Erlang trace browser_ - displays tracing results, using it user can load tracing results from disk
* _Erlang tracing tree viewer_ - displays all events from selected trace in trace browser

Those views are grouped under a new perspective called _Erlang Tracing_.
To provide communication between all views an Observer pattern was used. Each view is represented by class that implements _org.erlide.tracing.core.ITraceNodeObserver_. This interface must be implemented by every class that want be notified by _org.erlide.tracing.core.TraceBackend_ whenever some event occurs. _org.erlide.tracing.core.TraceBackend_ is a singleton class that is responsible for creating tracing node and running tracing tool (ttb) on it. When a view is created it registers itself in _org.erlide.tracing.core.TraceBackend_ as an listener.
Following diagram shows relations between those classes:
[[images/tracing/architecture-listeners.png]]

Such design makes it easy to add a new view (in future there should be added view that represents trace events in a form of sequence diagram). Every view performs action on _org.erlide.tracing.core.TraceBackend_ (e.g. starting/stopping tracing) and this class after performing action, notifies all views (listeners) so they can update themselves.

## Tree viewer

_Erlang trace browser_ and _Erlang tracing tree viewer_ views use _JFace TreeViewer_ to display data. _TreeViewer_ provides mvc architecture to raw SWT Tree class. To create a tree view you need:

1. Create it, e.g.: `new TreeViewer(container, SWT.SINGLE);`
2. Assign content provider using `setContentProvider()` method (Content provider is a class that provides data to be displayed).
3. Assign label provider using `setLabelProvider()` method (Label provider is a class that tells tree viewer how to display each element).

You can find good example of creating tree viewer here:

* [[http://www.eclipse.org/articles/Article-TreeViewer/TreeViewerArticle.htm]]
* [[http://www.eclipse.org/articles/Article-Table-viewer/table_viewer.html]]

### Model

In tracing plugin there is an _org.erlide.tracing.core.mvc.model.treenodes.ITreeNode_ interface which should be implemented by class that represents concrete tree node. Following class diagram shows those classes:
[[images/tracing/architecture-treenodes.png]]

Most of the nodes in _Erlang tracing tree viewer_ view are represented by _TreeNode_ class. However nodes representing functions and modules are represented by _FunctionNode_ and _ModuleNode_ classes. It is because when user double-clicks on them some action should be invoked (classes are used to distinguish type of node that was selected).
In _Erlang trace browser_ view are nodes are instances of _TracingResultsNode_ because they contain some additional information, such as path, dates and number of events.
Data for each tree viewer is stored in different list. You can obtain those list from _org.erlide.tracing.core.mvc.model.TraceCollections_ using static methods:

* `getFilesList()` - data displayed in _Erlang trace browser_ (all tracing results loaded into Eclipse)
* `getTracesList()` - data displayed in _Erlang tracing tree viewer_ (content of selected tracing result)

### View
_TreeContentProvider_ and _TreeLabelProvider_ provide data to be displayed.

### Controller
All listeners assigned to tree viewer act as controllers.