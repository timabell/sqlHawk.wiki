Plan for version scripting feature

# Objective

ability to run update scripts from source control on to bring production db up to date.

# Script naming

"nn_description.sql", where nn is an int with or without leading zeros

I recommend against leading zeros as as windows explorer etc are capable of recognising a leading digit and sorting correctly these days. would cause nasty jumps if you end up with 100 scripts and have started with 01.

# sql batches (GO)

GO batches will need to be supported to simplify development (otherwise developers might have to create multiple scripts)

# Tracking table

Table SqlHawk_UpgradeLog, which records ChangeId, date applied, script path that was run, and possibly extra description fields for the output of "git describe" or other comments.

The tool should be able to create the table if it's missing, but should by default fail if it's not there.

The tool should allow specifying an alternate name (in case there's a clash with an existing table.

* `UpgradeId int not null auto_increment,`  # simple primary key to see ordering easily
* `UpgradeDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,`   # when the individual script was applied, will be slightly different across the batch
* `Batch nvarchar(200),`   # some kind of user generated string that groups together a set of scripts in an upgrade into a single batch, e.g. the output of `git describe`, or a svn version number.
* `ScriptPath nvarchar(400),`   # which script was run, used to prevent scripts being run twice

# Branch handling

I've been giving some thought to how to handle multiple feature branches of development.

It is possible that two branches may be incompatible, for example if they both modify the same table using the temp-table/copy/drop method, then whoever runs second will fail due to altered schema, or worse still silently drop data. Having said that I don't want this tool to add unnecessary overhead for the case where two branches make independent changes.

The use of numbers should only be used to set the order that scripts run in. The tool should record the script path as the key of the list of scripts that have already been run in the metadata table, and check for any scripts that have not yet been run, running them in numbered path & filename order. Thus you could have the following script folder layout

* upgrade_scripts
  * _01_global.sql_
  * 01_feature_A
     * _01_new_table.sql_
     * _02_new_data.sql_
  * 02_feature_B
     * _01_some_other_table.sql_
     * _02_some_other_data.sql_
     * _03_modify_something_else.sql_
     * micro_change
         * _01_mini.sql_

These would be run in folder order then filename order, this way even if feature A is developed in a different branch to B, when they are merged there is no need to renumber the scripts. Starting at the root folder 

The risk of clashing changes needs more thought, but I'm thinking about before/after validation being the ideal solution (in conjunction with a C.I. environment, which is a given in my opinion).

# Validation of outcome

Ideally the sqlhawk should after running the scripts validate that the new schema exactly matches the expected schema.

# Notes

Developers need to be aware that scripts will never be run twice on the same database, so if a script has already been applied (say to the production database) then modifying that script will have no effect. Instead a new correction script will have to be written.

If you follow the recommended build process for test databases of repeatedly dropping, restoring from backup and applying outstanding scripts then modified scripts will be re-run on the test environment where they are a higher version than the backup copy of the database.