# Managing a Package

Use the procedures provided in this page to build an Anaconda package. You must complete these procedures on each package that you want to build. The instructions to build the package are based on the Ubuntu (16.04, 16.10) distribution.

_**Notes:**_

* _The Python version must use `major.minor` (<x.y>) format. For example, 3.6, 3.5, or 2.7._

* _The procedures that are documented here use the basic conda-build functionality. For more information about advanced conda-builds, see the official documentation at https://conda.io/docs/building/build.html._

* _Complete the build procedures by using a user role with standard permissions, unless otherwise specified._

* _The `/<source_root>/` directory that is mentioned in the procedures is a temporary writable directory. You can place the directory at any location that you want._

* _As conda skeleton does not support Python 3.6 packages, use Python 3.5 recipes to build the Python 3.6 packages._

## 1. Installing the Anaconda package

Complete the following steps to install an Anaconda package:

1. Go to the following URL and locate the package that you want to install: https://anaconda.org/. 

   If the package is platform sensitive, for example, if the platform is not noarch, you must build the package by using the recipe that is provided in the [Building the Anaconda package from recipe](https://github.com/aborkar-ibm/test/wiki/General-Procedure-to-Manage-a-Package---Draft#2-building-the-anaconda-package-from-recipe) section. Else, you can also try to install the package in a temporary environment named `temp_env`.

2. Run the following commands to install the package:

   **Note:** To install the package in an Anaconda root environment, skip the `source activate temp_env` command.
   
   ```shell
   $ conda create -n temp_env python=<x.y>
   $ source activate temp_env
   (temp_env) $ conda install <package-name>
   (temp_env) $ source deactivate
   ```

3. Run the following `file` command to check whether the package contains any x86_64 binaries or libraries:

   ```shell
   cd /<source_root>/miniconda3/pkgs/<package-name>-<version>_<build>/
   for dir in `find . -type d`; do file $dir/*; done
   ...
   ```
4. Complete any one of the following steps based on the absence or presence of x86_64 binaries or libraries:
* If the package contains x86_64 binaries or libraries, then the following messages are displayed:

     ```
     lib/some-file.so:      ELF 64-bit LSB shared object, x86-64, version 1 (SYSV), dynamically linked, not stripped
     bin/some-executable:   ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 2.6.9, not stripped
     ```
   You must build the package by using the recipe that is provided in the [Building the Anaconda package from recipe](https://github.com/aborkar-ibm/test/wiki/General-Procedure-to-Manage-a-Package---Draft#2-building-the-anaconda-package-from-recipe) section. 

* If the package does not contain x86_64 binaries or libraries, you can install the package. However, if any of the tests fail, you must build the package by using the recipe that is provided in the [Building the Anaconda package from recipe](https://github.com/aborkar-ibm/test/wiki/General-Procedure-to-Manage-a-Package---Draft#2-building-the-anaconda-package-from-recipe) section. 
   
   **Note:** To avoid repeating the building process, save the package in the local repository.

   ```shell
   cp /<source_root>/miniconda3/pkgs/<package-name>-<version>_<build>.tar.bz2 /<source_root>/miniconda3/conda-bld/linux-64
   conda index /<source_root>/miniconda3/conda-bld/
   ```

## 2. Building the Anaconda package from recipe

### 2.1. Creating a recipe

Complete the following steps to create a build recipe:

1. Run the following command to automatically create a recipe for the package:

   ```shell
   conda skeleton pypi --python-version <x.y> <package-name>
   ```
2. Complete any one of the following steps, based on whether the command fails or succeeds: 
    
  * If the command succeeds, a new `<package-name>` directory is created. The directory must contain the `meta.yaml` and `build.sh` files. If the files are present in the directory, you can complete the steps that are provided in the [Building the package from recipe](https://github.com/aborkar-ibm/test/wiki/General-Procedure-to-Manage-a-Package---Draft#22-building-the-package-from-recipe) section, and use the directory as the recipe.
    
    ```shell
    mv <package-name> <package-name-recipe>
    ```
   
  * If the command fails, then one of the following error messages is displayed:
    
     * Error 1: `Error: Could not find any versions of package <package-name>`
     * Error 2: `Error: command failed: /<source_root>/miniconda3/conda-bld/...`

     You must complete the steps that are provided in the [Troubleshooting recipe build errors](https://github.com/aborkar-ibm/test/wiki/General-Procedure-to-Manage-a-Package---Draft#211-troubleshooting-recipe-build-errors) section to resolve the errors.

#### 2.1.1 Troubleshooting recipe build errors

##### 2.1.1.1 Troubleshooting Error 1: `Could not find any versions of package <package-name>`

**Problem**

The error message is displayed when `<package-name>` cannot be found in the `PyPI` repository. You must double-check whether the package name is spelled correctly. You can also replace the underscores (`_`) in the package name with dashes (`-`) and run the `conda skeleton pypi` again. If the command fails and displays the same error message again, you must complete any one of the steps that are mentioned in the Solution section.

**Note:** 
* Generally, the `conda-build` command converts letter cases automatically, but the package name, `Django` is an exception. You must use `Django`, starting with an uppercase letter, as the package name when you run the command.

* Generally, `tarball` recipes are the most recently updated recipes as compared to the `repo` recipes. So, you must use the `tarball` recipe first.

**Solution** 

Complete any one of the following steps to create a recipe:
* [Approach 1 - Creating a recipe by using Anaconda package tarball](https://github.com/aborkar-ibm/test/wiki/General-Procedure-to-Manage-a-Package---Draft#approach-1---creating-a-recipe-by-using-anaconda-package-tarball)
* [Approach 2 - Creating a recipe by using conda-recipe repo](https://github.com/aborkar-ibm/test/wiki/General-Procedure-to-Manage-a-Package---Draft#approach-2---creating-a-recipe-by-using-conda-recipe-repo)

###### **Approach 1 - Creating a recipe by using Anaconda package tarball**

To create a recipe by using the Anaconda package tarball, complete the following steps:

1. To get the Anaconda package tarball, run the following commands in a temporary environment:

   ```shell
   $ conda create -n temp_env python=<x.y>
   $ source activate temp_env
   (temp_env) $ conda install <package-name>
   (temp_env) $ source deactivate
   ```

   The tarball is extracted automatically in the `/<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/` directory. 

2. Search for the `info` folder in the `/<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/` directory.
   
   Complete any one of the following steps:
   
  * If a `recipe` directory exists, you must use it as the recipe:
   
    ```shell
     $ ls /<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/info
     $ cp -r /<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/info/recipe <package-name-recipe>
    ```
    
  * If a tarball `recipe.tar` exists in the `info` folder, you must extract it and use it as the recipe:
    
    ```shell
     $ ls /<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/info
     $ tar xvf /<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/info/recipe.tar -C .
     $ mv recipe <package-name-recipe>
    ```

###### **Approach 2 - Creating a recipe by using conda-recipe repo**

 If the recipe exists at https://github.com/conda/conda-recipes, you must use the recipe:

  ```shell
       cp -r conda-recipes/path/to/<package-name> <package-name-recipe>
  ```

##### 2.1.1.2 Troubleshooting Error 2: `command failed: /<source_root>/miniconda3/conda-bld/...`

**Problem**

The error is usually caused by missing dependencies in the test phase. 

**Solution**

Complete the following steps to resolve the error:
1. Edit the `pypi.py` file to temporarily disable the test:

   ```shell
   vim /<source_root>/miniconda3/lib/python3.6/site-packages/conda_build/skeletons/pypi.py
   ```

   ```diff
   @@ -949,8 +949,8 @@ def get_pkginfo(package, filename, pypiurl, md5, python_version, extra_specs, co
          src_dir = get_dir(tempdir)
          # TODO: find args parameters needed by run_setuppy
          extra_specs.append('setuptools')
   -        run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
   -                    setup_options=setup_options)
   +        #run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
   +        #            setup_options=setup_options)
          try:
              with open(join(tempdir, 'pkginfo.yaml')) as fn:
                  pkg_info = yaml.load(fn)
   ```
  
2. Run the following commands to create the recipe again:

   ```shell
   conda skeleton pypi <package-name> --python-version <x.y>
   mv <package-name> <package-name-recipe>
   ```

3. Add the missing dependencies to the `requirements` section of the `meta.yaml` file. The following are some examples of missing dependencies:
  * building dependencies, `req1` and `req2`
  * runtime dependencies, `req3` and `req4`
 
**Note:** Ensure that the dependency packages are already built in the local repository. For more information about the complete list of dependencies, see the package's home page or PyPI page.

  ```shell
  vim <package-name-recipe>/meta.yaml
  ```
  ```diff
  @@ -30,9 +30,13 @@ requirements:
   build:
       - python
       - setuptools
  +    - req1
  +    - req2

     run:
       - python
  +    - req3
  +    - req4

   # test:
     # Python imports
  ```

**Note:** The cause of the missing dependencies in the recipe error is not specific to IBM z Systems. You might encounter similar errors when you build packages on other platforms.

### 2.2. Building the package from recipe

Run the following command to build the package:

```shell
conda build <package-name-recipe> --python <x.y>
```
If the build succeeds, then an Anaconda package is added automatically to the local repository at the following location: 
`/<source_root>/miniconda3/conda-bld/linux-64/`.

However, if errors occur, you must resolve the errors. For more information about the error messages and their resolution, see [tutorial to build a package on x86_64 machine](http://conda-test.pydata.org/docs/build_tutorials/pkgs.html) or [z fixes for special packages](linklater).

### 2.3. Verifying the package

Complete the following steps to verify the package:
1. Run the following command to search for the package in the local repository:

```shell
conda search -c file://<source_root>/miniconda3/conda-bld --override-channels <package-name>
```

2. Run the following command to install the package in a virtual environment:
```shell
$ conda create -n <test-env> python=<x.y>
$ source activate <test-env>
(<test-env>) $ conda install <package-name>
```

3. Test your use case in that virtual environment.
