# Managing a Package

Use the procedures provided in this page to build an Anaconda package. You must complete these procedures on each package that you want to built. The instructions to build the package are based on the following distributions:

*   Ubuntu (16.04, 16.10)

_**Notes:**_

* _The Python version <x.y> must use major.minor format. For example, 3.6, 3.5, or 2.7._

* _The instructions provide basic conda-build functionalities. For advanced topics about conda-build, see the official documentation at: https://conda.io/docs/building/build.html._

* _Use a standard permission user role to complete the build procedures, unless otherwise specified._

* _The instructions refer to a `/<source_root>/` directory that is a temporary writable directory and can placed at any location._

* _Use Python 3.5 recipes to build Python 3.6 packages, as Python 3.6 packages are not supported by conda skeleton._

### 1. Installing the Package

Complete the following steps to install 

1. Search the package on https://anaconda.org/. 
If the package is platform sensitive. For example, if the platform is not noarch, then you must build the package from recipe following instructions in [step 2](#2-building-the-package-from-recipe). Otherwise try to install the package in a temporary environment, i.e. `temp_env`.

**Note:** If you want to install the package in Anaconda root environment, skip the `source activate temp_env` command.

```shell
$ conda create -n temp_env python=<x.y>
$ source activate temp_env
(temp_env) $ conda install <package-name>
(temp_env) $ source deactivate
```

2. Run the following `file` command to check whether the package contains any x86_64 binaries or libraries:
```shell
cd /<source_root>/miniconda3/pkgs/<package-name>-<version>_<build>/
for dir in `find . -type d`; do file $dir/*; done
...
```

3. If the following message is displayed, then you must please build the package from recipe following instructions in section 2.
```
lib/some-file.so:      ELF 64-bit LSB shared object, x86-64, version 1 (SYSV), dynamically linked, not stripped
bin/some-executable:   ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 2.6.9, not stripped
```

If no x86_64 binaries or libraries are found, please try using the package. If any tests failed, please proceed to section 2 and build the package again from a recipe. Otherwise, the package just installed from the Anaconda repository is ready to use.

To avoid repeating the building process, it is recommanded to keep the package in the local repository.
```shell
cp /<source_root>/miniconda3/pkgs/<package-name>-<version>_<build>.tar.bz2 /<source_root>/miniconda3/conda-bld/linux-64
conda index /<source_root>/miniconda3/conda-bld/
```

### 2. Building the Package from Recipe

#### 2.1. Creating Recipe

Run the following command to automatically create a recipe for the package.

```shell
conda skeleton pypi --python-version <x.y> <package-name>
```

If the command succeeds and a new directory `<package-name>` is created containing at least two files `meta.yaml` and `build.sh`, please proceed to section 2.2 and use the directory as the recipe.

```shell
mv <package-name> <package-name-recipe>
```

Otherwise if the `conda skeleton pypi` command failed, either one of the following errors could appear.

  * Error 1: `Error: Could not find any versions of package <package-name>`
  * Error 2: `Error: command failed: /<source_root>/miniconda3/conda-bld/...`

##### 2.1.1 For error 1, please follow the instruction below:

This error message appears when `<package-name>` cannot be found in the PyPI repository. Before any further action is taken, please double check the spelling and try flipping underscores `_` with dashes `-`. If the command still fails with the same error, try either one of the following two approaches to get the recipe.

**Note:** Usually conda-build will convert letter cases automatically but with the package Django as an exception. Please use `Django`, starting with an uppercase letter, as the package name when calling the command.

**Note:** Usually tarball recipes are more up-to-date than repo recipes. Please try tarball recipe first.

**Approach 1.** Getting recipe from Anaconda package tarball

   First get the Anaconda package tarball by using `conda install` command in a temporary environment.

   ```shell
   $ conda create -n temp_env python=<x.y>
   $ source activate temp_env
   (temp_env) $ conda install <package-name>
   (temp_env) $ source deactivate
   ```

   The tarball will be untarred automatically in the `/<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/` directory. Please search the `info` folder under this directory. If a directory `recipe` exists, please use it as the recipe.

   ```shell
   $ ls /<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/info
   $ cp -r /<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/info/recipe <package-name-recipe>
   ```

   Or if a tarball `recipe.tar` exists in the `info` folder, please untar and use it as the recipe.

   ```shell
   $ ls /<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/info
   $ tar xvf /<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/info/recipe.tar -C .
   $ mv recipe <package-name-recipe>
   ```

**Approach 2.** Getting recipe from conda-recipe repo

   If the recipe exists in https://github.com/conda/conda-recipes, please use the recipe there.
   ```shell
   cp -r conda-recipes/path/to/<package-name> <package-name-recipe>
   ```

##### 2.1.2 For error 2, please follow the instruction below:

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

Then add those missing dependencies, for example, building dependencies `req1` and `req2`, runtime dependencies `req3` and `req4`, to the requirements section of `meta.yaml`. Also, make sure those dependency packages are already built in the local repository. Please refer to the package's homepage or PyPI page for the complete list of dependencies.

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

Otherwise, if errors occur, please refer to its error message, [tutorial to build a package on x86_64 machine](http://conda-test.pydata.org/docs/build_tutorials/pkgs.html) or [z fixes for special packages](linklater) for more information.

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

Then please test your own use case in that virtual environment.
