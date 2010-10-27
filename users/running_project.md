Running and debugging Erlang code

[Prev][1]

Chapter 2. Reference

 [Next][2]

* * *

## Running and debugging Erlang code

The Eclipse way to specify how to run the code that is being developed is
called _launch configurations_. Erlide provides support for creating and
executing Erlang-specific launch configurations. These configurations can be
created and edited by opening the Run -> Run configurations... dialog (or the
Debug -> Debug configurations... one, which offers some additional debug-
specific options).

The main tab lets you select the projects whose code will be loaded and
executed. There is also provision for defining one's own initialization by
providing a function and arguments to be called.

![][3]

The runtimes tab lets you define the runtime that will be used and the node's
name and cookie. The cookie is optional, defaulting to the user's default
cookie.

![][4]

For a debug launch config, the debug tab contains the related options. The one
that is erlide specific is the list of interpreted modules. The selected
modules will be interpreted alongside with any module (from the referenced
projects) that contains an enabled breakpoint. A similar list is available in
the Interpreted modules view, allowing to change the status of the modules
while debugging.

![][5]

### Debugging

While in the debugger, you can do most of the things that are expected while
debugging: set breakpoints, execute code one line at the time, viewing local
variables and even modifying them. Until a more detailed documentation of the
debugger will be written, here come a couple of pictures showing a line of
code executed with a changed variable. Before:

![][6]

... and after:

![][7]

* * *

[Prev][1]

[Up][8]

 [Next][2]

Editor view

[Home][9]

 Erlang navigator view

   [1]: editor_view.html

   [2]: navigator.html

   [3]: ../images/debug_main.png

   [4]: ../images/debug_runtimes.png

   [5]: ../images/debug_debug.png

   [6]: ../images/dbg1.png

   [7]: ../images/dbg2.png

   [8]: reference.html

   [9]: index.html

