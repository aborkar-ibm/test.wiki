# Managing a Package

Use the procedures provided in this page to build an Anaconda package. You must complete these procedures on each package that you want to build. The instructions to build the package are based on the following distribution:

*   Ubuntu (16.04, 16.10)

_**Notes:**_

* _The Python version must use major.minor (<x.y>) format. For example, 3.6, 3.5, or 2.7._

* _The procedures documented here provide steps to build a package with basic conda-build functionalities. For advanced topics about conda-build, see the official documentation at: https://conda.io/docs/building/build.html._

* _Use a standard permission user role to complete the build procedures, unless otherwise specified._

* _The `/<source_root>/` directory that is mentioned in the procedures is a temporary writable directory. You can place the directory at any location._

* _Use Python 3.5 recipes to build Python 3.6 packages, as Python 3.6 packages are not supported by conda skeleton._

### 1. Installing Anaconda Package

Complete the following steps to install the Anaconda package:

1. Search the package that you want to install at https://anaconda.org/. 
If the package is platform sensitive. For example, if the platform is not noarch, then you must build the package by using the recipe provided in [step 2](#2-building-the-package-from-recipe). Otherwise, you can also try to install the package in a temporary environment, `temp_env`.

2. Run the following command to install the package:

**Note:** If you want to install the package in an Anaconda root environment, then you must skip the `source activate temp_env` command.

```shell
$ conda create -n temp_env python=<x.y>
$ source activate temp_env
(temp_env) $ conda install <package-name>
(temp_env) $ source deactivate
```

3. Run the following `file` command to check whether the package contains any `x86_64 binaries` or `libraries`:
```shell
cd /<source_root>/miniconda3/pkgs/<package-name>-<version>_<build>/
for dir in `find . -type d`; do file $dir/*; done
...
```
Complete any one of the following steps:
* If the package contains `x86_64 binaries` or `libraries`, then the following message is displayed:
 ```
lib/some-file.so:      ELF 64-bit LSB shared object, x86-64, version 1 (SYSV), dynamically linked, not stripped
bin/some-executable:   ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 2.6.9, not stripped
```
You must build the package by using the recipe provided in [step 2](#2-building-the-package-from-recipe). 

* If the package does not contain `x86_64 binaries` or `libraries`, then you can install the package. However, if any of the tests fail, then you must build the package again by using the recipe provided in [step 2](#2-building-the-package-from-recipe). 

**Note:** To avoid repeating the building process, you must save the package in the local repository.
```shell
cp /<source_root>/miniconda3/pkgs/<package-name>-<version>_<build>.tar.bz2 /<source_root>/miniconda3/conda-bld/linux-64
conda index /<source_root>/miniconda3/conda-bld/
```

# 2. Building Anaconda Package from Recipe

## 2.1. Creating Recipe

Complete the following steps to create a build recipe:

1. Run the following command to automatically create a recipe for the package:

```shell
conda skeleton pypi --python-version <x.y> <package-name>
```
2. Complete any one of the following steps, based on whether the command fails or succeeds: 
* If the command succeeds, then a new directory, `<package-name>` is created. The directory must contain `meta.yaml` and `build.sh` files. If the files are present in the directory, then you can complete the steps provided in section 2.2, and use the directory as the recipe.

```shell
mv <package-name> <package-name-recipe>
```

* If the command fails, then any one of the following error messages are displayed:

  * Error 1: `Error: Could not find any versions of package <package-name>`
  * Error 2: `Error: command failed: /<source_root>/miniconda3/conda-bld/...`
You must complete the steps provided in the 

##### 2.1.1 Troubleshooting Error 1: `Could not find any versions of package <package-name>`

**Problem**:
The error message is displayed when `<package-name>` cannot be found in the `PyPI` repository. You must double-check whether the package name is spelled correctly. You can also replace underscores `_` with dashes `-` in the package name and run the `conda skeleton pypi` again. If the command fails and displays the same error message again, then you must complete any one of the following steps to create the recipe:


**Note:** 
* Generally, the `conda-build` command converts letter cases automatically, but the package name, `Django` is an exception. You must use `Django`, starting with an uppercase letter, as the package name when you run the command.

* Generally, `tarball` recipes are updated and latest as compared to the repo recipes. So, you must use the `tarball` recipe first.

**Approach 1.** Getting recipe from Anaconda package tarball

   First get the Anaconda package tarball by using `conda install` command in a temporary environment.

   ```shell
   $ conda create -n temp_env python=<x.y>
   $ source activate temp_env
   (temp_env) $ conda install <package-name>
   (temp_env) $ source deactivate
   ```

   The tarball will be untarred automatically in the `/<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/` directory. search the `info` folder under this directory. If a directory `recipe` exists, use it as the recipe.

   ```shell
   $ ls /<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/info
   $ cp -r /<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/info/recipe <package-name-recipe>
   ```

   Or if a tarball `recipe.tar` exists in the `info` folder, untar and use it as the recipe.

   ```shell
   $ ls /<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/info
   $ tar xvf /<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/info/recipe.tar -C .
   $ mv recipe <package-name-recipe>
   ```

**Approach 2.** Getting recipe from conda-recipe repo

   If the recipe exists in https://github.com/conda/conda-recipes, use the recipe there.
   ```shell
   cp -r conda-recipes/path/to/<package-name> <package-name-recipe>
   ```

##### 2.1.2 For error 2, follow the instruction below:

The error is usually caused by missing dependencies in the test phase. We can first temporarily disable the test by editing `pypi.py`.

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

Then create the recipe again

```shell
conda skeleton pypi <package-name> --python-version <x.y>
mv <package-name> <package-name-recipe>
```

Then add those missing dependencies, for example, building dependencies `req1` and `req2`, runtime dependencies `req3` and `req4`, to the requirements section of `meta.yaml`. Also, make sure those dependency packages are already built in the local repository. refer to the package's homepage or PyPI page for the complete list of dependencies.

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

**Note:** The cause of the error, i.e., missing dependencies in the recipe, is not z specific. Building packages on other platforms might also encounter the same problem.

#### 2.2. Building Package from Recipe

Try building the package using the following command. If the build succeeds, an Anaconda package will be added automatically to the local repository at `/<source_root>/miniconda3/conda-bld/linux-64/`.

```shell
conda build <package-name-recipe> --python <x.y>
```

Otherwise, if errors occur, refer to its error message, [tutorial to build a package on x86_64 machine](http://conda-test.pydata.org/docs/build_tutorials/pkgs.html) or [z fixes for special packages](linklater) for more information.

#### 2.3. Verifying Package

Search the package in the local repository

```shell
conda search -c file://<source_root>/miniconda3/conda-bld --override-channels <package-name>
```

Try install the package in a virtual environment
```shell
$ conda create -n <test-env> python=<x.y>
$ source activate <test-env>
(<test-env>) $ conda install <package-name>
```

Then test your own use case in that virtual environment.
