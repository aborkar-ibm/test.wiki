# Building Miniconda 3

[Anaconda](https://anaconda.org/) is an easy-to-install free package manager, environment manager, and Python distributor. Anaconda has a collection of various open source packages. Miniconda 3 is the minimum version of Python 3 based Anaconda that does not contain huge collection of software packages.

This page provides the steps to build Miniconda version 4.3.21 on Linux on IBM z Systems for the following distributions:

*   Ubuntu (16.04)
*   RHEL (7.1, 7.2, 7.3)
*   SLES (12 SP1)

_**Notes:**_

* _Complete the build procedures by using a user role with standard permissions, unless otherwise specified._

* _The `/<source_root>/` directory that is mentioned in the procedures is a temporary writable directory. You can place the directory at any location that you want._

## 1. Prerequisites to install Miniconda 

The following are the prerequisites to install Miniconda for the following distributions:

* Ubuntu (16.04)

  Ensure that you have enabled the source packages in the sources list. To enable the source packages, you must add the location of the source packages, including URL, distribution name, and component name, to `/etc/apt/sources.list`.

    ```shell
    sudo echo "deb-src http://archive.ubuntu.com/ubuntu/ xenial main" >> /etc/apt/sources.list
    ```

  Update the package's index and install the build dependencies via apt. Notice that `apt build-dep` does not support Python 3.6 yet. However Python 3.6 has the same dependency requirements as Python 3.5.

    ```shell
    sudo apt update
    sudo apt install curl wget vim python-pip
    sudo apt build-dep python3.5
    ```

*   RHEL (7.1, 7.2, 7.3)

    ```shell
    sudo yum install bzip2-devel sqlite-devel xz-devel tk-devel gdbm-devel readline-devel openssl-devel
    ```

*   SLES (12 SP1)

    ```shell
    sudo zypper install libbz2-devel sqlite3-devel xz-devel tk-devel gdbm-devel readline-devel
    ```

## 2. Downloading Miniconda installation script

Complete the following steps to download Miniconda installation script:

1. You can either run the following command or download the installation script from https://conda.io/miniconda.html, choosing python3.6, and Linux 64-bit bash installer:
```shell
wget https://repo.continuum.io/miniconda/Miniconda3-4.3.21-Linux-x86_64.sh
```

2. Run the following command to rename the script:
```shell
mv Miniconda3-4.3.21-Linux-x86_64.sh Miniconda3-4.3.21-Linux-s390x.sh
```

## 3. Installing Miniconda

Complete the following steps to install Miniconda:

 | Sr. no. | Step                                 | Topic                                |
 | --------|:------------------------------------ |:-------------------------------------|  
 | 1.      | Build Python 3.6                     | Building Python 3.6                  |
 | 2.      | Modify the installation shell script | Modify the installation shell script |
 | 3.      | Start the installation process       | Starting the installation process    |
 | 4.      | Replace binaries                     | Replacing binaries                   | 
 | 5.      | Configure Miniconda                  | Configuring Miniconda                |

### 3.1 Building Python 3.6

Miniconda 3 depends on Python 3.6. Most operating systems do not have Python 3.6 installed on them by default, so you must first build Python 3.6.

Complete the instructions provided follow [Instructions to Building Python 3.6.x](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-3.6.x) to build Python 3.6.1 in `/<source_root>/`, except the `make install` step. If the build succeeds, the Python binary `/<source_root>/Python-3.6.1/python` will be created.

### 3.2 Modifying the installation shell script

We need to modify the installation script, i.e., `Miniconda3-4.3.21-Linux-s390x.sh`, to run on s390x platform. The tarball that is attached to the installation script contains several dependencies which must also be modified. However, modifying the tarball is complicated, so dependencies must be modified through the use of the vim editor at some points during the execution of the installation script. The following modifications will disable the size checker, replace and alternate the x86_64 binaries.

**Note:** Please do not add or delete lines in the installation shell script, since the installer locates the tarball later by line number.

```shell
cd /<source_root>/
vim Miniconda3-4.3.21-Linux-s390x.sh
```
```diff
@@ -56,12 +56,12 @@ Installs Miniconda3 4.3.21
     esac
 done
 
-# verify the size of the installer
-wc -c "$THIS_PATH" | grep  35074768 >/dev/null
-if (( $? )); then
-    echo "ERROR: size of $THIS_FILE should be  35074768 bytes" >&2
-    exit 1
-fi
+# # verify the size of the installer
+# wc -c "$THIS_PATH" | grep  35074768 >/dev/null
+# if (( $? )); then
+#     echo "ERROR: size of $THIS_FILE should be  35074768 bytes" >&2
+#     exit 1
+# fi
 
 if [[ $BATCH == 0 ]] # interactive mode
 then
@@ -322,7 +322,7 @@ extract_dist pip-9.0.1-py36_1
 extract_dist wheel-0.29.0-py36_0
 
 mkdir $PREFIX/envs
-
+cp /<source_root>/Python-3.6.1/python $PREFIX/pkgs/python-3.6.1-2/bin/python; cp $PREFIX/pkgs/python-3.6.1-2/lib/python3.6/_sysconfigdata_m_linux_x86_64-linux-gnu.py $PREFIX/pkgs/python-3.6.1-2/lib/python3.6/_sysconfigdata_m_linux_s390x-linux-gnu.py; vim $PREFIX/pkgs/python-3.6.1-2/info/files
 PYTHON="$PREFIX/pkgs/python-3.6.1-2/bin/python"
 $PYTHON -E -V
 if (( $? )); then
@@ -331,11 +331,11 @@ cannot execute native linux-64 binary, output from 'uname -a' is:" >&2
     uname -a
     exit 1
 fi
-
+vim $PREFIX/pkgs/.install.py
 echo "creating default environment..."
 export FORCE
 $PYTHON -E -s "$PREFIX/pkgs/.install.py" --root-prefix=$PREFIX || exit 1
-
+rm -r $PREFIX/lib/python3.6/lib-dynload; cp -r /<source_root>/Python-3.6.1/build/lib.linux-s390x-3.6/ $PREFIX/lib/python3.6/lib-dynload 
 PYTHONB="$PREFIX/bin/python"
 $PYTHONB -E -s "$PREFIX/pkgs/.cio-config.py" "$THIS_PATH"
 echo "installation finished."
```

### 3.3 Starting the installation process

Start the installation
```shell
bash Miniconda3-4.3.21-Linux-s390x.sh
```

After agreeing all the license terms, the installer will ask for the installation location

**Note:** The default location is `/root/miniconda3`

```shell
Miniconda3 will now be installed into this location:
/<source_root>/miniconda3

  - Press ENTER to confirm the location
  - Press CTRL-C to abort the installation
  - Or specify a different location below

[/<source_root>/miniconda3] >>>
```

Please enter `/<source_root>/miniconda3`.

**Note:** If the default installation location is `/<source_root>/miniconda3`, just press ENTER.

#### 3.3.1 Make changes in `files` during installation

Then a vim interface will show up with `/<source_root>/miniconda3/pkgs/python-3.6.1-2/info/files` opened. Please apply the following changes to `files` and quit vim using `:wq`.

```diff
@@ -136,7 +136,7 @@ lib/python3.6/__pycache__/_pydecimal.cpython-36.pyc
 lib/python3.6/__pycache__/_pyio.cpython-36.pyc
 lib/python3.6/__pycache__/_sitebuiltins.cpython-36.pyc
 lib/python3.6/__pycache__/_strptime.cpython-36.pyc
-lib/python3.6/__pycache__/_sysconfigdata_m_linux_x86_64-linux-gnu.cpython-36.pyc
+lib/python3.6/__pycache__/_sysconfigdata_m_linux_s390x-linux-gnu.cpython-36.pyc
 lib/python3.6/__pycache__/_threading_local.cpython-36.pyc
 lib/python3.6/__pycache__/_weakrefset.cpython-36.pyc
 lib/python3.6/__pycache__/abc.cpython-36.pyc
@@ -304,7 +304,7 @@ lib/python3.6/_pydecimal.py
 lib/python3.6/_pyio.py
 lib/python3.6/_sitebuiltins.py
 lib/python3.6/_strptime.py
-lib/python3.6/_sysconfigdata_m_linux_x86_64-linux-gnu.py
+lib/python3.6/_sysconfigdata_m_linux_s390x-linux-gnu.py
 lib/python3.6/_threading_local.py
 lib/python3.6/_weakrefset.py
 lib/python3.6/abc.py
```

#### 3.3.2 Make changes in `.install.py` during installation

Then another vim interface will show up with `/<source_root>/miniconda3/pkgs/.install.py` opened. Please apply the following changes to `.install.py` and quit vim using `:wq`.


```diff
@@ -577,7 +577,10 @@ def link_idists():
         prefix = prefix_env(env_name)
         for dist in dists:
             assert dist in IDISTS
-            link(prefix, dist, linktype)
+            try:
+                link(prefix, dist, linktype)
+            except:
+                pass

         for dist in duplicates_to_remove(linked(prefix), dists):
             meta_path = join(prefix, 'conda-meta', dist + '.json')
```

#### 3.3.3 Export PATH

Then the installer will ask if you want to change PATH, please answer yes.
```shell
Do you wish the installer to prepend the Miniconda3 install location
to PATH in your ~/.bashrc? [yes|no]
[no] >>>
```

Then apply the changes
```shell
source ~/.bashrc
```

Then verify that Miniconda binaries have been added to PATH
```shell
$ echo $PATH
/<source_root>/miniconda3/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/root/bin
$ which python
/<source_root>/miniconda3/bin/python
$ python
Python 3.6.1 (default, Jun 27 2017, 14:13:40)
[GCC 4.8.3 20140911 (Red Hat 4.8.3-9)] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

### 3.4 Replacing binaries

At this point, two more packages, i.e., ruamel.yaml and pycosat need to be rebuilt. Those packages should be built separately inside a new virtual environment `temp_env` created by `virtualenv`. An empty `__init__.py` must also be added to the ruamel directory.

```shell
$ sudo pip install virtualenv
$ cd /<source_root>/
$ virtualenv temp_env -p /<source_root>/miniconda3/bin/python
$ source temp_env/bin/activate

(temp_env) $ pip install ruamel.yaml
(temp_env) $ pip install pycosat
(temp_env) $ deactivate

$ touch /<source_root>/temp_env/lib/python3.6/site-packages/ruamel/__init__.py
$ cd /<source_root>/miniconda3/lib/python3.6/site-packages
$ cp -r /<source_root>/temp_env/lib/python3.6/site-packages/ruamel .
$ cp /<source_root>/temp_env/lib/python3.6/site-packages/pycosat.cpython-36m-s390x-linux-gnu.so .
$ rm pycosat.cpython-36m-x86_64-linux-gnu.so
```

### 3.5 Configuring Miniconda

Add local repository as a channel to the configuration.

```shell
conda config --add channels file://<source_root>/miniconda3/conda-bld/
```

## 4. Verifying Miniconda installation

Complete the following steps to run and test Miniconda installation:

1. To verify that Miniconda is installed, run the following commands to view its Help and version number:  

```shell
conda -h
conda -V
```

2. Run the following commands to manage Miniconda environments:

```shell
conda create -n <env>
conda info --envs
source activate <env>
source deactivate
conda remove --name <env> --all
```

**Note:** You cannot install packages on this environment as some basic packages, such as `python` and `openssl` must be built first on IBM z Systems. For more information about building the mandatory packages, see [Building Mandatory Packages Instruction](2.-Building-Mandatory-Packages).

### Reference
https://docs.continuum.io/

https://docs.python.org/
