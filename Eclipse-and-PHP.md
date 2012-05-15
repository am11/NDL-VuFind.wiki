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
* Edit also Eclipse preferences and check "Insert spaces for tabs" in General -> Editors -> Text Editors
* In General -> Keys, change Find Next to Cmd/Ctrl+G and Find Previous to Cmd/Ctrl+Shift+G
* In PHP -> Code Style -> Formatter, set 
    * Tab policy: Spaces
    * Indentation size: 4
    * Default indentation for wrapped lines: 1
    * Default indentation for array initializers: 1
