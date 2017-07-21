# Building Miniconda 3

[Anaconda](https://anaconda.org/) is an easy-to-install free package manager, environment manager, and Python distributor. Anaconda has a collection of various open source packages. Miniconda 3 is the minimum version of Python 3 based Anaconda that does not contain a huge collection of software packages.

This page provides the steps to build Miniconda version 4.3.21 on Linux IBM z Systems for the following distributions:

*   Ubuntu (16.04)
*   RHEL (7.1, 7.2, 7.3)
*   SLES (12 SP1)

_**Notes:**_

* _Complete the build procedures by using a user role with standard permissions, unless otherwise specified._

* _The `/<source_root>/` directory that is mentioned in the procedures is a temporary writable directory. You can place the directory at any location that you want._

## 1. Prerequisites to install Miniconda 

The following prerequisites must be met to install Miniconda for the various distributions:

* Ubuntu (16.04)

  Ensure that you enable the source packages in the sources list. To enable the source packages, run the following command to add the location of the source packages including the URL, the distribution name, and the component name to the `/etc/apt/sources.list` file.
  
  ```shell
  sudo echo "deb-src http://archive.ubuntu.com/ubuntu/ xenial main" >> /etc/apt/sources.list
  ```
  
  To update the package index and install the build dependencies, run following `apt` commands: 
  
  ```shell
  sudo apt update
  sudo apt install curl wget vim python-pip
  sudo apt build-dep python3.5
  ```
  
  **Note:** Currently, the `apt build-dep` command does not support Python 3.6. However, the dependency requirements are similar for Python 3.6 and Python 3.5.

*   RHEL (7.1, 7.2, 7.3)
    
    To install the dependencies, run the following command:
 
    ```shell
    sudo yum install bzip2-devel sqlite-devel xz-devel tk-devel gdbm-devel readline-devel openssl-devel
    ```

*   SLES (12 SP1)
    
    To install the dependencies, run the following command:

    ```shell
    sudo zypper install libbz2-devel sqlite3-devel xz-devel tk-devel gdbm-devel readline-devel
    ```

## 2. Downloading the Miniconda installation script

Complete the following steps to download the Miniconda installation script:

1. You can either download the installation script from https://conda.io/miniconda.html, by selecting **Linux 64-bit (bash installer)** for **Python3.6**, or you can run the following command:
   ```shell
   wget https://repo.continuum.io/miniconda/Miniconda3-4.3.21-Linux-x86_64.sh
   ```

2. Run the following command to rename the script:
   ```shell
   mv Miniconda3-4.3.21-Linux-x86_64.sh Miniconda3-4.3.21-Linux-s390x.sh
   ```

## 3. Installing Miniconda

Complete the following steps to install Miniconda:

 | Sr. no. | Step                                 | Reference topic                                |
 | --------|:------------------------------------ |:-------------------------------------|  
 | 1.      | Build Python 3.6                     | [Building Python 3.6](https://github.com/aborkar-ibm/test/wiki/Building-Miniconda-3-Draft#31-building-python-36)                 |
 | 2.      | Modify the installation shell script | [Modifying the installation shell script](https://github.com/aborkar-ibm/test/wiki/Building-Miniconda-3-Draft#32-modifying-the-installation-shell-script)|
 | 3.      | Start the installation process       | [Installing Miniconda and modifying files](https://github.com/aborkar-ibm/test/wiki/Building-Miniconda-3-Draft#33-installing-miniconda-and-modifying-files)|
 | 4.      | Replace binary files                     | [Replacing the binary files](https://github.com/aborkar-ibm/test/wiki/Building-Miniconda-3-Draft#34-replacing-the-binary-files)| 
 | 5.      | Configure Miniconda                  | [Configuring Miniconda](https://github.com/aborkar-ibm/test/wiki/Building-Miniconda-3-Draft#35-configuring-miniconda)|

### 3.1 Building Python 3.6

Miniconda 3 depends on Python 3.6. Most operating systems do not have Python 3.6 installed on them by default, therefore you must first build Python 3.6.

You must build Python 3.6.1 in the `/<source_root>/` directory. For more information about the steps to build Python 3.6, see [Building Python 3.6.x](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-3.6.x). After the build succeeds, the Python binary `/<source_root>/Python-3.6.1/python` is created.

**Note:** Do not run the `make install` step. 

### 3.2 Modifying the installation shell script

You must modify `Miniconda3-4.3.21-Linux-s390x.sh` installation script such that it runs on s390x platform. You must also modify several dependencies that are contained within the `.tar` file that is attached to the installation script. 

As the `.tar` file modification is a complex task, you must modify the dependencies at some points during the execution of the installation script. You must use the Vim editor to modify the dependencies. The following modifications disable the size checker, and replace and alternate the x86_64 binary files.

**Note:** The installer locates the `.tar` file by using the line number. Therefore, you must not add or delete lines in the installation shell script. 

The following code snippet shows the modifications that you must make to the `Miniconda3-4.3.21-Linux-s390x.sh` installation script by using the Vim editor:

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

### 3.3 Installing Miniconda and modifying files 

Complete the following steps to start the Miniconda installation and modify the files:

1. Run the following command to start the installation:
   
   ```shell
   bash Miniconda3-4.3.21-Linux-s390x.sh
   ```

2. Accept the license terms.
3. Enter `/<source_root>/miniconda3` as the location where you want to install Miniconda.
   
   **Note:** The default location is `/root/miniconda3`.
   
   ```shell
   Miniconda3 will now be installed into this location:
   /<source_root>/miniconda3
    
     - Press ENTER to confirm the location
     - Press CTRL-C to abort the installation
     - Or specify a different location below
   
   [/<source_root>/miniconda3] >>>
   ```
   
   **Note:** If the default installation location is `/<source_root>/miniconda3`, press Enter.

4. The Vim editor opens to display the contents of the `files` file that is located at `/<source_root>/miniconda3/pkgs/python-3.6.1-2/info/files`. Make the following changes to the `files` file:
   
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

5. Save the changes, and run the `:wq` command to close the Vim editor.

6. Another Vim interface opens and displays the content of the `/<source_root>/miniconda3/pkgs/.install.py` file. Make the following changes to the `.install.py` file:
   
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

7. Save the changes, and run the `:wq` command to close the Vim editor.

8. Enter `yes` to change the installation path:
   
   ```shell
   Do you wish the installer to prepend the Miniconda3 install location
   to PATH in your ~/.bashrc? [yes|no]
   [no] >>>
   ```

9. Run the following command to apply the changes:
   ```shell
   source ~/.bashrc
   ```

10. Run the following commands to verify that the Miniconda binary files are added to PATH:
    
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

### 3.4 Replacing the binary files

Complete the following steps to replace the binary files:

1. Rebuild the packages named `ruamel.yaml` and `pycosat` separately inside a new virtual environment named `temp_env` that is created by `virtualenv`. 
2. Add an empty `__init__.py` file to the `ruamel` directory.
   
   The following code snippet shows the installation of the binary files:
   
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

To configure Miniconda, run the following command to add the local repository as a channel to the configuration:

  ```shell
  conda config --add channels file://<source_root>/miniconda3/conda-bld/
  ```

## 4. Verifying Miniconda installation

Complete the following steps to run and test the Miniconda installation:

1. To verify that Miniconda is installed, run the following commands to view its Help and version number:  
   
   ```shell
   conda -h
   conda -V
   ```
   
2. Run the following commands to manage the Miniconda environments:

   ```shell
   conda create -n <env>
   conda info --envs
   source activate <env>
   source deactivate
   conda remove --name <env> --all
   ```
   
   **Note:** You cannot install packages in this environment as some basic packages, such as `python` and `openssl` must be first built on IBM z Systems. For more information about building the mandatory packages, see [Building Mandatory Packages Instruction](2.-Building-Mandatory-Packages).

### Reference
https://docs.continuum.io/

https://docs.python.org/
