Welcome to the erlide Git repository. We hope you enjoy your stay. In
the bad old days, the erlide repository was hosted by [SourceForge
CVS](CVS). Later we migrated to [Subversion](SVN). Today, we’re on
GitHub, with all of the history from the SVN repository intact and ready
for you to get hacking. So what are you waiting for? [Fork](Fork) and
push!

[CVS]http://erlide.cvs.sourceforge.net/viewvc/erlide/erlide\
[SVN]http://erlide.svn.sourceforge.net/svnroot/erlide\
[Fork]http://github.com/vladdu/erlide/

The erlide project follows the standard [GitHub model](Contribute) for
contributions: [fork](Fork) a project, clone it to your local computer,
hack on it there, push your finished changes to your forked repository,
and send a “Pull Request” back upstream to the project. If you’re
already familiar with this process, then *congratulations*! You’re done
here, [get hacking](Fork)!

[Contribute]http://github.com/guides/fork-a-project-and-submit-your-modifications

Contributing to erlide
----------------------

Still with me? Okay then, let’s get you started hacking on erlide. The
[GitHub guide](Contribute) for the standard fork/clone/push/pull request
model of contributing is a great place to start, but we’ll cover all the
basics here, too, as well as various contribution scenarios (fixing
bugs, adding features, updating documentation, etc.).

### Getting Started

First, you’ll need a GitHub account. If you don’t have one, go and [sign
up now](Signup). I’ll wait here while you do that…

[Signup]https://github.com/signup/

Okay, done? Great, now you need to [provide your SSH
key](http://github.com/guides/providing-your-ssh-key). Go on, I’ll wait
again, no big deal…

Back? Excellent! One more thing to do: you need to [download and
install](download) Git and then configure it. At a minimum, you’ll want
to set up your name and email address. Git doesn’t rely on usernames
like Subversion or CVS; you have to give it the whole cigar. Here’s how:

[download]http://git-scm.com/download

    git config --global user.name "Your Name Comes Here"
    git config --global user.email you@yourdomain.example.com

**Important!** Set also the handling of line endings, because some of us
are working on Windows and mixing line endings will create a mess.\
On Linux/OSX:

    git config --global core.autocrlf input

On Windows:

    git config --global core.autocrlf true

Just for the hell of it, you might want to turn on pretty colors, too,
so that diffs, statuses, and branches are colored in your terminal:

    git config --global color.diff auto
    git config --global color.status auto
    git config --global color.branch auto

If you’re familiar with Subversion, I highly recommend that you check
out the [Git-SVN Crash Course](Crash) for more details like this. The
[[Git Tools and Hacks]] page might provide useful information too.

[Crash]http://git.or.cz/course/svn.html

Okay, now you’re ready to grab the erlide repository. Hit the [erlide
repository](repo) page and click the
![](http://github.com/images/modules/repos/fork_button.png) button. This
will create a complete copy of the erlide repository within your GitHub
account. Yeah, it’s kind of like the old [scary idea](scaryfork) of
forking, but GitHub has made it an okay thing. *Really!* Just trust me,
okay? Okay, great.

[repo]http://github.com/erliders/erlide/tree\
[scaryfork]http://en.wikipedia.org/wiki/Fork\_(software\_development)

Now you’ve got your own fork. This is your own personal copy of the
erlide source tree, and you can do anything you want with it. Sure, you
could run with it in an entirely different direction, but the community
would frown on that and baby kittens would cry. You’re much more likely
to fix bugs, add features, and maintain hacks that only your personal
installation requires. It’s all good.

So let’s get started. Git is a distributed version control system.
Whereas in Subversion there was a Canonical repository living on a
server somewhere, and you sent all your commits there, with Git, you
*clone* a remote repository to your local computer, and work exclusively
with your cloned copy. When you commit, you commit right on your hard
disk (this is great for working on flights, BTW). When you’ve reached a
spot where you’re ready to send it to your remote copy of the
repository, you *push* it there.

Okay, lecture over, let’s clone your fork of erlide. I’m assuming, of
course, that you have [Git](Git) installed. Just switch to a directory
where you want to keep your repository and do this, replacing “username”
with your actual GitHub username:

[Git]http://git-scm.org/

    git clone git@github.com:username/erlide.git

Congratulations! You now have your very own erlide repository. Now
you’ll want to make sure that you can always pull down changes from the
upstream canonical repository. To do so, do this:

    cd erlide
    git remote add upstream git://github.com/erlide/erlide.git 
    git fetch upstream

Anytime you want to merge in the latest changes from the upstream
repository, just issue that `git fetch upstream` command and you’ll be
good to go.

### Where to Go From Here

I’ll be writing some other entries for how to perform some common tasks,
such as fixing a bug, adding a feature, working in a maintenance branch,
merging between branches, and undertaking a major project—and how to
send your contributions upstream.\
\* [[Contributing a Bug Fix]]\
\* [[Working with Branches]]\
\* [[Starting a Project Branch]]\
\* [[Merging with Git]]\
\* [[Contributing via Email]]\
\* [[Git Hacks]]

> This page is adapted from the pages written by [David E.
> Wheeler](http://github.com/theory/) for
> [bricolage](http://wiki.github.com/bricoleurs/bricolage) and is
> covered by a [Creative
> Commons](http://creativecommons.org/licenses/by-nc/3.0/) license.
> **Thanks a lot!**

