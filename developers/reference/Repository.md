Retrieve the code from repository

[Prev][1]

Chapter 3. Developer reference

 [Next][2]

* * *

## Retrieve the code from repository

The repository is Subversion based. I recommend using the Subclipse plugin
from http://subclipse.tigris.org.

The subversion repository has to be configured in the SVN Repository Browsing
perspective. The URL for the repository is
[https://erlide.svn.sourceforge.net/svnroot/erlide][3].

I recommend to check out and commit the code by following the procedure below,
not by checking out from within Eclipse.



                $ **cd erlide.workspace**  # use your workspace's folder

                $ **svn co
https://erlide.svn.sourceforge.net/svnroot/erlide/trunk .**


On Windows, you can use TortoiseSVN to achieve the same effect.

This is because from within Eclipse we can get atomic commits only per each
project. In order to get those across all projects, the operations need to be
done at the workspace level and thus the workspace needs to be a versioned
directory. This is important when branching and tagging.

Then go back to Eclipse and shut down the automatic builder (Project -> Build
Automatically) then choose File -> Import... -> Existing projects into
workspace. Import all projects and turn automatic build back on.

* * *

[Prev][1]

[Up][4]

 [Next][2]

Installation

[Home][5]

 Build

   [1]: install_dev.html

   [2]: build_dev.html

   [3]: https://erlide.svn.sourceforge.net/svnroot/erlide

   [4]: developer_reference.html

   [5]: index.html

