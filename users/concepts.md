Concepts

[Prev][1]

Chapter 1. Getting started

 [Next][2]

* * *

## Concepts

### Runtimes and backends

In Erlide we often use the terms _runtime_ and _backend_. Here we will try to
make clear what each of them means.

Runtime


Describes an Erlang installation by pointing to its home directory and
optionally adding extra code path entries and/or arguments. For example, one
might want to have two R12B runtimes defined, one with and one without SMP
enabled, and be able to refer to them quickly. At the moment, this
installation must be a full installation (from the source with documentation)
but at a future time we will support other repository formats (CEAN, Faxien).

Backend


Is an Erlang node that has Erlide-specific code loaded and running.

There are two kinds of backends: managed and standalone. The Erlang node
behind a **managed** backend is started and stopped by Erlide. The one behind
a **standalone** one has an independent life cycle. A managed backend's
definition must include a runtime; for a standalone one, the reference is
informative only since the Erlang node is already started.

There are several kinds of backends: ide, build and execution. A single Erlang
node may very well be behind several backends, but only at most one of them
must be managed.

IDE backend


Used by Erlide itself for all IDE related functionality (lexing, parsing, etc)

Build backend


Each project references a build backend where the compilation is done. This is
also where the OTP documentation is taken from. The backend is specified in
the project's properties and defaults to the IDE backend.

Execution backend


The execution backend is where the code is loaded and run/debugged. It is
specified in an Eclipse run or debug configuration.

### Note

#### A note about cookies

In some environments, Java and Erlang don't look for the default
`.erlang.cookie` file in the same places. This will result in failure to
connect the two nodes. There are two ways to solve that:

  * check where the two VMs look for the file and make sure that identical
copies are found in each place

  * enter some value in the cookie field. If the Erlang node is already
running, then of course the entered value should be identical to the one it
uses.

* * *

[Prev][1]

[Up][3]

 [Next][2]

Features

[Home][4]

 Chapter 2. Reference

   [1]: features.html

   [2]: reference.html

   [3]: gettingStarted.html

   [4]: index.html

