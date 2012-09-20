To configure Eclipse and create a new workspace and project:

* Install Eclipse Indigo (IDE for Java Developers)
* Create a new workspace somewhere (such as Documents/vufind_workspace)
* Go to Help -> Add New Software and select Indigo repository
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
    * General -> Workspace, check "Refresh using native hooks or polling" to avoid constant messages about the files being out of sync
    * In PHP -> Code Style -> Formatter, set 
        * Tab policy: Spaces
        * Indentation size: 4
        * Default indentation for wrapped lines: 1
        * Default indentation for array initializers: 1
    * In JavaScript -> Code Style -> Formatter, edit the default profile, give it a new name and set
        * Tab policy: Spaces only
        * Indentation size: 4
        * Tab size: 4
