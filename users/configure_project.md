Configuring a project

[[Prev|import_project]]

Chapter 2. Reference

[[Next|editor_view]]

* * *

## Configuring a project

In the Navigator pane, right-click on the project and choose Properties ->
Erlang. The dialog allows you to specify the project's settings.

![Project properties](images/projectproperties.png)

The build backend specifies the Erlang node on which the compilation will be
done. By default, we use the same backend as the one the IDE is using and in
most cases this is sufficient. See the [Backends][4] section for more details.

The "make unique" box lets you decide if the specified name will get a unique
suffix in order to ensure that there will be no conflict with other running
nodes (the use case is when there are several users running Erlide on the same
machine, it's difficult to ensure that they won't use the same name for
nodes). The suffix is derived from the workspace path, so it is deterministic.

An empty cookie field means thet the user's default cookie will be used.

* * *

[Prev][1]

[Up][5]

 [Next][2]

Importing an Erlang Project

[Home][6]

 Editor view

   [4]: concepts.html#backends (Runtimes and backends)

   [5]: reference.html

   [6]: index.html

