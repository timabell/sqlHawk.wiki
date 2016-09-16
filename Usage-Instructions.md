How to use SqlHawk

# Usage

Command line argument information can be found by running the jar with --help.

See also [sqlHawk command line reference](wiki/sqlHawk-command-line-reference) on this wiki (copied verbatim from the command line output)

[Using sqlHawk for database versioning](Using-sqlHawk-for-database-versioning)

You should also read the [[scripted upgrades]] page

For a real-world example you can take a look at this set of batch scripts that were used to run SqlHawk https://gist.github.com/timabell/3164291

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
        --graphviz-path "C:\Program Files (x86)\Graphviz\\"

* extra slash at end due to bug in arg parser - https://github.com/timabell/sqlHawk/issues/72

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

# Things to watch out for

## Alter/create replacement
SqlHawk uses a standard string replace for changing ALTER to CREATE and vice-versa when handling stored procedure definitionas. SqlHawk looks for the first one at the start of a line so it is possible to trip it up with a comment.

## SSO
Single sign-on (`--sso`) for Sql Server requires `ntlmauth.dll` from `jtds-1.2.5-dist\x86\SSO\` in the jtds zip (or `jtds-1.2.5-dist\x64\SSO\` if you are on a 64-bit OS). Copy the relevant dll to `c:\windows\system32\` for SSO to work.

## Batch splitting
There is rudimentary support for splitting upgrade sql scripts into batches by the GO statement. This is prone to parsing errors as sqlHawk doesn't do full SQL parsing before splitting. See http://stackoverflow.com/questions/10734824/how-can-i-support-the-sql-go-statement-in-a-java-jtds-application and https://github.com/timabell/sqlHawk/issues/41 Post 0.6.1 scripts will be split only when GO is found on a line on its own, ignoring whitespace before and after, and case insensitive.

## Upgrade Scripts

SqlHawk uses the filenames & paths of the upgrade scripts to detect what has already been run. If you were to rename a file and run SqlHawk again it will attempt to re-run the script (as it looks new from SqlHawk's point of view). So basically don't do rename scripts after they have been run against your live database! It is however safe to delete scripts once they have been run.