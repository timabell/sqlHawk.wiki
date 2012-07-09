Usage (for release-0.7.4 2012-06-15):

	java -jar sqlHawk.jar [--help] [--log-level <log-level>] [--disable-tables]
	[--disable-views] [--db-help] [(-t|--db-type) <db-type>] [(-h|--host) <host>]
	[--port <port>] [(-u|--user) <user>] [--sso] [--pfp] [(-p|--password)
	<password>] [(-d|--database) <database>] [(-s|--schema) <schema>] [--schemas
	<schemas>] [--driver-path <driver-path>] [--connection-options-file
	<connection-options-file>] [--connection-options
	connection-options1,connection-options2,...,connection-optionsN ]
	[--database-instance <database-instance>] [--database-input] [--max-threads
	<max-threads>] [--column-exclusion-pattern <column-exclusion-pattern>]
	[--indirect-column-exclusion-pattern <indirect-column-exclusion-pattern>]
	[--table-inclusion-pattern <table-inclusion-pattern>] [--table-exclusion-pattern
	<table-exclusion-pattern>] [--procedure-inclusion-pattern
	<procedure-inclusion-pattern>] [--procedure-exclusion-pattern
	<procedure-exclusion-pattern>] [--guess-relationships] [--no-schema] [--all]
	[--schema-spec <schema-spec>] [--rails] [--disable-row-counts] [--scm-input]
	[--target-path <target-path>] [--html-output] [--html-comments] [--graphviz-path
	<graphviz-path>] [--diagram-font <diagram-font>] [--diagram-font-size
	<diagram-font-size>] [--high-quality] [--renderer <renderer>] [--css <css>]
	[--charset <charset>] [--schema-description <schema-description>] [--rankdirbug]
	[--compact-relationship-diagram] [--scm-output] [--xml-output]
	[--ordering-output] [--initialize-tracking] [--database-output] [--dry-run]
	[--force] [--upgrade-batch <upgrade-batch>] [--metadata-path <metadata-path>]

	Maps sql schema to and from file formats.


	[--help]
		Prints this help message.

	[--log-level <log-level>]
		Set the level of logging to perform. The available levels in ascending
		order of verbosity are: severe, warning, info, config, fine, finer,
		finest

	[--disable-tables]
		Disables read and output of table details.

	[--disable-views]
		Disables read and output of view details.

	[--db-help]
		Show database specific usage information.

	[(-t|--db-type) <db-type>]

	[(-h|--host) <host>]

	[--port <port>]

	[(-u|--user) <user>]
		Username to use when connecting to the database.

	[--sso]
		Use single-signon when connecting to the database.

	[--pfp]
		Prompt For Password to use when connecting to the database.

	[(-p|--password) <password>]
		Password to use when connecting to the database.

	[(-d|--database) <database>]
		Name of the database to connect to.

	[(-s|--schema) <schema>]
		Name of the schema to use/analyse.

	[--schemas <schemas>]
		Names of multiple schemas to use/analyse.

	[--driver-path <driver-path>]
		Path to look for database driver jars.

	[--connection-options-file <connection-options-file>]
		File containing a set of extra options to pass to the database driver.

	[--connection-options connection-options1,connection-options2,...,connection-optionsN ]
		Set of extra options to pass to the database driver. Format of this
		option is --connection-options property1:value1,property2:value2...

	[--database-instance <database-instance>]
		Sql server instance to connect to. If you want to use this then you need
		to use the db-type 'mssql-jtds-instance'

	[--database-input]
		Read schema information from a database / dbms.

	[--max-threads <max-threads>]
		Set a limit the number of threads used to connect to the database. The
		default is 1. Set to -1 for no limit.

	[--column-exclusion-pattern <column-exclusion-pattern>]
		Set the columns to exclude from all relationship diagrams. Regular
		expression of the columns to exclude. (default: [^.])

	[--indirect-column-exclusion-pattern <indirect-column-exclusion-pattern>]
		Set the columns to exclude from relationship diagrams where the
		specified columns aren't directly referenced by the focal table. Regular
		expression of the columns to exclude. (default: [^.])

	[--table-inclusion-pattern <table-inclusion-pattern>]
		Set the tables to include in analysis. Regular expression for matching
		table names. By default everything is included. (default: .*)

	[--table-exclusion-pattern <table-exclusion-pattern>]
		Set the tables to exclude from analysis. Regular expression for matching
		table names. (default: )

	[--procedure-inclusion-pattern <procedure-inclusion-pattern>]
		Set the procedures to include in analysis. Regular expression for
		matching procedure names. By default everything is included. (default:
		.*)

	[--procedure-exclusion-pattern <procedure-exclusion-pattern>]
		Set the procedures to exclude from analysis. Regular expression for
		matching procedure names. (default: )

	[--guess-relationships]
		Guess the relationships between tables based on matches of column name &
		type. Use if you database has names like CustomerId for the PK of one
		table (Customer) and the matching field in a child table
		(Order.CustomerId) but doesn't have foreign keys constraints defined.

	[--no-schema]
		Some databases types (e.g. older versions of Informix) don't really have
		the concept of a schema but still return true from
		'supportsSchemasInTableDefinitions()'. This option lets you ignore that
		and treat all the tables as if they were in one flat namespace.

	[--all]
		Output all the available schemas

	[--schema-spec <schema-spec>]
		When -all is specified then this is the regular expression that
		determines which schemas to evaluate.

	[--rails]
		Look for Ruby on Rails-based naming conventions in relationships between
		logical foreign keys and primary keys. Basically all tables have a
		primary key named 'ID'. All tables are named plural names. The columns
		that logically reference that 'ID' are the singular form of the table
		name suffixed with '_ID'.

	[--disable-row-counts]
		Disables read and output of current row count of each table.

	[--scm-input]
		Read schema information from source control files.

	[--target-path <target-path>]
		Sets the folder where generated files will be put or read from. The
		folder will be created if missing for write operations.

	[--html-output]
		Generate sqlHawk style html documentation.

	[--html-comments]
		If this is set then raw html in comments will be allowed to pass through
		unencoded, otherwise html content will be encoded.

	[--graphviz-path <graphviz-path>]
		Path to graphviz binaries. Used to find the 'dot' executable used to
		generate ER diagrams. If not specified then the program expects to find
		Graphviz's bin directory on the PATH.

	[--diagram-font <diagram-font>]
		An alternate font name to use within diagram images. The default is
		'Helvetica'.

	[--diagram-font-size <diagram-font-size>]
		An alternate font size to use within diagram images. The default is 11.
		(default: 11)

	[--high-quality]
		Use a high quality 'dot' renderer. Higher quality output takes longer to
		generate and results in significantly larger image files (which take
		longer to download / display), but it generally looks better.

	[--renderer <renderer>]
		Set the renderer to use for the -Tpng[:renderer[:formatter]] dot option
		as specified at http://www.graphviz.org/doc/info/command.html Note that
		the leading ':' is required while :formatter is optional. The default
		renderer is typically GD. Note that using the high-quality option is the
		preferred approach over using this option.

	[--css <css>]
		The filename of an alternative cascading style sheet to use in generated
		html. Note that this file is parsed and used to determine
		characteristics of the generated diagrams, so it must contain specific
		settings that are documented within sqlHawk.css. (default: sqlHawk.css)

	[--charset <charset>]
		The character set to use within HTML pages. Default is 'ISO-8859-1').

	[--schema-description <schema-description>]
		Description of schema that gets display on main html pages.

	[--rankdirbug]
		Don't use this unless absolutely necessary as it screws up the layout.
		Changes dot's rank direction rankdir to right-to-left (RL). See
		http://www.graphviz.org/doc/info/attrs.html#d:rankdir

	[--compact-relationship-diagram]
		Switches dot to compact relationship diagrams. Use if generating
		diagrams for large numbers of tables (suggested for >300)

	[--scm-output]
		Generate output suitable for storing in source control.

	[--xml-output]
		Generate file(s) containing xml representation of a schema

	[--ordering-output]
		Generate text files containing read/write order of tables that will work
		give current constraints. Useful for creating insert/delete scripts.

	[--initialize-tracking]
		Creates the tracking table 'SqlHawk_UpgradeLog' that SqlHawk uses to
		determine if upgrade scripts have already been run.

	[--database-output]
		Write schema to a database / dbms. RISK OF DATA LOSS! TAKE BACKUPS
		FIRST!

	[--dry-run]
		Dry run. Don't actually write changes to the database.

	[--force]
		Update stored procedures, views and functions even if they don't appear
		different. This will allow you to revalidate these against the latest
		schema Recommended for use on continuous integration builds.

	[--upgrade-batch <upgrade-batch>]
		When running upgrade scripts this will if set be added to the upgrade
		log to group together a set of scripts into a single batch. Suggested
		examples: the output of git describe, or an svn version number. This is
		to help track down the source of changes.

	[--metadata-path <metadata-path>]
		Meta files are XML-based files that provide additional metadata about
		the schema being evaluated. Use this option to specify either the name
		of an individual XML file or the directory that contains meta files. If
		a directory is specified then it is expected to contain files matching
		the pattern [schema].meta.xml. For databases that don't have schema
		substitute [schema] with [database].