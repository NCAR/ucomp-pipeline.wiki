### Requirements

* IDL 8.2.3 or later (installed on all MLSO systems)
* cmake 3.1.3 or later (use `/home/mgalloy/software/bin/cmake` or build your own)
* MySQL developer installation (installed on mahi, ask CSMT if you need it installed somewhere else)
* Python 3 or later (use `/home/mgalloy/anaconda3/bin/python` or get your own Anaconda installation)

### Configuring your system

To configure the KCor pipeline for your system, do the following from the top-level of the pipeline source code (change the location of your IDL installation and the location where you want the pipeline to be installed to your needs):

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
