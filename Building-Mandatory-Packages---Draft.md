# Building Mandatory Packages

You must build the following mandatory packages if you want to install other packages: 

* [conda-build](https://github.com/conda/conda-build)    (2.1.16)
* [OpenSSL](https://github.com/openssl/openssl)          (1.0.2l)
* [Python](https://www.python.org/)                      (2.7.13, 3.5.3, 3.6.1)
* [readline](https://cnswww.cns.cwru.edu/php/chet/readline/rltop.html) (6.2)
* [SQLite](https://www.sqlite.org/)                      (3.9.2)
* [zlib](https://zlib.net/)                              (1.2.11)
* [tk](http://www.tcl.tk/)                               (8.5.19)
* [pip](https://pypi.python.org/pypi/pip)                (9.0.1)
* [wheel](https://pypi.python.org/pypi/wheel)            (0.30.0a0)
* [setuptools](https://pypi.python.org/pypi/setuptools)  (27.2.0) 
* [NumPy](http://www.numpy.org/)                         (1.13.0)

The instructions to build the packages are based on the Ubuntu (16.04) distribution. 

_**Notes:**_

* _The procedures that are documented here use the basic conda-build functionality. For more information about advanced conda-builds, see the official documentation at https://conda.io/docs/building/build.html._

* _Complete the procedures by using a user role with standard permissions, unless otherwise specified._

* _The `/<source_root>/` directory that is mentioned in the procedures is a temporary writable directory. You can place the directory at any location that you want._

## 1. Installing the conda-build package

Complete the following steps to install the conda-build package:

1. Run the following command to disable a link error in the `link.py` file:
   
   ```shell
   vim /<source_root>/miniconda3/lib/python3.6/site-packages/conda/core/link.py
   ```
   
   ```diff
   @@ -513,7 +513,7 @@ def run_script(prefix, dist, action='post-link', env_prefix=None):
                    ==> script messages <==
                    %s
                    """) % (action, dist, path, m or "<None>")
   -            raise LinkError(message)
   +            # raise LinkError(message)
                else:
                log.warn("%s script failed for package %s\n"
                      "consider notifying the package maintainer", action, dist)
   ```

2. Run the following command to install the conda-build package:
   
   ```shell
   conda install conda-build=2.1.16
   ```

3. Run the following command to replace the Python binary file:
   
   ```shell
   cp /<source_root>/Python-3.6.1/python /<source_root>/miniconda3/bin/python
   ```

4. To verify that the conda-build package is installed, run the following commands to view its Help and version number:
   
   ```shell
   conda build -h
   conda build -V
   ```

## 2. Building and installing the OpenSSL package

Complete the following steps to build and install the OpenSSL package:

1. Create the following directory for the recipe:
   
   ```shell
   mkdir openssl
   cd openssl
   ```

2. Create a `meta.yaml` file by referring to the following example:
   
   **Note:** The example uses version `1.0.2l` of OpenSSL. To use another version of OpenSSL, you must modify the `package version`, the `source fn`, and the `source URL` fields in the following example.
   
   ```shell
   vim meta.yaml
   ```
   
   ```YAML
   package:
     name: openssl
     version: 1.0.2l
   
   source:
     fn: OpenSSL_1_0_2l.tar.gz
     url: https://github.com/openssl/openssl/archive/OpenSSL_1_0_2l.tar.gz
   
   test:
   commands:
     - openssl version
   ```
  
3. Run the following command to create a `build.sh` file:
   
   **Note:** $PREFIX is set automatically during the build process.
   
   ```shell
   vim build.sh
   ```
   
   ```sh
   ./config --prefix=$PREFIX
   make
   make test
   make install
   ```

4. Run the following command to build the package:
   
   ```shell
   conda build .
   ```

5. Run the following command to check whether OpenSSL is built and stored in the local channel:
   
   ```shell
   conda search openssl
   ```

6. Run the following command to install OpenSSL to the Anaconda root environment:
   
   ```shell
   conda install openssl
   ```

7. Run and test the OpenSSL installation:
   
   ```shell
   $ which openssl
   /<source_root>/miniconda3/bin/openssl
   $ openssl version
   OpenSSL 1.0.2l  25 May 2017
   $ openssl
   OpenSSL>
   ```

## 3. Building the readline, sqlite, xz, and zlib packages

Complete the following steps to build the readline, sqlite, xz, and zlib packages:

1. Run the following command to clone conda-recipes:
   
   ```shell
   git clone https://github.com/conda/conda-recipes
   cd conda-recipes
   cp -r readline sqlite xz zlib ..
   cd ..
   ```

2.  Edit the `readline/meta.yaml` file:
    
    ```shell
    vim readline/meta.yaml
    ```
    ```diff
    @@ -6,18 +6,9 @@ source:
       fn: readline-6.2.tar.gz
       url: http://ftp.gnu.org/gnu/readline/readline-6.2.tar.gz
       md5: 67948acb2ca081f23359d0256e9a271c
    -  patches:
    -    - tpn.patch
    -    - stop-completion-from-appending-space.patch
    -
    -requirements:
       -  build:
       -    - ncurses >=5.9 10
       -  run:
       -    - ncurses >=5.9 10
       
        build:
       -  number: 3
       +  number: 2

        about:
        home: http://cnswww.cns.cwru.edu/php/chet/readline/rltop.html
     ```

3. Edit the `zlib/meta.yaml` file:
   
   ```shell
   vim zlib/meta.yaml
   ```
   ```diff
   @@ -1,11 +1,11 @@
    package:
      name: zlib
   -  version: 1.2.8
   +  version: 1.2.11
   
   source:
   -  fn: zlib-1.2.8.tar.gz
   -  url: http://zlib.net/zlib-1.2.8.tar.gz
   -  md5: 44d667c142d7cda120332623eab69f40
   +  fn: zlib-1.2.11.tar.gz
   +  url: https://www.zlib.net/zlib-1.2.11.tar.gz
   +  sha256: c3e5e9fdd5004dcb542feda5ee4f0ff0744628baf8ed2dd5d66f8ca1197cb1a1
   
   build:
     number: 1
   ```
   
   **Note:** To update the packages to use their latest versions, you must modify the `<package>/meta.yaml` file of each package to use its latest source code URL, md5 value, version, and file name. You can get the latest URL, md5, version, and file name information from the home page of each package.   

4. Run the following commands to build the packages:
   
   ```shell
   conda build readline 
   conda build sqlite
   conda build xz
   conda build zlib
   ```

## 4. Building the tk package

Complete the following steps to build the tk package:

1. Run the following commands to create a `meta.yaml` file:
   
   ```shell
   mkdir tk
   vim tk/meta.yaml
   ```
   ```YAML
   package:
     name: tk
     version: 8.5.19
   
   source:
     url: https://prdownloads.sourceforge.net/tcl/tcl8.5.19-src.tar.gz
   
   test:
     command:
       - tclsh8.5 -h
       - wish8.5 -h
   ```
2. Run the following commands to create a `build.sh` file:
   
   ```shell
   vim tk/build.sh
   ```
   ```shell
   cd unix
   ./configure --prefix=$PREFIX
   make
   make test
   make install
   ```
3. Run the following command to build the tk package:
   
   ```shell
   conda build tk
   ```

## 5. Building the system package

Complete the following steps to build the system package:

1. Run the following commands to create a `meta.yaml` file:
   
   **Note:** You do not need to create a `build.sh` file.
   
   ```shell
   mkdir system
   vim system/meta.yaml
   ```
   ```YAML
   package:
     name: system
     version: 5.8
   
   build:
     number: 2
   ```

2. Run the following command to build the system package:
   
   ```shell
   conda build system
   ```

## 6. Building and installing the Python 3.6 package

**Note:** Miniconda 3 depends on Python 3.6. Therefore, you must build and reinstall the Python 3.6 package.

Complete the following steps to create the Python 3.6 recipe:

1. Run the following command to copy the Python 3.6 recipe:
   
   ```shell
   cp -r conda-recipes/python/python-3.5 python-3.6
   ```
2. Go to https://www.python.org/downloads/source/, and find the version of Python that is required and verified on IBM Linux z Systems. To check the availability of Python versions, see [Building Python](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python). 

3. Make a note of the version number, the URL for tgz tarball, and the MD5 value of the Python 3.6 package. You need this information to update the `meta.yaml` file.  

4. Run the following commands to create a `meta.yaml` file, and add some tests to it: 

   **Note:** These instructions use Python version 3.6.1 as an example. 
   
   ```shell
   vim python-3.6/meta.yaml
   ```
   ```diff
   @@ -1,11 +1,11 @@
   package:
     name: python
   -  version: 3.5.0b4
   +  version: 3.6.1
   
   source:
   -  fn: Python-3.5.0b4.tar.xz
   -  url: https://www.python.org/ftp/python/3.5.0/Python-3.5.0b4.tar.xz
   -  md5: 17a44df9ec94cfb00cad7c57256d4208
   +  fn: Python-3.6.1.tgz
   +  url: https://www.python.org/ftp/python/3.6.1/Python-3.6.1.tgz
   +  md5: 2d0fc9f3a5940707590e07f03ecb08b9
   
   build:
     no_link: bin/python
   @@ -37,6 +37,56 @@ test:
        - pydoc -h
        - python3-config --help   [unix]
   
   +  imports:
   +    - platform
   +    - os
   +    - sys
   +    - subprocess
   +    - _bisect
   +    - _codecs_cn
   +    - _codecs_hk
   +    - _codecs_iso2022
   +    - _codecs_jp
   +    - _codecs_kr
   +    - _codecs_tw
   +    - _collections
   +    - _csv
   +    - _ctypes
   +    - _ctypes_test
   +    - _elementtree
   +    - _functools
   +    - _hashlib
   +    - _heapq
   +    - _io
   +    - _json
   +    - _locale
   +    - _lsprof
   +    - _multibytecodec
   +    - _multiprocessing
   +    - _pickle
   +    - _random
   +    - _socket
   +    - _sqlite3
   +    - _ssl
   +    - _struct
   +    - _testcapi
   +    - array
   +    - audioop
   +    - binascii
   +    - bz2
   +    - cmath
   +    - datetime
   +    - itertools
   +    - math
   +    - mmap
   +    - operator
   +    - parser
   +    - pyexpat
   +    - select
   +    - time
   +    - unicodedata
   +    - zlib
   +
   about:
     home: http://www.python.org/
     license: PSF
   ```
5. In the `build.sh` file, change the version number from 3.5 to 3.6:
   
   ```shell
   vim python-3.6/build.sh
   ```
   
   ```diff
   @@ -3,5 +3,5 @@ make -j 8
   make install
   
   cd $PREFIX/bin
   -ln -s python3.5 python
   -ln -s pydoc3.5 pydoc
   +ln -s python3.6 python
   +ln -s pydoc3.6 pydoc
   ```

6. Run the following command to build the Python package:
   
   ```shell
   conda build python-3.6 --python 3.6
   ```

7. Run the following command to install the Python 3.6 package in the Anaconda root environment:
   
   **Note:**  Regardless of the Python version that you want to use in the virtual environments, you must install Python 3.6 in the Anaconda root environment as Miniconda 3 depends on Python 3.6.
    
   ```shell
   conda install python=3.6
   ```

8. Run and test Python 3.6 in the root environment.
    
   ```shell
   $ which python
   /<source_root>/miniconda3/bin/python
   $ python
   Python 3.6.1 (default, Jun 29 2017, 15:14:58)
   [GCC 5.4.0 20160609] on linux
   Type "help", "copyright", "credits" or "license" for more information.
   >>>
   ```

### 6.1 Testing Python 3.6 in virtual environments

Complete the following steps to test Python in the virtual environments:

1. Run the following command to create a new environment with Python 3.6 that you built in the earlier section:
   
   ```shell
   conda create --name <python-3.6_env> python=3.6
   ```

2. Run the following command to activate the environment:
   
   ```shell
   source activate <python-3.6_env>
   ```

3. Run and test Python 3.6:
   
   ```shell
   (<python-3.6_env>) $ which python
   /<source_root>/miniconda3/envs/<python-3.6_env>/bin/python
   (<python-3.6_env>) $ python
   Python 3.6.1 (default, Jun 29 2017, 14:54:00)
   [GCC 5.4.0 20160609] on linux2
   Type "help", "copyright", "credits" or "license" for more information.
   >>>
   ```

4. Run the following command to deactivate the environment:
   
   ```shell
   source deactivate
   ```

### 6.2 Building and installing the essential Python 3.6 packages

Complete the following steps to build and install the packages that are essential for the Python 3.6 package:

1. Run the following commands to create a directory to store all the recipes:
   
   ```
   mkdir 36_recipes
   cd 36_recipes
   ```

2. Complete the following steps to install the packages that are essential for the Python 3.6 package:

 |  Sr. no.| Step                                       | Reference topic                                              |
 | --------|:-------------------------------------------|:-------------------------------------------------------------|  
 | 1.      | Build the setuptools package               | [Building and installing the setuptools package for Python 3.6](https://github.com/aborkar-ibm/test/wiki/Building-Mandatory-Packages---Draft#621-building-and-installing-the-setuptools-package-for-python-36)|
 | 2.      | Build the pip package and its dependencies | [Building and installing the pip package and its dependencies for Python 3.6](https://github.com/aborkar-ibm/test/wiki/Building-Mandatory-Packages---Draft#622-building-and-installing-the-pip-package-and-its-dependencies-for-python-36)|
 | 3.      | Build the NumPy package                    | [Building and installing the NumPy package for Python 3.6](https://github.com/aborkar-ibm/test/wiki/Building-Mandatory-Packages---Draft#623-building-and-installing-the-numpy-package-for-python-36) | 

3. After you build and install all the essential packages, run the following command to go to the `/<source_root>/` directory:
   
   ```shell
   cd ..
   ```

#### 6.2.1 Building and installing the setuptools package for Python 3.6       
        
Complete the following steps to build and install the setuptools package:
               
1. Run the following commands to install the Anaconda setuptools package:
    
   ```shell
   conda create -n temp_env python=3.6
   source activate temp_env
   conda install setuptools=27.2.0
   source deactivate
   ```
 
2. Run the following command to copy the package to a local repository, and update the repository index:
    
   ```shell
   cp /<source_root>/miniconda3/pkgs/setuptools-27.2.0-py36_0.tar.bz2 /<source_root>/miniconda3/conda-bld/linux-64/
   conda index /<source_root>/miniconda3/conda-bld/linux-64/
   ```
 
3. Run the following command to install the setuptools package in the Anaconda root environment:
    
   ```shell
   conda install setuptools
   ``` 
    
#### 6.2.2 Building and installing the pip package and its dependencies for Python 3.6
 
Complete the following steps to build and install the pip package and its dependencies:
    
1. Run the following commands to build the wheel package: 
   
   ```shell
   conda skeleton pypi wheel
   conda build wheel --python 3.6
   ```

2. Run the following commands to build the other dependencies:
   
   ```shell
   conda skeleton pypi scripttest
   conda skeleton pypi mock
   conda skeleton pypi pretend
   conda build scripttest mock pretent --python 3.6
   ```

3. Run the following commands to create and modify the recipe:
   
   ```shell
   conda skeleton pypi pip
   vim pip/meta.yaml
   ```
   ```diff
   @@ -12,7 +12,7 @@ source:
    
    build:
      # noarch: python
    -  # preserve_egg_dir: True
    +  preserve_egg_dir: True
       entry_points:
         # Put any entry points (scripts to be generated automatically) here. The
         # syntax is module:function.  For example
   ```

4. Run the following commands to add the wheel package to requirements:
   
   ```shell
   vim pip/meta.yaml
   ```
   ```diff
   @@ -36,6 +36,7 @@ requirements:
      
      run:
        - python
   +    - wheel
   
   test:
     # Python imports
   ```

5. Run the following command to build the pip package:
   
   ```shell
   conda build pip --python 3.6
   ```

6. Run the following command to install the pip package in the Anaconda root environment:
   
   ```shell
   conda install pip
   ```

#### 6.2.3 Building and installing the NumPy package for Python 3.6

Complete the following steps to build and install the NumPy package:

1. Run the following commands to disable the installation check in the `pypi.py` file:
   
   ```shell
   vim /<source_root>/miniconda3/lib/python3.6/site-packages/conda_build/skeletons/pypi.py
   ```
   
   ```diff
   @@ -948,8 +948,8 @@ def get_pkginfo(package, filename, pypiurl, md5, python_version, extra_specs, co
            print("working in %s" % tempdir)
            src_dir = get_dir(tempdir)
            # TODO: find args parameters needed by run_setuppy
   -        run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
   -                    setup_options=setup_options)
   +        #run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
   +        #            setup_options=setup_options)
            try:
                with open(join(tempdir, 'pkginfo.yaml')) as fn:
                   pkg_info = yaml.load(fn)
   ```

2. Run the following command to create the recipe:
   
   ```shell
   conda skeleton pypi numpy --version 1.13.0
   ```

3. Modify the `meta.yaml` file:
   
   ```shell
   vim numpy/meta.yaml
   ```
   
   ```diff
   @@ -29,6 +29,7 @@ source:
   requirements:
      build:
        - python
   +    - setuptools
        
      run:
        - python
   ```

4. Revert changes in the `pypi.py` file:
    
   ```shell
   vim /<source_root>/miniconda3/lib/python3.6/site-packages/conda_build/skeletons/pypi.py
   ```
   
   ```diff
   @@ -948,8 +948,8 @@ def get_pkginfo(package, filename, pypiurl, md5, python_version, extra_specs, co
            print("working in %s" % tempdir)
            src_dir = get_dir(tempdir)
            # TODO: find args parameters needed by run_setuppy
   -        #run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
   -        #            setup_options=setup_options)
   +        run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
   +                    setup_options=setup_options)
            try:
               with open(join(tempdir, 'pkginfo.yaml')) as fn:
                  pkg_info = yaml.load(fn)
   ```

5. Run the following command to build the NumPy package:
   
   ```shell
   conda build numpy --python 3.6 
   ```

6. Run the following command to install the NumPy package in the Anaconda root environment:
    
   ```shell
   conda install numpy
   ```


## 7. (Optional) Building and installing the Python 3.5 package

**Note:** Complete the steps provided in this section only if you need Python 3.5 environments and packages. Else, you can skip this section.

Complete the following steps to create the Python 3.5 recipe:

1. Run the following command to copy the Python 3.5 recipe:
   
   ```shell
   cp -r conda-recipes/python/python-3.5 python-3.5
   ```

2. Go to https://www.python.org/downloads/source/, and find the version of Python that is required and verified on IBM Linux z Systems. 

3. Make a note of the version number, the URL for tgz tarball, and the MD5 value of the Python 3.5 package. You need this information to update the `meta.yaml` file. 

4. Run the following commands to create a  `meta.yaml`  file, and add some tests to it:
   
   **Note:** These instructions use Python version 3.5.3 as an example.
   
   ```shell
   vim python-3.5/meta.yaml
   ```
   ```diff
   @@ -1,11 +1,11 @@
   package:
     name: python
   -  version: 3.5.0b4
   +  version: 3.5.3
   
   source:
   -  fn: Python-3.5.0b4.tar.xz
   -  url: https://www.python.org/ftp/python/3.5.0/Python-3.5.0b4.tar.xz
   -  md5: 17a44df9ec94cfb00cad7c57256d4208
   +  fn: Python-3.5.3.tgz
   +  url: https://www.python.org/ftp/python/3.5.3/Python-3.5.3.tgz
   +  md5: 6192f0e45f02575590760e68c621a488
   
   build:
      no_link: bin/python
   @@ -37,6 +37,56 @@ test:
        - pydoc -h
        - python3-config --help   [unix]
   
   +  imports:
   +    - platform
   +    - os
   +    - sys
   +    - subprocess
   +    - _bisect
   +    - _codecs_cn
   +    - _codecs_hk
   +    - _codecs_iso2022
   +    - _codecs_jp
   +    - _codecs_kr
   +    - _codecs_tw
   +    - _collections
   +    - _csv
   +    - _ctypes
   +    - _ctypes_test
   +    - _elementtree
   +    - _functools
   +    - _hashlib
   +    - _heapq
   +    - _io
   +    - _json
   +    - _locale
   +    - _lsprof
   +    - _multibytecodec
   +    - _multiprocessing
   +    - _pickle
   +    - _random
   +    - _socket
   +    - _sqlite3
   +    - _ssl
   +    - _struct
   +    - _testcapi
   +    - array
   +    - audioop
   +    - binascii
   +    - bz2
   +    - cmath
   +    - datetime
   +    - itertools
   +    - math
   +    - mmap
   +    - operator
   +    - parser
   +    - pyexpat
   +    - select
   +    - time
   +    - unicodedata
   +    - zlib
   +
   about:
      home: http://www.python.org/
      license: PSF
   ```

5. Run the following command to build the Python 3.5 package:
    
   ```shell
   conda build python-3.5 --python 3.5
   ```

### 7.1 Testing Python 3.5 in virtual environments

Complete the following steps to test Python 3.5 in virtual environments:

1. Run the following command to create a new environment with the Python 3.5 package that you built in the earlier section:
   
   ```shell
   conda create --name <python-3.5_env> python=3.5
   ```

2. Run the following command to activate the environment:
   
   ```shell
   source activate <python-3.5_env>
   ```

3. Run and test Python 3.5:
   
   ```shell
   (<python-3.5_env>) $ which python
   /<source_root>/miniconda3/envs/<python-3.5_env>/bin/python
   (<python-3.5_env>) $ python
   Python 3.5.3 (default, Jun 29 2017, 14:54:00)
   [GCC 5.4.0 20160609] on linux2
   Type "help", "copyright", "credits" or "license" for more information.
   >>>
   ```

4. Run the following command to deactivate the environment:
   
   ```shell
   source deactivate
   ```

### 7.2 Building and installing the essential Python 3.5 packages

Complete the following steps to build and install the packages that are essential for the Python 3.5 package:

1. Run the following commands to create a directory to store all the recipes:
   
   ```shell
   mkdir 35_recipes
   cd 35_recipes
   ```

2. Complete the following steps to install the packages that are essential for the Python 3.5 package:

 |  Sr. no.| Step                                       | Reference topic                                              |
 | --------|:-------------------------------------------|:-------------------------------------------------------------|  
 | 1.      | Build the setuptools package               | [Building and installing the setuptools package for Python 3.5](https://github.com/aborkar-ibm/test/wiki/Building-Mandatory-Packages---Draft#721-building-and-installing-the-setuptools-package-for-python-35)|
 | 2.      | Build the pip package and its dependencies | [Building and installing the pip package and its dependencies for Python 3.5](https://github.com/aborkar-ibm/test/wiki/Building-Mandatory-Packages---Draft#722--building-and-installing-pip-package-and-its-dependencies-for-python-35)|
 | 3.      | Build the NumPy package                    | [Building and installing the NumPy package for Python 3.5 ](https://github.com/aborkar-ibm/test/wiki/Building-Mandatory-Packages---Draft#723-building-and-installing-the-numpy-package-for-python-35)    | 

3. After you build and install all the essential packages, run the following command to go to the `/<source_root>/` directory:
   
   ```shell
   cd ..
   ```

#### 7.2.1 Building and installing the setuptools package for Python 3.5

Complete the following steps to build and install the setuptools package:

1. Run the following commands to install the Anaconda setuptools package:
    
   ```shell
   conda create -n temp_env python=3.5
   source activate temp_env
   conda install setuptools=27.2.0
   source deactivate
   ```

2. Run the following command to copy the package to a local repository, and update the repository index:
   
   ```shell
   cp /<source_root>/miniconda3/pkgs/setuptools-27.2.0-py35_0.tar.bz2 /<source_root>/miniconda3/conda-bld/linux-64/
   conda index /<source_root>/miniconda3/conda-bld/linux-64/
   ```

3. Run the following command to install the setuptools package in the Anaconda root environment:
    
   ```shell
   conda install setuptools
   ``` 

#### 7.2.2  Building and installing the pip package and its dependencies for Python 3.5

Complete the following steps to build and install the pip package and its dependencies:

1. Run the following commands to build the wheel package:
   
   ```shell
   conda skeleton pypi --python-version 3.5 wheel
   conda build wheel --python 3.5
   ```

2. Run the following commands to build other dependencies:
   
   ```shell
   conda skeleton pypi --python-version 3.5 scripttest
   conda skeleton pypi --python-version 3.5 mock
   conda skeleton pypi --python-version 3.5 pretend
   conda build scripttest mock pretent --python 3.5
   ```

3. Run the following commands to create and modify the recipe:
   
   ```shell
   conda skeleton pypi pip
   vim pip/meta.yaml
   ```
   ```diff
   @@ -12,7 +12,7 @@ source:
    
    build:
      # noarch: python
   -  # preserve_egg_dir: True
   +  preserve_egg_dir: True
      entry_points:
        # Put any entry points (scripts to be generated automatically) here. The
        # syntax is module:function.  For example
   ```

4. Run the following commands to add the wheel package to requirements:
   
   ```shell
   vim pip/meta.yaml
   ```
   ```diff
   @@ -36,6 +36,7 @@ requirements:
      
      run:
        - python
   +    - wheel
   
   test:
     # Python imports
   ```

5. Run the following command to build the pip package:
   
   ```shell
   conda build pip --python 3.5
   ```

#### 7.2.3 Building and installing the NumPy package for Python 3.5

Complete the following steps to build and install the NumPy package:

1.  Run the following commands to disable the installation check in the `pypi.py` file:
   
   ```shell
   vim /<source_root>/miniconda3/lib/python3.6/site-packages/conda_build/skeletons/pypi.py
   ```
   
   ```diff
   @@ -948,8 +948,8 @@ def get_pkginfo(package, filename, pypiurl, md5, python_version, extra_specs, co
            print("working in %s" % tempdir)
            src_dir = get_dir(tempdir)
            # TODO: find args parameters needed by run_setuppy
   -        run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
   -                    setup_options=setup_options)
   +        #run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
   +        #            setup_options=setup_options)
            try:
                with open(join(tempdir, 'pkginfo.yaml')) as fn:
                   pkg_info = yaml.load(fn)
   ```

2. Run the following command to create the recipe:
   
   ```shell
   conda skeleton pypi numpy --version 1.13.0 --python-version 3.5 
   ```

3. Modify the `meta.yaml` file:
   
   ```shell
   vim numpy/meta.yaml
   ```

   ```diff
   @@ -29,6 +29,7 @@ source:
   requirements:
      build:
        - python
   +    - setuptools
      
      run:
        - python
   ```

4. Revert changes in the `pypi.py` file:
   
   ```shell
   vim /<source_root>/miniconda3/lib/python3.6/site-packages/conda_build/skeletons/pypi.py
   ```
   
   ```diff
   @@ -948,8 +948,8 @@ def get_pkginfo(package, filename, pypiurl, md5, python_version, extra_specs, co
            print("working in %s" % tempdir)
            src_dir = get_dir(tempdir)
            # TODO: find args parameters needed by run_setuppy
   -        #run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
   -        #            setup_options=setup_options)
   +        run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
   +                    setup_options=setup_options)
            try:
                with open(join(tempdir, 'pkginfo.yaml')) as fn:
                   pkg_info = yaml.load(fn)
   ``` 

5. Run the following command to build the NumPy package:
   
   ```shell
   conda build numpy --python 3.5 
   ```

## 8. (Optional) Building and Installing the Python 2.7 package
      
      **Note:** Complete the steps provided in this section only if you need Python 2.7 environments and packages. Else, you can skip this section.

Complete the following steps to create the Python 2.7 recipe:

1. Run the following command to install the Ubuntu (16.04) dependencies:
   
   ```shell
   sudo apt build-dep python2.7
   ```

2. Run the following command to copy the Python 2.7 recipe:
   
   ```shell
   cp -r conda-recipes/python/python-2.7.8 python-2.7
   ```

3. Go to https://www.python.org/downloads/source/, and find the version of Python that is required and verified on IBM Linux z Systems.

4. Make a note of the version number, the URL for tgz tarball, and the MD5 value of the Python 2.7 package. You need these values to update the `meta.yaml` file:
   
   ```shell
   vim python-2.7/meta.yaml
   ```
   
   **Note:** You must remove the `json-decode.patch` file.
   
   ```diff
   @@ -1,13 +1,13 @@
   package:
      name: python
   -  version: 2.7.8
   +  version: 2.7.13
   
   source:
   -  fn: Python-2.7.8.tgz
   -  url: https://www.python.org/ftp/python/2.7.8/Python-2.7.8.tgz
   -  md5: d4bca0159acb0b44a781292b5231936f
   +  fn: Python-2.7.13.tgz
   +  url: https://www.python.org/ftp/python/2.7.13/Python-2.7.13.tgz
   +  md5: 17add4bf0ad0ec2f08e0cae6d205c700
      patches:
   -    - json-decode.patch
   +    # - json-decode.patch
        - osx-dist.patch           [osx]
        - osx-site.patch           [osx]
        - win-find_exe.patch       [win]`
   ```

5. Run the following commands to add tests:
    
   ```shell
   vim python-2.7/run_tests.py
   ```
   ```diff
   @@ -50,6 +50,7 @@ import future_builtins
   import itertools
   import math
   import mmap
   +import curses
   import operator
   import parser
   import pyexpat
   ```

6. Run the following command to build the Python 2.7 package:
   
   ```shell
   conda build python-2.7 --python 2.7
   ```

### 8.1 Testing Python 2.7 in virtual environments

Complete the following steps to test Python in virtual environments:

1. Run the following command to create a new environment with the Python 2.7 package that you built in the earlier section:
   
   ```shell
   conda create --name <python-2.7_env> python=2.7
   ```

2. Run the following command to activate the environment:
   
   ```shell
   source activate <python-2.7_env>
   ```

3. Run and test Python 2.7:
    
   ```shell
   (<python-2.7_env>) $ which python
   /<source_root>/miniconda3/envs/<python-2.7_env>/bin/python
   (<python-2.7_env>) $ python
   Python 2.7.13 (default, Jun 29 2017, 14:54:00)
   [GCC 5.4.0 20160609] on linux2
   Type "help", "copyright", "credits" or "license" for more information.
   >>>
   ```

4. Run the following command to deactivate the environment:
   
   ```shell
   source deactivate
   ```

### 8.2 Building and installing the essential Python 2.7 packages

Complete the following steps to build and install the packages that are essential for the Python 2.7 package:

1. Run the following commands to create a directory to store all the recipes:
   
   ```shell
   mkdir 27_recipes
   cd 27_recipes
   ```

2. Complete the following steps to install the packages that are essential for Python 2.7:

 |  Sr. no.| Step                                       | Reference topic                                              |
 | --------|:-------------------------------------------|:-------------------------------------------------------------|  
 | 1.      | Build the setuptools package               | [Building and installing the setuptools package for Python 2.7](https://github.com/aborkar-ibm/test/wiki/Building-Mandatory-Packages---Draft#821-building-and-installing-the-setuptools-package-for-python-27)|
 | 2.      | Build the pip package and its dependencies | [Building and installing the pip package and its dependencies for Python 2.7](https://github.com/aborkar-ibm/test/wiki/Building-Mandatory-Packages---Draft#822--building-and-installing-the-pip-package-and-its-dependencies-for-python-27)|
 | 3.      | Build the NumPy package                    | [Building and installing the NumPy package for Python 2.7](https://github.com/aborkar-ibm/test/wiki/Building-Mandatory-Packages---Draft#823-building-and-installing-the-numpy-package-for-python-27)   | 

3. After you build and install all the essential packages, run the following command to go to the `/<source_root>/` directory:
   
   ```shell
   cd ..
   ```

#### 8.2.1 Building and installing the setuptools package for Python 2.7

Complete the following steps to build and install the setuptools package:

1. Run the following commands to install the Anaconda setuptools package:
   
   ```shell
   conda create -n temp_env python=2.7
   source activate temp_env
   conda install setuptools=27.2.0
   source deactivate
   ```

2. Run the following command to copy the package to a local repository, and update the repository index:
   
   ```shell
   cp /<source_root>/miniconda3/pkgs/setuptools-27.2.0-py27_0.tar.bz2 /<source_root>/miniconda3/conda-bld/linux-64/
   conda index /<source_root>/miniconda3/conda-bld/linux-64/
   ```

3. Run the following command to install the setuptools package in the Anaconda root environment:
    
   ```shell
   conda install setuptools
   ``` 

#### 8.2.2  Building and installing the pip package and its dependencies for Python 2.7

Complete the following steps to build and install the pip package and its dependencies:

1. Run the following commands to build the wheel package:
   
   ```shell
   conda skeleton pypi --python-version 2.7 wheel
   conda build wheel --python 2.7
   ```

2. Run the following commands to build other dependencies:
   
   ```shell
   conda skeleton pypi --python-version 2.7 scripttest
   conda skeleton pypi --python-version 2.7 mock
   conda skeleton pypi --python-version 2.7 pretend
   conda build scripttest mock pretent --python 2.7
   ```

3. Run the following commands to create and modify the recipe:
   
   ```shell
   conda skeleton pypi pip
   vim pip/meta.yaml
   ```
   ```diff
   @@ -12,7 +12,7 @@ source:
    
    build:
      # noarch: python
   -  # preserve_egg_dir: True
   +  preserve_egg_dir: True
      entry_points:
        # Put any entry points (scripts to be generated automatically) here. The
        # syntax is module:function.  For example
   ```

3. Run the following command to build the pip package:
   
   ```shell
   conda build pip --python 2.7
   ```

#### 8.2.3 Building and installing the NumPy package for Python 2.7

Complete the following steps to build and install the NumPy package:

1.  Run the following commands to disable the installation check in the `pypi.py` file:
   
   ```shell
   vim /<source_root>/miniconda3/lib/python3.6/site-packages/conda_build/skeletons/pypi.py
   ```
   
   ```diff
   @@ -948,8 +948,8 @@ def get_pkginfo(package, filename, pypiurl, md5, python_version, extra_specs, co
            print("working in %s" % tempdir)
            src_dir = get_dir(tempdir)
            # TODO: find args parameters needed by run_setuppy
   -        run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
   -                    setup_options=setup_options)
   +        #run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
   +        #            setup_options=setup_options)
            try:
                with open(join(tempdir, 'pkginfo.yaml')) as fn:
                    pkg_info = yaml.load(fn)
   ```

2. Run the following command to create the recipe:
   
   ```shell
   conda skeleton pypi numpy --version 1.13.0 --python-version 2.7 
   ```

3. Modify the `meta.yaml` file:
   
   ```shell
   vim numpy/meta.yaml
   ```
   
   ```diff
   @@ -29,6 +29,7 @@ source:
   requirements:
      build:
        - python
   +    - setuptools
      
      run:
        - python
   ```

4. Revert changes in the `pypi.py` file:
   
   ```shell
   vim /<source_root>/miniconda3/lib/python3.6/site-packages/conda_build/skeletons/pypi.py
   ```
    
   ```diff
   @@ -948,8 +948,8 @@ def get_pkginfo(package, filename, pypiurl, md5, python_version, extra_specs, co
            print("working in %s" % tempdir)
            src_dir = get_dir(tempdir)
            # TODO: find args parameters needed by run_setuppy
   -        #run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
   -        #            setup_options=setup_options)
   +        run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
   +                    setup_options=setup_options)
            try:
               with open(join(tempdir, 'pkginfo.yaml')) as fn:
                   pkg_info = yaml.load(fn)
   ```

5. Run the following command to build the NumPy package:
   
   ```shell
   conda build numpy --python 2.7 
   ```

## 9. Testing the complete Anaconda functionality

To test the Anaconda functionality, all the management functions must be available.

**Note:** The following tests are based on the [Anaconda 30 minutes test drive](https://conda.io/docs/test-drive.html).

Complete the following steps to test the Anaconda functionality:

1. Run the following command to verify the version number of the conda that is installed:
   
   ```
   $ conda --version
   conda 4.3.22
   ```

2. Run the following commands to manage Python 3.6 environments and packages:
   
   ```
   $ conda create -n <p36_env> python=3.6
   $ source activate <p36_env>
   (<p36_env>) $ python --version
   Python 3.6.1
   (<p36_env>) $ conda install nltk
   (<p36_env>) $ conda list
   # packages in environment at /<source_root>/miniconda3/envs/<p36_env>:
   #
   nltk                      3.2.4                    py36_0
   openssl                   1.0.2l                        0    file://<source_root>/miniconda3/conda-bld
   pip                       9.0.1                    py36_0    file://<source_root>/miniconda3/conda-bld
   python                    3.6.1                         0    file://<source_root>/miniconda3/conda-bld
   ...
   (<p36_env>) $ conda remove nltk
   (<p36_env>) $ conda list
   # packages in environment at /<source_root>/miniconda3/envs/<p36_env>:
   #
   openssl                   1.0.2l                        0    file://<source_root>/miniconda3/conda-bld
   pip                       9.0.1                    py36_0    file://<source_root>/miniconda3/conda-bld
   python                    3.6.1                         0    file://<source_root>/miniconda3/conda-bld
   ...
   (<p36_env>) $ source deactivate
   ```

3.  (Optional) Run the following commands to manage Pythons 3.5 environments and packages:
    
    **Note:** Complete this step only when Python 3.5 is installed.
    
    ```
    $ conda create -n <p35_env> python=3.5
    $ source activate <p35_env>
    (<p35_env>) $ python --version
    Python 3.5.3
    (<p35_env>) $ conda install nltk
    (<p35_env>) $ conda list
    # packages in environment at /<source_root>/miniconda3/envs/<p36_env>:
    #
    nltk                      3.2.4                    py35_0
    openssl                   1.0.2l                        0    file://<source_root>/miniconda3/conda-bld
    pip                       9.0.1                    py35_0    file://<source_root>/miniconda3/conda-bld
    python                    3.5.3                         0    file://<source_root>/miniconda3/conda-bld
    ...
    (<p35_env>) $ conda remove nltk
    (<p35_env>) $ conda list
    # packages in environment at /<source_root>/miniconda3/envs/<p35_env>:
    #
    openssl                   1.0.2l                        0    file://<source_root>/miniconda3/conda-bld
    pip                       9.0.1                    py35_0    file://<source_root>/miniconda3/conda-bld
    python                    3.5.3                         0    file://<source_root>/miniconda3/conda-bld
    ...
    (<p35_env>) $ source deactivate
    ```

4. (Optional) Run the following commands to manage Pythons 2.7 environments and packages:
   
    **Note:** Complete this step only when Python 2.7 is installed.
   
   ```
   $ conda create -n <p27_env> python=2.7
   $ source activate <p27_env>
   (<p27_env>) $ python --version
   Python 2.7.13
   (<p27_env>) $ conda install nltk
   (<p27_env>) $ conda list
   # packages in environment at /<source_root>/miniconda3/envs/<p27_env>:
   #
   nltk                      3.2.4                    py27_0
   openssl                   1.0.2l                        0    file://<source_root>/miniconda3/conda-bld
   pip                       9.0.1                    py27_0    file://<source_root>/miniconda3/conda-bld
   python                    2.7.13                        0    file://<source_root>/miniconda3/conda-bld
   ...
   (<p27_env>) $ conda remove nltk
   (<p27_env>) $ conda list
   # packages in environment at /<source_root>/miniconda3/envs/<p27_env>:
   #
   openssl                   1.0.2l                        0    file://<source_root>/miniconda3/conda-bld
   pip                       9.0.1                    py27_0    file://<source_root>/miniconda3/conda-bld
   python                    2.7.13                        0    file://<source_root>/miniconda3/conda-bld
   ...
   (<p27_env>) $ source deactivate
   
   ```

## References
https://github.com/conda/conda-build

https://docs.python.org/3/using/unix.html

https://github.com/openssl/openssl/blob/master/INSTALL

