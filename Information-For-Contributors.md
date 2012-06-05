.
# The name

SqlHawk, all one word, PascalCase for plain english display, camelCase internally (class names, project name on github).

# Mission statement

* The goals for sqlHawk are as follows, roughly in order of priority to me:
* Provide feature parity with SchemaSpy (for documenting datbases)
* Write the full existing structure of a database to disk in a source control friendly fashion.
* Read back the structure from disk, and enforce proc, view, function lists and definitions on a live database.
* Run version migration scripts (based on a version number stored in a table and and a set of numbered script files) - see sqlHawk scripted versions
* Run downgrade scripts (for backing out in an emergency)
* Compare schema with disk copy before and after migration
* Allow management of static lookup table data in source control
* Read list of system tables from special table or xml file
* Writing out system table data to source control friendly xml files
* Read system data from disk and enforce in live database