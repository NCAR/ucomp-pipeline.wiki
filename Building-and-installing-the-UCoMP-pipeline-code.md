### Requirements

* IDL 8.2.3 or later (installed on all MLSO systems)
* cmake 3.1.3 or later (use `/home/mgalloy/software/bin/cmake` or build your own)
* MySQL developer installation (installed on mahi, ask CSMT if you need it installed somewhere else)
* Python 3 or later (use `/home/mgalloy/anaconda3/bin/python` or get your own Anaconda installation)

## Get the ucomp-pipeline code

Checkout the ucomp-pipeline code with:

    git clone https://github.com/NCAR/ucomp-pipeline.git

### Configuring your system

To configure the UCoMP pipeline for your system, do the following from the top-level of the pipeline source code (change the location of your IDL installation and the location where you want the pipeline to be installed to your needs):

    mkdir build
    /home/mgalloy/software/bin/cmake/cmake \
      -DCMAKE_INSTALL_PREFIX:PATH=~/software/ucomp-pipeline \
      -DIDL_ROOT_DIR:PATH=/opt/share/idl8.5/idl85 \
    ..

There is an example configuration script, `linux_configure`, in the pipeline source code which you can use to configure `ucomp-pipeline`.

You must have a Python 3 installation in your UNIX `PATH`. Add `/home/mgalloy/anaconda3/bin` to your `PATH` if you don't already have a Python 3.


### Build and install

Next, run:

    cd build
    make install

This will create the `ucomp` script in `~/software/ucomp-pipline/bin` that your can run. Put this directory in your `PATH` if you want to be able to run it regularly.
