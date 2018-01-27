# Prerequisites

* [OpenDXL Python Client](https://github.com/opendxl/opendxl-client-python) library installed

* The [OpenDXL Python Client prerequisites](https://opendxl.github.io/opendxl-client-python/pydoc/installation.html) must be satisfied.

* Python 2.7.9 or higher installed within a Windows or Linux environment (Python 3 is not supported at this time).

* Python-libnmap installed within a Windows or Linux environment

    pip install python-libnmap

   You can look for more information in https://pypi.python.org/pypi/python-libnmap

* Nnmap tool installed within a Windows or Linux environment

   You can look for more information in <https://nmap.org/download.html>

   _Note:_ The environment variable "nmap" must be populated with the fully-qualified location of the Nmap 
   executable/binary. For windows operating system, this should be added into the PATH.


# Installation

This distribution contains a _lib_ sub-directory that includes the application library files.

Use _pip_ to automatically install the library:
    
    pip install dxlnmapservice-<version>-py2.7-none-any.whl

Or with:
    
    pip install dxlnmapservice-<version>.zip

As an alternative (without PIP), unpack the dxlnmapservice-<version>.zip (located in the lib folder) and run the setup
script:
    
    python setup.py install