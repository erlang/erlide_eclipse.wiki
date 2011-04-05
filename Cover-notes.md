# Cover notes


Following paragraphs will use eunit plug-in as an example.
The same may apply to any other testing plug-in (for Common Test or QuickCheck),
when those will be implemented.

User may want to perform coverage analysis when running unit tests.
As running the tests is the job of eunit plug-in, eunit plug-in has
to have some means to call Cover.

On the other hand, some users may want to install ErlIDE with eunit but without
cover feature, thus there should be no hard dependency between eunit and cover.

To solve this small plug-in org.erlide.cover.interfaces was created.
It is a part of basic ErlIDE feature and provides the means of checking
if Cover feature is installed and calling its services. If cover feature
is not installed, then UnsupportedOperationException is thrown.

Other org.erlide.cover.* plug-ins are part of org.erlide.cover feature
and are thus optional to install.
