Tutorials

[Prev][1]

Chapter 1. Getting started

 [Next][2]

* * *

## Tutorials

### Quick start

### Eli Liang

Thanks to Eli Liang for writing this guide.

The steps outlined here use the Eclipse 3.4 menu names, for 3.3 the procedure
is highly similar.

  1. Start eclipse

  2. If it prompts you to choose workspace, select the folder you want to work
in. For this tutorial you might want to use a fresh one.

  3. On the menu bar, Choose Help -> Software Updates...

  4. Select the Installed Software tab. If "Erlang IDE" appears under name,
then go to [17][3].

  5. Select the Available Software tab.

  6. Click the Add Site... button on the right.

  7. In the Location field, enter **`http://erlide.sourceforge.net/update`**

  8. Click OK

  9. Check the box left of http://erlide.sourceforge.net/update

  10. Check the box left of Unstable builds

  11. Click the Install... button on the right

  12. When the Install dialog pops, click on the Next button

  13. Accept the terms of the license agreement.

  14. Click Finish.

  15. Click Yes to restart.

  16. Go to [20][4] below

  17. Select (click on) Erlang IDE

  18. Click on the Update button on the right

  19. Follow the directions to update and restart Eclipse.

  20. Click on the Workbench icon on the right side of the main eclipse window

  21. On menu bar, choose Windows -> Preferences -> Erlang -> Install runtimes

  22. See if there is a runtime listed in the drop down field called Runtime
used by Erlide itself (restart is required). If there is something there, hit
Cancel and go on to [28][5].

  23. Click on the Add... button.

  24. In the Runtime name field, enter **`erl5.6.4`**.

  25. In the Location field, browse to the very top level folder of the Erlang
tree. This should be a folder called "erl5.6.4" or something like that.

  26. Click OK. Then Click Apply and OK in the Install runtimes pane.

  27. On menu bar, choose File -> Restart

  28. On menu bar, chose Windows -> Open Perspective -> Other... -> Erlang.
Click OK.

  29. On menu bar, chose File -> New -> Project...

  30. In wizard, chose Erlang -> Erlang Project and click Next

  31. In Project name field, type **`HelloWorldProject`**

  32. Click Finish

  33. On menu bar, choose Project and make sure that Build Automatically
option is checked

  34. The left pane is the Erlang Navigator. Right-click the HelloWorldProject
branch. In the context menu that pops, select New -> Other... -> Erlang ->
Module and click Next (can also just select "New Module" directly)

  35. In the wizard, in the Module name field, type **`hello`**

  36. Click Finish

  37. On menu bar, choose Run -> Run Configurations...

  38. Select the "Erlang application"

  39. Click the New Launch configuration button (left side above the field
with "type filter text")

  40. Select the "New configuration"

  41. Select the "Main tab" in the right pane

  42. Check the box left of the HelloWorldProject

  43. Select the "Runtimes" tab in the right pane

  44. In the filed titled Node name, enter **`erlide`**

  45. In some environments, Java and Erlang look for the default
`.erlang.cookie` file in different places, and if you get connection problems
you should enter some value for the Cookie field. If the node is already
running, you have to use the same cookie value; otherwise, any string will do.

  46. Check the box to the left of "Start the Erlang node if not running
presently"

  47. Click "Apply" and "Run"

  48. In the center code pane (titled "hello.erl"), enter the following code:
**`hello/0`** (within the brackets for the export, so it reads
"`-export([hello/0]).`")

  49. On the next line after the export, enter the following code:


    hello() -> io:format("Hello World!~n", []).

  50. In the menu bar, choose File -> Save As...

  51. Double-click on the folder titled "HelloWorldProject" in the dialog box

  52. Click on (select) the folder titled "`src`" in the dialog box. The field
entitled Enter or select the parent folder: should now read
`HelloWorldProject/src`

  53. Click OK. The file "`hello.erl`" is saved in the src directory and
automatically built.

  54. The lower pane has a number of tabs. Select the "Console" tab.

  55. In the console pane, enter the following command "**`hello:hello().`**"
and hit return. The output from the program will appear.

  56. To exit, in the menu bar, choose File -> Close, and then File -> Exit

### Hello World

### Alain O'Dea

Thanks to Alain O'Dea for writing this guide.

