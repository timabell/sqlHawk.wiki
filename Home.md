All about SqlHawk

# About

Sql Hawk is tool for source controlling, migrating and documenting database schemas.

It is a fork of [SchemaSpy](http://schemaspy.sourceforge.net/) (a sql documenting tool) aimed at providing the ability to source control schema information and apply change scripts.

Note in original schemaspy tracker: https://sourceforge.net/tracker/index.php?func=detail&aid=3051411&group_id=137197&atid=737990

# More

* [Project page](http://timabell.github.com/sqlHawk)
* [[Downloads]]
* [[Usage instructions]]
* [[Information For Contributors]]
* [[sqlHawk command line reference]]
* [[sqlHawk scripted versions (feature planning)]]
* [[Using sqlHawk for database versioning]]

# Known issues

Other than items in the issue tracker, there is rudimentary support for splitting upgrade sql scripts into batches by the GO statement. This is prone to parsing errors as sqlHawk doesn't do full SQL parsing before splitting. See http://stackoverflow.com/questions/10734824/how-can-i-support-the-sql-go-statement-in-a-java-jtds-application and https://github.com/timabell/sqlHawk/issues/41 Post 0.6.1 scripts will be split only when GO is found on a line on its own, ignoring whitespace before and after, and case insensitive.