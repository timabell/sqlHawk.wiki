# Relevant links

Main project page: http://timabell.github.com/sqlHawk/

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
* http://stackoverflow.com/questions/461581/continuous-integration-keeping-the-test-db-schema-up-to-date
* http://stackoverflow.com/questions/988426/how-should-you-build-your-database-from-source-control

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
* http://www.innovartis.co.uk/products/products.aspx
* http://ready-roll.com/

## Other interwebs reading material
* http://www.codinghorror.com/blog/2008/02/get-your-database-under-version-control.html
* http://odetocode.com/blogs/scott/archive/2008/01/30/three-rules-for-database-work.aspx
* http://www.ssw.com.au/ssw/Standards/Rules/RulesToBetterSQLServerDatabases.aspx
* http://www.gsdesign.ro/blog/mysql-database-versioning-strategy/
* http://www.depesz.com/index.php/2010/08/22/versioning/
* http://thedailywtf.com/Articles/Database-Changes-Done-Right.aspx
* sql server snapshots http://blog.sqlauthority.com/2010/04/05/sql-server-2008-introduction-to-snapshot-database-restore-from-snapshot/ (could be useful for repeated deployments in a continuous integration (CI) environment)
* Presentation demonstrating schemaspy http://www.slideshare.net/junyuo/visualizing-a-database-structure-with-schemaspy
* http://tech.groups.yahoo.com/group/agileDatabases/

## Database Unit Testing
* http://www.dallaway.com/acad/dbunit.html
* http://www.theserverside.com/news/1363748/Manage-test-data-for-integration-tests-using-Spring-and-DBunit
* http://java-source.net/open-source/testing-tools
* http://www.agiledata.org/essays/databaseTesting.html