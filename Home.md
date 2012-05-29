All about SqlHawk

* [Project page](http://timabell.github.com/sqlHawk)
* [[Downloads]]
* [[Usage instructions]]

# About

Sql Hawk is tool for source controlling, migrating and documenting database schemas.

It is a fork of [SchemaSpy](http://schemaspy.sourceforge.net/) (a sql documenting tool) aimed at providing the ability to source control schema information and apply change scripts.

Note in original schemaspy tracker: https://sourceforge.net/tracker/index.php?func=detail&aid=3051411&group_id=137197&atid=737990


# Features

Retains all the original features of SchemaSpy (though some may be currently broken in this early version), and adds it's own set:

* Revised command line arguments.
* Produces output suitable for storing in source control. Currently only output of stored procs to file is supported.
* Reads stored procedures when analysing existing schema. Currently only output to scm output, html output still needs updating.
* Refactored codebase aimed at allowing multiple (two-way) sources and destinations for schema information.
* Can force stored procedures in a database to match a set of .sql files in source control.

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

# Relevant links

## Stack overflow on the subject of database versioning
* http://stackoverflow.com/questions/115369/do-you-source-control-your-databases
* http://stackoverflow.com/questions/1955405/need-a-net-database-versioning-script-runner
* http://stackoverflow.com/questions/3565794/what-is-a-good-practice-tool-for-mssql-database-design-and-versioning
* http://stackoverflow.com/questions/783806/how-do-you-approach-database-versioning-when-doing-regular-builds
* http://stackoverflow.com/questions/173/how-do-i-version-my-ms-sql-database-in-svn
* http://stackoverflow.com/questions/308/is-there-a-version-control-system-for-database-structure-changes
* http://stackoverflow.com/questions/3602158/how-decently-track-the-database-structure-modification-by-svn
* http://stackoverflow.com/questions/33638/testing-and-managing-database-versions-against-code-versions
* http://stackoverflow.com/questions/1534579/verify-database-changes-version-control
* http://stackoverflow.com/questions/77172/stored-procedures-db-schema-in-source-control

## Related tools
* http://secretgeek.net/dbcontrol.asp (aka the competitor list!)
* http://www.ssw.com.au/ssw/Standards/DeveloperGeneral/SQLservertools.aspx - more sql tools
* http://www.liquibase.org/ - similar tool to what sqlHawk is trying to acheive, but using a different approach. More like rails migrations than scripted updates.
* http://www.nextep-softwares.com/
* http://code.google.com/p/octalforty-wizardby/
* http://code.google.com/p/migratordotnet/
* http://www.red-gate.com/ - various tools from redgate overlap with this tool, notably the sql version control tool. Data & Schema Compare can be used for db publishing.
* http://code.google.com/p/oracle-ddl2svn/ oracle DDL export tool, quite similar approach
* http://sourceforge.net/projects/oraschemadoc/ oracle specific documentation tool
* http://code.google.com/p/dbdeploy/

## Other interwebs reading material
* http://www.codinghorror.com/blog/2008/02/get-your-database-under-version-control.html
* http://odetocode.com/blogs/scott/archive/2008/01/30/three-rules-for-database-work.aspx
* http://www.ssw.com.au/ssw/Standards/Rules/RulesToBetterSQLServerDatabases.aspx
* http://www.gsdesign.ro/blog/mysql-database-versioning-strategy/
* http://www.depesz.com/index.php/2010/08/22/versioning/
* http://thedailywtf.com/Articles/Database-Changes-Done-Right.aspx
* sql server snapshots http://blog.sqlauthority.com/2010/04/05/sql-server-2008-introduction-to-snapshot-database-restore-from-snapshot/ (could be useful for repeated deployments in a continuous integration (CI) environment)
* Presentation demonstrating schemaspy http://www.slideshare.net/junyuo/visualizing-a-database-structure-with-schemaspy

# Known issues

Other than items in the issue tracker, there is rudimentary support for splitting upgrade sql scripts into batches by the GO statement. This is prone to parsing errors as sqlHawk doesn't do full SQL parsing before splitting. See http://stackoverflow.com/questions/10734824/how-can-i-support-the-sql-go-statement-in-a-java-jtds-application and https://github.com/timabell/sqlHawk/issues/41 Post 0.6.1 scripts will be split only when GO is found on a line on its own, ignoring whitespace before and after, and case insensitive.