Sql Hawk is tool for source controlling, migrating and documenting database schemas.

It is a fork of [SchemaSpy](http://schemaspy.sourceforge.net/) (a sql documenting tool) aimed at providing the ability to source control schema information and apply change scripts.

Note in original schemaspy tracker: https://sourceforge.net/tracker/index.php?func=detail&aid=3051411&group_id=137197&atid=737990

Join me on [irc://irc.freenode.org/#sqlhawk](irc://irc.freenode.org/#sqlhawk) - you may need to drop me an email first as I'm not always there

# Dependencies

For sql server you will also need the jtds driver http://jtds.sourceforge.net/which you then specify the path of the jar in the command line. (Direct link:
[jtds-1.2.5-dist.zip](http://downloads.sourceforge.net/project/jtds/jtds/1.2.5/jtds-1.2.5-dist.zip)), Extract this and place the contents in a new folder: "C:\Program Files\jtds-1.2.5\" (or adjust the example paths below).

For the relationship graphs you will need the dot executable - http://graphviz.org/Download.php (which you can install through [NPackd](https://code.google.com/p/windows-package-manager/) if you like).

# Download

## Latest release

I recommend you try this one before dropping back to the stable release if you have a specific problem (make sure you file a bug if you do!)

* http://downloads.timwise.co.uk/sqlhawk/sqlHawk-release-0.6.jar - the first release to support running upgrade scripts

## Beta release

* http://downloads.timwise.co.uk/sqlhawk/sqlHawk-release-0.6.2.jar - transactions for scripted updates, work on console output, reasonable batch splitter

# Usage

Command line argument information can be found by running the jar with --help.

See also [sqlHawk command line reference](wiki/sqlHawk-command-line-reference) on this wiki (copied verbatim from the command line output)

[Using sqlHawk for database versioning](wiki/Using-sqlHawk-for-database-versioning)

# Example invocations

## Get help

`java -jar sqlHawk.jar --help`

## Produce html documentation from a sql server

This is what schemaSpy is designed to do. This functionality has been retained (in theory).

### Windows

    java -jar sqlHawk.jar                                                    ^
        --database-input -t mssql05-jtds -h localhost --sso -d test -s dbo   ^
        --driver-path "C:\Program Files\jtds-1.2.5\jtds-1.2.5.jar"           ^
        --html-output --xml-output --target-path ../doc                      ^
        --graphviz-path "C:\Program Files (x86)\Graphviz\"

### Linux

    java -jar sqlHawk.jar                                                    \
        --database-input -t mssql05-jtds -h localhost --sso -d test -s dbo   \
        --driver-path /usr/share/java/jtds.jar                               \
        --html-output --xml-output --target-path ../doc                      \
        --graphviz-path "/usr/bin/dot"

_Note: line continuation characters above for readability: `\` on Linux, `^` on windows_

## Produce source control friendly files representing an existing sql server database structure

    java -jar sqlHawk.jar                                                    ^
        --database-input -t mssql05-jtds -h localhost --sso -d test -s dbo   ^
        --driver-path "C:\Program Files\jtds-1.2.5\jtds-1.2.5.jar"           ^
        --scm-output --target-path ../scm

## Force the stored procedures in a sql server database to match a list of sql files on the file system

Check your backups before running this! It's destructive.

Before the first run you need to set up the tracking table as follows:

    java -jar "C:\Program Files\SqlHawk\sqlhawk.jar" ^
        --initialize-tracking -t mssql05-jtds -h sig-db --sso -d %1 -s dbo ^
        --driver-path "C:\Program Files\jtds-1.2.5\jtds-1.2.5.jar"

Then to apply the changes held on the file system:

    REM !! Destructive !! Backup your database first !!
    java -jar sqlHawk.jar                                                    ^
        --scm-input --target-path ../scm                                     ^
        --database-output -t mssql05-jtds -h localhost --sso -d test -s dbo  ^
        --driver-path "C:\Program Files\jtds-1.2.5\jtds-1.2.5.jar"


## Wrapper batch file

Due to the large number of arguments required, you may find it useful to wrap your common arguments in a batch file / shell script.

## Windows (oracle) example:

    _mydb.bat_
    java -jar "\Program Files\SqlHawk\sqlHawk-release-0.4.4.jar"                   ^
        -t orathin -h myhost --port 1521 -d mydb -s myschema -u myuser -p mypass   ^
        --graphviz-path "\Program Files\Graphviz2.26.3" %*

simplified command line usage

    mydb.bat --target-path mydb-definition --database-input --scm-output

ref: http://stackoverflow.com/questions/357315/get-list-of-passed-arguments-in-windows-batch-script-bat/357338#357338

## Linux + jtds

    sudo apt-get install libjtds-java

    java -jar sqlhawk.jar  \
        --database-input \
        --html-output --xml-output \
        --target-path schema-doc -t mssql05-jtds -h dbserver--port 1433 --sso -d mydb -s dbo \
        --driver-path /usr/share/java/jtds.jar

java.sql.SQLException: Single-Sign-On is only supported on Windows. Please specify a user name.

(nearly!)

## Linux + mysql

    sudo apt-get install libmysql-java

    java -jar sqlhawk.jar  \
        --database-input \
        --html-output --xml-output --target-path schema-doc  \
        -t mysql -h localhost -d sakila --no-implied -u root \
        --driver-path /usr/share/java/mysql-connector-java.jar

## Sql Server instance

    java -jar "C:\Program Files\SqlHawk\sqlhawk.jar" ^
        --database-input -t mssql05-jtds-instance -h localhost --database-instance SQLEXPRESS ^
            --sso -d test -s dbo ^
        --driver-path "C:\Program Files\jtds-1.2.5\jtds-1.2.5.jar" ^
        ... output options here ...

# Features

Retains all the original features of SchemaSpy (though some may be currently broken in this early version), and adds it's own set:

* Revised command line arguments.
* Produces output suitable for storing in source control. Currently only output of stored procs to file is supported.
* Reads stored procedures when analysing existing schema. Currently only output to scm output, html output still needs updating.
* Refactored codebase aimed at allowing multiple (two-way) sources and destinations for schema information.
* Can force stored procedures in a database to match a set of .sql files in source control.

Things to watch out for

sqlHawk uses a standard string replace for changing ALTER to CREATE and vice-versa when handling stored procedure definitionas, so make sure there are no mentions of the string "create" or "alter" before the real CREATE at the start of the proc (eg in a comment).

Single sign-on (--sso) for sql server requires ntlmauth.dll from jtds-1.2.5-dist\x86\SSO\ in the jtds zip (or the x64 version). Copy this to the same folder as sqlHawk.jar for this to work.

# Release Notes
## release-0.4.4
* Added support for exclusion patterns for stored procedures.
* Support for writing out view definitions to source control files.
* Added switches to disable table and view processing. (For quicker processing of just procedures.)

## release-0.4.3
* Use ALTER in saved stored proc .sql files for easier manual use of the files.
* Handle CREATE or ALTER in files loaded from source control and applied to a database.

## release-0.4.2
* Added missing new line to end of sql file output. (For cleaner patches and less complaining from git).

## release-0.4.1
* Less strict stored procedure handling. Now copes with comments before the CREATE statement.

## release-0.4
* Corrected bug with parsing of -u and -p (you couldn't use them at all)
* Fixed sql server instance connection code (wasn't working at all).
* Made code for setting database properties on a connection a whole load easier to follow. Should be more robust and easier to use now.
* "Done" message when finished!
* Database writer now only updateds stored procs that have changed, meaning you can spot anything that's new in your db more easily.

## release-0.3

* Multi-schema disabled pending re-write
* New ability to write to database. Forces stored procs in a database to match file system. Risk of data loss! Take backups!
* New code is sql server specific.

## release-0.3.1
* bug fix - html gen was broken.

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

# Known issues

Other than items in the issue tracker, there is rudimentary support for splitting upgrade sql scripts into batches by the GO statement. This is prone to parsing errors as sqlHawk doesn't do full SQL parsing before splitting. See http://stackoverflow.com/questions/10734824/how-can-i-support-the-sql-go-statement-in-a-java-jtds-application and https://github.com/timabell/sqlHawk/issues/41 Post 0.6.1 scripts will be split only when GO is found on a line on its own, ignoring whitespace before and after, and case insensitive.