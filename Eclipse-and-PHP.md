# Basic Configuration

To configure Eclipse and create a new workspace and project:

* Install Eclipse Kepler (Standard edition would work)
* Create a new workspace somewhere (such as Documents/vufind_workspace)
* Go to Help -> Add New Software and select Kepler repository
* Install Programming Languages -> PHP Development Tools
* Create a new project (File -> New -> Project)
* Select PHP -> PHP Project
* Give the project a name, such as VuFind
* Select "Create project at existing location" and select the local source directory
* Check "Enable JavaScript support for this project"
* When the project is done, edit project properties (Project -> Properties)
    * Resource:
        * Text file encoding: UTF-8 
        * New text file line delimiter: Unix
    * Builders:
        * Uncheck JavaScript Validator
* Edit also Eclipse preferences
    * In General -> Editors -> Text Editors, check "Insert spaces for tabs"
    * In General -> Keys, change Find Next to Cmd/Ctrl+G and Find Previous to Cmd/Ctrl+Shift+G
    * General -> Workspace:
        * Check "Refresh using native hooks or polling" to avoid constant messages about the files being out of sync
        * Text file encoding: UTF-8
        * New text file line delimiter: Unix
    * In PHP -> Code Style -> Formatter, copy the default profile to a new one and set 
        * Tab policy: Spaces
        * Indentation size: 4
        * Default indentation for wrapped lines: 1
        * Default indentation for array initializers: 1
        * Uncheck Indent - Statements within 'switch' body
    * In JavaScript -> Code Style -> Formatter, copy the default profile to a new one and set
        * Tab policy: Spaces only
        * Indentation size: 4
        * Tab size: 4


**Note: If the autocompletion (content assist) doesn't work**, shut down Eclipse, remove all .db files from your workspace/.metadata/.plugins/org.eclipse.dltk.core.index.sql.h2, start Eclipse and rebuild the project.

# CodeSniffer

CodeSniffer can be used to report any problems in the source, including code style checking.

* Install PHP_CodeSniffer:

            pear install PHP_CodeSniffer

* Add CodeSniffer to Eclipse ([full instructions](http://www.phpsrc.org/projects/pti/wiki/Installation)):
    * Help -> Install New Software
    * Add... 
    * PHP Integration Tools, http://www.phpsrc.org/eclipse/pti/
    * Select all options (Core, Libraries, Tools) and install
    * Restart Eclipse
    * Go to Preferences -> PHP Tools -> PHP CodeSniffer
        * Add PHP Executable and point it to wherever your PHP installation is
        * Select PEAR from standard list
        * Set Standard Tab Width to 0
        * Set Ignore Directories and Files to interface/cache,interface/compile,.git
        * Close settings and let Eclipse build the project
        * If JavaScript Validator outputs errors, go to Project -> Properties -> Builders and uncheck JavaScript validation
        * Any problems with build can be seen on the Problems tab
        * Check Build Automatically in Project menu so that files are checked automatically after being saved
