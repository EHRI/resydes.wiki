### Prerequisites

Resydes runs under **Python 3.4** and higher.

Resydes depends on the ehribranch-clone of the [resync library](https://github.com/resync/resync)

`# git clone -b ehribranch https://github.com/EHRI/resync.git`

### Installation

Clone `resydes` to your local git repository:

`# git clone https://github.com/EHRI/resydes.git`  

### The (usual) Python Miss Match

    # pip install requests
    # pip install django-tastypie
    # pip install python-dateutil

### Running from command line

A single test can be run from the command line:

    # cd resydes/des/test/
    # mkdir logs
    # PYTHONPATH=../../ python3 test_config.py

The main class `DesRunner` can be started from a Python3 console.

    # cd {your/git/repository/}resydes
    # python3
    ....
    >>> import sys
    >>> sys.path.append(".")
    >>> sys.path.append("../resync")
    >>> from des.desrunner import DesRunner
    >>> desrunner = DesRunner(config_filename="conf/config.txt")
    INFO     Started /../resydes/des/desrunner.py with pid 13668 [desrunner.py:54]
    INFO     Configured DesRunner from 'conf/config.txt' [desrunner.py:55]
    INFO     Configured logging from 'conf/logging.conf' [desrunner.py:56]
    INFO     Injected des.processor_listener.SitemapWriter [desrunner.py:66]

However the source distribution is not optimized to run from the command line. It is better to test and deploy from within an editor. Consult the documentation of your favorite editor on how to deploy a module (resydes) with dependencies on another module (resync).