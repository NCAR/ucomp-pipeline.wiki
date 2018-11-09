### Basics

1. Routines should fit on a screen.
2. Each routine should have a full doc header.
3. Outputs should be through return values or output keywords.


### Architecture

There are three users of the code in the pipeline:

1. the pipeline itself
2. ad hoc analysis users
3. the unit tests

A few basic principles to make using the pipeline code easier for each of the three users:

1. The calculations performed by the pipeline will be done by a set of simple (all input through arguments) routines. These routines will take only simple arrays and scalar parameters. They will return error codes and status, not log messages directly.
2. The higher-level routines, which will be passed the `run` object and use file objects to cache information about a given file, are only used by the pipeline itself, not ad hoc analysis users or the unit tests. These routines will send messages to the output log.


### Data

1. Do not change anything in the raw directory. Changing the raw directory means that raw data must be copied to run the pipeline, such as with the KCor pipeline. Locks and listings of previously processed files can be kept in the `process` directory. This allows the pipeline to run without creating a copy of the raw data, even including two instances of the pipeline to run on the same raw directory at the same time.
2. Keep all FITS keyword names, value specification, and comments in a template file. There will be separate files for primary header vs extension headers for each type of file written in the pipeline.


### Testing


### Config file

1. A config file is useful for specifying all the options required to run.
2. The default for each option will be what is used in production.
3. The production config file will be fairly short, only specifying paths.
4. Other runs' config file will just specify those same paths and any options that are different from the production.
5. There will be a section on each processing step with constants, options, locations, and diagnostics for that step.
6. The format of the config files (type and default value of each option) will be defined by a specification file. There will be a verification step before the run starts that verifies the config file against the specification file.


### Epochs file

1. A file containing all the instrument changes effecting data processing by date is very useful. This includes constants about the instrument which haven’t (yet) changed.
2. Sections of the file are titled by date/times and contain only the values that change in that epoch.
3. The format of the epoch file (type and default value of each option) will also be defined by a specification file and verified before the run starts.


### Logs

1. Detailed logs are very useful for diagnosing problems.
2. Logs should put stack traces and other information from crashes into the logs.
3. Each log message should be stamped with a date/time, level (critical, error, warning, informational, and debug), and routine it came from.
4. When filtered at the informational level, the logs should give a fairly concise summary of what the pipeline did.
5. When filtered at the warning level, the logs should list the problems the pipeline encountered in the data.
6. Critical and error log messages require the pipeline to be fixed to handle some unexpected input.
7. Warning messages should be minimal, so as not to overwhelm. If a particular warning occurs many times, it should be counted and only the summary set to warning (demote the individual warning messages to debug level).


### A run object

An object representing a run of the pipeline is useful. It is responsible for:

1. knowing the parameters of the run, i.e., the information available from the config file and the epochs file
2. doing setup for the run, i.e., setups the logs, creating directories, etc.


### Anti-patterns

1. Common blocks really are bad. Adding a variable to a common block that is used in a lot of routines requires checking each routine to see if a variable of that name is already used. A run object is better.