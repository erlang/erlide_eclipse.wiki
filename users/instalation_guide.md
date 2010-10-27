Installation guide

[Prev][1]

Chapter 1. Getting started

 [Next][2]

* * *

## Installation guide

  * Install Erlang _R11_ or later, if it isn't already present on your system.
On Windows systems, use a path with no spaces in it.

  * Install Eclipse. We target primarily version _3.3_, but _3.4_ works just
as well.

  * If your network uses a proxy to connect to the internet, fill in the
appropriate data in Window -> Preferences -> Install/Update -> Proxy settings,
or for 3.4 Window -> Preferences -> General -> Network connections,

  * In Eclipse 3.3, install Erlide by going to Help -> Software Updates ->
Find and Install... -> Search for new features to install. In the dialog,
choose New remote site and enter **`Erlide`** as name and **`
http://erlide.org/update`** as URL. Follow the dialogs with the obvious
choices and in the end you will be asked to restart.

  * In Eclipse 3.4 Install Erlide by going to Help -> Software Updates ->
Available software. In the dialog, choose Add site... and enter **`
http://erlide.org/update`** as URL. Follow the dialogs with the obvious
choices and in the end you will be asked to restart.

  * Restart. Go to Window -> Preferences -> Erlang -> Installed runtimes and
add an entry (or several) for your Erlang installation(s) of choice. The
required parameters are the name and the path to the top level directory (i.e.
`$ERL_TOP`). Now restart again.

![][3]

  * Done! You're ready to start exploring.

* * *

[Prev][1]

[Up][1]

 [Next][2]

Chapter 1. Getting started

[Home][4]

 Tutorials

   [1]: gettingStarted.html

   [2]: tutorials.html

   [3]: ../images/runtimeinstall.png

   [4]: index.html

