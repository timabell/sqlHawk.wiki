Plan for version scripting feature

# Objective

ability to run update scripts from source control on to bring production db up to date.

# Script naming

"version.sql", where version is an int. i.e. 1.sql, 2.sql, 3.sql etc

Why not "version - description.sql" - because then two people can create different scripts for the same revision number and not realise. single digit naming will force a clash in source control when the two developers attempt to merge their branches where they have both added the same file.

Why not "001.sql"? - because windows explorer etc are capable of recognising a leading digit and sorting correctly these days. would also defeat the above.

The tool should enforce script names, and fail if any scripts don't fit the pattern.

GO batches will need to be supported to simplify development (otherwise developers might have to create multiple scripts)

# Naming Variations

It might be nice to support variations on the above strict policy in order to allow people who have an existing script system the ability to use sqlHawk without having to throw away what they have now. Would need to define what variations are supported and how it would work. Perhaps potential users could feed back their current systems.

# Tracking table

Could be as simple as a table called "version" with an single row and single integer column that records the current db version.

Better version would be to have table versionLog, which records changeid, date applied, new version (int), and possibly an extra description fields for the output of "git describe".

The tool should be able to create the table if it's missing, but should by default fail if it's not there.

The tool should allow specifying an alternate name (in case there's a clash with an existing table.

# Branch handling

I've been giving some thought to how to handle multiple feature branches of development as this conflicts directly with strictly numbered script filenames and matching db version info.

It is possible that two branches may be incompatible, for example if they both modify the same table using the temp-table/copy/drop method, then whoever runs second will fail due to altered schema, or worse still silently drop data. Having said that I don't want this tool to add unnecessary overhead for the case where two branches make independent changes.

I think (as proved by svn vs git) that using numbers for a version does not work for multiple branches, therefore the use of numbers should only be used to set the order that scripts run in. The tool should record the script path as the key of the list of scripts that have already been run in the metadata table, and check for any scripts that have not yet been run, running them in numbered path & filename order. Thus you could have the following script folder layout

* upgrade_scripts
  * 01_feature_A
     * 01_new_table.sql
     * 02_new_data.sql
  * 02_feature_B
     * 01_some_other_table.sql
     * 02_some_other_data.sql
     * 03_modify_something_else.sql

These would be run in folder order then filename order, this way even if feature A is developed in a different branch to B, when they are merged there is no need to renumber the scripts.

The risk of clashing changes needs more thought, but I'm thinking about before/after validation being the ideal solution (in conjunction with a C.I. environment, which is a given in my opinion).

# Validation of outcome

Ideally the sqlhawk should after running the scripts validate that the new schema exactly matches the expected schema.

# Notes

Developers need to be aware that scripts will never be run twice on the same database, so if a script has already been applies (say to the production database) then modifying that script will have no effect. Instead a new correction script will have to be written.

If you follow the recommended build process for test databases of repeatedly dropping, restoring from backup and applying outstanding scripts then modified scripts will be re-run on the test environment where they are a higher version than the backup copy of the database.