#### Install Erlang/OTP (if you have not already)

  * _Ubuntu Linux_: run the following in Terminal:



                        **sudo apt-get update**

                        **sudo apt-get install erlang**


  * _Windows_: run the Windows Installer for Erlang

  * _Mac OS X_: install MacPorts and then run the following in Terminal:



                        **sudo port selfupdate**

                        **sudo port install erlang**


#### Install Eclipse and ErlIDE

  1. Download Eclipse IDE for Java Developers

  2. Extract it where you want to run it from (there is no installer, just an
archive)

  3. Launch Eclipse by double-clicking eclipse (Linux), eclipse.exe (Windows),
or Eclipse (Mac) in the eclipse folder

  4. Select Help (menu) -> Software Updates... (a dialog will appear)

  5. Click Add Site...(another dialog will appear)

  6. Enter http://erlide.sourceforge.net/update into the Location field, then
click OK (dialog will close)

  7. Select the checkbox by http://erlide.sourceforge.net/update and click
Install... (another dialog will appear)

  8. Select Next

  9. Select I accept ... radio button and click Finish (a progress dialog will
appear)

  10. (wait for confirmation dialog) Select Yes (Eclipse will restart)

#### Add Primary Erlang Runtime

Without these steps things like syntax highlighting, code completion and other
significant aspects of the ErlIDE UI will not work properly. The IDE will
function basically, but it will not work as intended.

  1. Select Window (menu) -> Preferences... (Windows/Linux) or Eclipse (menu)
-> Preferences... (Mac) (a dialog will appear)

  2. Expand Erlang and select Installed runtimes

  3. Click Add... (a dialog will appear) and Enter Erlang in the Runtime name
field

  4. Click Browse... and select the root of your Erlang/OTP install (mine is
/opt/local/lib/erlang), then click OK (dialog will close)

  5. Click OK (preferences dialog will close)

#### Create Hello World Project

  1. (wait for Eclipse to restart) Select Window (menu) -> Close All
Perspectives

  2. Select Window (menu) -> Open Perspective -> Other... (a dialog will
appear)

  3. Select Erlang and click OK (dialog will close and Erlang Perspective will
load)

  4. In the Erlang Navigator bring up the context menu (right-click/control-
click) and select New Erlang Project (a dialog will appear)

  5. Enter hello_world in the Project Name field and click Finish (dialog will
close and hello_world project will appear in Erlang Navigator view)

#### Start Erlang Node To Run Code

  1. Select hello_world project, bring up the context menu and select Run As
-> Run Configurations... (a dialog will appear)

  2. Enter **`hello_world`** in the Name field

  3. Double-click Erlang application (a new confguration will appear in the
right-hand panel)

  4. In the Main tab under Projects click the checkbox beside hello_world

  5. In the Runtimes tab click the checkbox beside Start the Erlang node if
not running already and enter **`hello_world`** in the Node name field.

  6. In some environments, the cookie value needs to be specified (because
Java and Erlang don't find the same default cookie).

  7. Click Run (dialog will close and Console will appear with hello_world
Erlang node)

  8. Leave the Console running for the next part

#### Write Hello World Live!

  1. On the hello_world project bring up the context menu (right-click
/control-click) and select New Module (dialog will appear)

  2. Enter **`hello_world`** in Module name field

  3. To the left of the Apply button, enter **`say_hello`** in the first box
and **`0`** in the second box and click Apply

  4. Click Finish (dialog will close and an editor for `hello_world.erl` will
be opened)

  5. In the Console type **`hello_world:say_hello().`**

  6. Oops! It displays ok and shows no greeting! Let's fix that

  7. In the hello_world.erl editor replace `ok` in say_hello with
**`io:format("Hello World!")`** and save (**Ctrl**+**S** or **Command**+**S**)

  8. In the Console type **`hello_world:say_hello().`**

  9. Great! It displays "Hello World!" for us! Let's get it to say something
else

  10. In the hello_world.erl editor replace `"Hello World!"` in say_hello with
`"Hello ErlIDE!"`) and save (**Ctrl**+**S** or **Command**+**S**)

  11. In the Console type **`hello_world:say_hello().`**

  12. Nifty! It displays `"Hello ErlIDE!"` for us! We can change the code at
runtime.

* * *

[Prev][1]

[Up][6]

 [Next][2]

Installation guide

[Home][7]

 Features

   [1]: instalation_guide.html

   [2]: features.html

   [3]: tutorials.html#step17

   [4]: tutorials.html#step20

   [5]: tutorials.html#step28

   [6]: gettingStarted.html

   [7]: index.html

