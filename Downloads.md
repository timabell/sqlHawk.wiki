Download SqlHawk here, and get the dependencies ready.
 
# Latest release (recommended)

* http://downloads.timwise.co.uk/sqlhawk/sqlHawk-release-0.6.2.jar - transactions for scripted updates, work on console output, reasonable batch splitter

# "Stable" release

* http://downloads.timwise.co.uk/sqlhawk/sqlHawk-release-0.6.jar - the first release to support running upgrade scripts. Use this as a fallback if you have a problem with the latest release

# Beta release

* http://downloads.timwise.co.uk/sqlhawk/sqlHawk-release-0.7.jar - almost completely untested, but supports read/write of views and functions, plus a load of other changes

# Dependencies

For sql server you will also need the jtds driver http://jtds.sourceforge.net/which you then specify the path of the jar in the command line. (Direct link:
[jtds-1.2.5-dist.zip](http://downloads.sourceforge.net/project/jtds/jtds/1.2.5/jtds-1.2.5-dist.zip)), Extract this and place the contents in a new folder: "C:\Program Files\jtds-1.2.5\" (or adjust the example paths below).

For the relationship graphs you will need the dot executable - http://graphviz.org/Download.php (which you can install through [NPackd](https://code.google.com/p/windows-package-manager/) if you like).

Single sign-on (--sso) for sql server requires ntlmauth.dll from jtds-1.2.5-dist\x86\SSO\ in the jtds zip (or the x64 version). Copy this to the same folder as sqlHawk.jar for this to work.