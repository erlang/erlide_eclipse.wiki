# Cover Plugin

Cover plugin is an integration of Erlang cover tool with ErlIde. To learn more about cover click the following link [[http://www.erlang.org/doc/apps/tools/cover_chapter.html]] . Cover plugin provides a friendly graphical user interface that helps configuring and viewing coverage analisys. That is how it simplifies a process of testing Erlang projects developed with ErlIde.

## Features
*  Providing coverage statistics (coverage ratio per function, module, source folder, project) 
*  Marking coverage in the editor
*  HTML reports generation (HTML reports can be viewed both from Eclipse or can be exported and saved)
*  Saving and restoring coverage results
*  Browsing coverage marking for specified modules or functions
*  Opening items from statistics view

Cover plugin is ment to be integrated with any testing Plugin (EUnit, Common Test, QuickCheck) through Cover API plugin (for details see: [[https://github.com/esl/erlide/wiki/Cover-notes]])

## Implementation details

If you want to understand the source code go [[here|Cover-plugin-implementation]]

## Examples

You can find examples how to use this plugin [[here|Cover-plugin-example]]




 