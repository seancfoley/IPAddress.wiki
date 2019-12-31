## Importing into IDEs

### Add to Intellij Project

1. Click File from the toolbar
1. Project Structure (CTRL + SHIFT + ALT + S on Windows/Linux, ⌘ + ; on Mac OS X)
1. Select Modules at the left panel
1. Dependencies tab
1. '+' → JARs or directories
1. Library...
1. From Maven...
1. Enter "ipaddress" into search bar, search
1. After waiting for Intellij to locate ipaddress on maven, select the ipaddress version you prefer

### Add to Android Studio 3.5 Project

First Open your project's build.gradle.  Add maven central to the end of the list of repositories, as shown:
```allprojects {
    repositories {
        google()
        jcenter()
        mavenCentral()
    }
}
```
1. Click File from the toolbar
1. Project Structure (CTRL + SHIFT + ALT + S on Windows/Linux, ⌘ + ; on Mac OS X)
1. Select Modules in the left panel, and app under modules, in the dialogs for Source and Target Compatibility choose 1.8 (Java 8)
1. Select Dependencies at the left panel, and app under modules
1. Select '+' under Declared Dependencies
1. Choose Library Dependency
1. In the Add Library Dependency dialog, enter "ipaddress" into search bar, search 
1. After waiting for Android Studio to locate ipaddress on maven, select the ipaddress version you prefer
1. You need to [run on API level 24 or higher](https://developer.android.com/studio/write/java8-support)

### Add to Eclipse Project

1. From the toolbar click Window -> Show View -> Other
1. In the Show View window, open Maven -> Maven Repositories
1. In the window that appears, under "Global Repositories", right-click on "central (http://repo.maven.apache.org/maven2)" and select "Rebuild Index"
1. It will take a while to build the index
1. Once indexing is complete, if the project is not a Maven project, in the package explorer view, right-click on the project name -> configure -> convert to Maven project
1. In the package explorer view, right-click on the project name -> Maven -> Add Dependency 
1. In the search box halfway down, type "ipaddress"
1. After waiting for Eclipse to locate ipaddress in the index, select the ipaddress version you prefer, click OK
