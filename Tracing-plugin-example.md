Here you will see example how to quickly setup tracing.

1. Select nodes
Using _Nodes_ tab specify which nodes you want to trace. If you have already started node from erlide simply click Add existing nodes to add this node and enable it checking checkbox in Enabled column.

2. Set process flags
In _Processes_ tab set which process should be traced (you can leave "all") and set flags. To trace function calls set "call" flag.

3. Add trace patterns
In _Outline_ view right click on function you want to trace and choose from context menu: _Tracing>Add to trace patterns_.
In "Functions" tab you will see your pattern: 

4. Start tracing
Start tracing clicking _Start tracing_ icon: 

5. Run your program and perform some action

6. Finish tracing clicking _Stop tracing_ icon:

7. In _trace browser_ you will see results of tracing:

8. If you select results of tracing you will see all events in tree viewer:

You can open in editor function's or module's definition by double clicking on it's name in tree viewer.