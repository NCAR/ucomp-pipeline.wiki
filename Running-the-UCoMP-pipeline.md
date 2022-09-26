### Configuration file

You always need a configuration file for running the pipeline. The configuration file specifies how the pipeline should be run, i.e., to specify paths, which actions to perform, etc. The configuration filename should be named `ucomp.FLAGS.cfg` and placed in the `config` directory of the installed pipeline. See `config/ucomp.spec.cfg` in the UCoMP pipeline repository for the definition of each possible option. You must change at least the paths in the configuration file in order to run the pipeline.

At HAO, to get started quickly, copy my `ucomp.template.cfg` in my ucomp-pipeline `config/` directory and modify the email address to your own. Then you can write your own config files that inherit from that config file, changing only what is necessary for the run. For example, the below is a config file that doesn't mask any of the GIF images it produces:

    [DEFAULT]
    suffix             : nomask

    [config]
    inherit            : ucomp.template.cfg

    [display]
    mask               : NO

It only needs to set the `SUFFIX` that is used to mark the output directories, indicate that it is inheriting form the `ucomp.templatee.cfg` file, and then modify any option it is actually changing, here `mask`.

### Running the pipeline

Running the pipeline requires a Python 3 installation with the `psutil` package installed (can be installed via `pip`) and IDL 8.2.3 or later.

Use the `ucomp` script in the `bin` directory of a *ucomp-pipeline* installation to run the pipeline. As stated above, you will need to have a valid and appropriately named configuration file.


### Reprocessing days

To run the pipeline for a day, or range of days, do something like the following:

    $ ucomp reprocess -f latest 20180702

where `latest` is the "FLAGS" portion of a configuration filename to be used for the run, i.e., the configuration file is named "ucomp.latest.cfg". To run the pipeline for multiple days, use "-" (for a range with the start date inclusive and the end date exclusive) and "," to combine dates, like:

    $ ucomp reprocess -f latest 20180601-20180701,20180704

which runs the pipeline for all of June 2018 plus 20180704 (but *not* 20180701).


### Producing a calibration for a day

To run the calibration for a day, or range of days, do something like the following:

    $ ucomp cal -f latest 20180702

where `reprocess` is the "FLAGS" portion of a configuration filename to be used for the run.


### Other actions

The `ucomp` command can do other tasks as well, with these other sub-commands:

- `list` to list the running UCoMP processes
- `validate` to validate previously processed dates
- `log` to display, and optionally filter, log output
- `end-of-day` (or `eod`) to run end-of-day pipeline
- `realtime` (or `rt`) to run realtime pipeline
- `calibration` (or `cal`) to create a calibration
- `reprocess` to reprocess date(s)
- `script` to run a given script on days
- `archive` to archive files to HPSS
- `simulate` to simulate realtime processing
