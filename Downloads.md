Download SqlHawk here, and get the dependencies ready.

# Latest beta

* http://downloads.timwise.co.uk/sqlhawk/sqlHawk-release-0.7.4.jar - another release following major refactoring of config loader. fixed html output issue. 7x basic integration tests created and passed for mysql and mssql05-jtds
 * Html output has a bug generating diagrams on windows [issue #72](https://github.com/timabell/sqlHawk/issues/72), so for this use 0.7.1 instead

# Older releases

Use these if you find a problem with the latest, but be sure to [file a bug](https://github.com/timabell/sqlHawk/issues/new) first. Start with the newest and work backwards when looking for a release without a regression.

* http://downloads.timwise.co.uk/sqlhawk/sqlHawk-release-0.7.3.jar - major refactoring of config loader, ready for integration testing. Html output broken ([issue #70](https://github.com/timabell/sqlHawk/issues/70))
* http://downloads.timwise.co.uk/sqlhawk/sqlHawk-release-0.7.1.jar - re-read after script update, transaction around entire db-write
* http://downloads.timwise.co.uk/sqlhawk/sqlHawk-release-0.7.jar - support for view & function updates, better log output. See commit log for more details.
* http://downloads.timwise.co.uk/sqlhawk/sqlHawk-release-0.6.2.jar - predates a lot of recent refactoring, use if you have a major issue that the newer versions don't work for, but don't forget to file a bug so I can fix it.

## Release notes
_Detailed release notes:_ Each release is tagged in git and the tag is used for the build, so for detailed information on changes between release please clone the code repository and take a look at the commit log between tags.

# Dependencies

## Html output - dot

For the relationship graphs you will need the dot executable - http://graphviz.org/Download.php (which you can install through [NPackd](https://code.google.com/p/windows-package-manager/) if you like).

## Sql Server - jtds

To connect to Sql Server you will also need the jtds driver http://jtds.sourceforge.net/ (Direct download link: [jtds-1.2.5-dist.zip](http://downloads.sourceforge.net/project/jtds/jtds/1.2.5/jtds-1.2.5-dist.zip)), Extract this and place the contents in a new folder: "C:\Program Files\jtds-1.2.5\" (or adjust the example paths below). Specify the path of the jar in the command line as follows:

    java -jar sqlHawk.jar                                            ^
         --driver-path "C:\Program Files\jtds-1.2.5\jtds-1.2.5.jar"  ^
          ... etc

Single sign-on (--sso) for Sql Server additionally requires `ntlmauth.dll` which can be found in  jtds-1.2.5-dist\x86\SSO\ in the jtds zip (or the x64 path for 64bit Windows). Copy this file to `C:\Windows\System32\`