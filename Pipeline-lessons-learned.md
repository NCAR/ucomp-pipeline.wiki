### Basics

1. Routines should fit on a screen.


### Architecture

There are three users of the code in the pipeline:

1. the pipeline itself
2. ad hoc analysis users
3. the unit tests

A few basic principles to make using the pipeline code easier for each of the three users:

1. The calculations performed by the pipeline will be done by a set of simple (all input through arguments) routines.
2. The higher-level routines, which will be passed the `run` object and use file objects to cache information about a given file, are only used by the pipeline itself, not ad hoc analysis users or the unit tests.


### Data

1. Do not change the raw directory. Changing the raw directory means that raw data must be copied to run the pipeline, such as with the KCor pipeline. Locks and listings of previously processed files can be kept in the `process` directory.
2. Keep all FITS keyword names, value specification, and comments in a template file. There will be separate files for primary header vs extension headers for each type of file written in the pipeline.

### Testing


### Config file

- A config file is useful for all the options required to run.
- The default for each option will be what is used in production.
- The production config file will be fairly short, only specifying paths.
- Other runs will just specify what is different.
- There will be a section on each processing step with constants, options, locations, and diagnostics for that step.
- The format of the config files will be defined by a specification file. There will be a verification step before the run starts that verifies the config file against the specification file.


### Epochs file

- A file containing all the instrument changes effecting data processing by date is very useful.
- This would also contain constants which haven’t (yet) changed.

- Detailed logs are very useful for diagnosing problems.
- Logs should put stack traces and other information from crashes into the logs.
- Each log message should be stamped with a date/time, level (critical, error, warning, informational, and debug), and routine it came from.
- When filtered at the informational level, the logs should give a fairly concise summary of what the pipeline did.
- When filtered at the warning level, the logs should list the problems the pipeline encountered in the data.
- Critical and error log messages require the pipeline to be fixed to handle some unexpected input.
- Warning messages should be minimal, so as not to overwhelm. If a particular warning occurs many times, it should be counted and only the summary set to warning (demote the individual warning messages to debug level).


### Logs

- Detailed logs are very useful for diagnosing problems.
- Logs should put stack traces and other information from crashes into the logs.
- Each log message should be stamped with a date/time, level (critical, error, warning, informational, and debug), and routine it came from.
- When filtered at the informational level, the logs should give a fairly concise summary of what the pipeline did.
- When filtered at the warning level, the logs should list the problems the pipeline encountered in the data.
- Critical and error log messages require the pipeline to be fixed to handle some unexpected input.
- Warning messages should be minimal, so as not to overwhelm. If a particular warning occurs many times, it should be counted and only the summary set to warning (demote the individual warning messages to debug level).

### A run object

An object representing a run of the pipeline is useful. It is responsible for:

1. knowing the parameters of the run, i.e., the information available from the config file and the epochs file
2. doing setup for the run, i.e., setups the logs, creating directories, etc.


### Anti-patterns

- Common blocks really are bad. Adding a variable to a common block that is used in a lot of routines requires checking each routine to see if a variable of that name is already used. A run object is better.
