# 1.17.0
Merged https://github.com/radimk/gradle-nbm-plugin/pull/26 that bring richer customization to modules in .gradle files - patch by Florian Vogler
* Add layer file support to plugin extension.
* Add ‘AutoUpdate-Show-In-Client’ support to plugin extension. (default value is true)
* Add java dependency support to plugin extension.
* Align default behaviour with netbeans module project.
* Add possibility to group 3rd party jars into subfolders of directory ’modules/ext’ to avoid clashes between modules.
* Implement support for eager and autoload modules.
* Fixed double star package export - patch #25 by gurchin

# 1.16.0
Compatibility with Gradle 3.4 fixed (issue #22)

# 1.15.0
Improvements when specifying friend packages - patch by Atila Kelemen

# 1.14.0
Ability to specify target cluster for created module - patch by Richard-Cranium

# 1.13.0
* Improved integration for NetBeans users - patch by Atila Kelemen
* More customization when creating NBM - patch by Atila Kelemen