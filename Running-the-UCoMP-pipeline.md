## Building and installing the pipeline

### Requirements

* IDL 8.2.3 or later
* cmake 3.1.3 or later
* MySQL developer installation
* Python 3 or later

### Configuring your system

To configure the KCor pipeline for your system, do the following from the top-level of the pipeline source code (change the location of your IDL installation and the location where you want the pipeline to your needs):

    mkdir build
    cmake \
      -DCMAKE_INSTALL_PREFIX:PATH=~/software/ucomp-pipeline \
      -DIDL_ROOT_DIR:PATH=/opt/share/idl8.5/idl85 \
    ..

There are example configuration scripts, `linux_configure.sh` and `mac_configure.sh`, in the pipeline source code.


### Build and install

Next, run:

    cd build
    make install


## Configuration file

The UCoMP pipeline uses a configuration file to specify how the pipeline should be run, i.e., to specify paths, which actions to perform, etc. You always need a configuration file for running the pipeline. The configuration filename should be named `ucomp.FLAGS.cfg` and placed in the `config` directory of the installed pipeline. See `config/ucomp.spec.cfg` in the UCoMP pipeline repository for the definition of each possible option. You must change at least the paths in the configuration file in order to run the pipeline.


## Running the pipeline

Running the pipeline requires a Python 3 installation with the `psutil` package installed (can be installed via `pip`) and IDL 8.2.3 or later.

Use the `ucomp` script in the `bin` directory of a *ucomp-pipeline* installation to run the pipeline. As stated above, you will need to have a valid and appropriately named configuration file.


## Reprocessing days

To run the pipeline for a day, or range of days, do something like the following:

    $ ucomp reprocess -f reprocess 20180702

where `reprocess` is the "FLAGS" portion of a configuration filename to be used for the run. To run the pipeline for multiple days, use "-" (for a range with the start date inclusive and the end date exclusive) and "," to combine dates, like:

    $ ucomp reprocess -f reprocess 20180601-20180701,20180704

which runs the pipeline for all of June 2018 plus 20180704 (but *not* 20180701).


## Producing a calibration for a day

To run the calibration for a day, or range of days, do something like the following:

    $ ucomp cal -f reprocess 20180702

where `reprocess` is the "FLAGS" portion of a configuration filename to be used for the run.
