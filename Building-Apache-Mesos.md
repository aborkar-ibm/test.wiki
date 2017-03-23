<!---PACKAGE:Apache Mesos--->
<!---DISTRO:SLES 12.x:1.0.1--->
<!---DISTRO:RHEL 7.x:1.0.1--->
<!---DISTRO:Ubuntu 16.x:1.0.1--->

# Building Apache Mesos
The instructions provided below specify the steps to build Apache Mesos version 1.2.0 on IBM z Systems for following distributions:

* RHEL (7.1, 7.2, 7.3) 
* SLES (12 SP1, 12 SP2)
* Ubuntu (16.04, 16.10) 


_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory /\<source_root\>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_


## Step 1: Building and Installing Apache Mesos
##### 1.1) Install dependencies
* RHEL (7.1, 7.2, 7.3) 

    With IBM JDK:
    
    	sudo yum install -y make git tar wget java-1.8.0-ibm-devel.s390x gcc gcc-c++ patch libzip-devel zlib-devel libcurl-devel apr apr-util apr-devel subversion subversion-devel cyrus-sasl-md5 cyrus-sasl-devel python-devel which autoconf automake libtool bzip2
    

    With Open JDK:
    
		sudo yum install -y make git tar wget java-1.8.0-openjdk-devel gcc gcc-c++ patch libzip-devel zlib-devel libcurl-devel apr apr-util apr-devel subversion subversion-devel cyrus-sasl-md5 cyrus-sasl-devel python-devel which autoconf automake libtool bzip2
 
   
* SLES (12 SP1, 12 SP2) 

	With IBM JDK:

	    sudo zypper install -y wget tar gcc gcc-c++ git patch java-1_8_0-ibm java-1_8_0-ibm-devel libzypp-devel libapr1 libapr1-devel subversion subversion-devel cyrus-sasl-devel cyrus-sasl-crammd5 python-devel libclang autoconf automake libtool bzip2

    With Open JDK:
    
	    sudo zypper install -y wget tar gcc gcc-c++ git patch java-1_8_0-openjdk-devel libzypp-devel libapr1 libapr1-devel subversion subversion-devel cyrus-sasl-devel cyrus-sasl-crammd5 python-devel libclang autoconf automake libtool bzip2
 

* Ubuntu (16.04, 16.10)

	With IBM JDK:

	    sudo apt-get update
    	sudo apt-get install -y tar wget git build-essential python-dev  libcurl4-nss-dev libsasl2-dev libsasl2-modules maven libapr1-dev libsvn-dev zlib1g-dev libssl-dev autoconf automake libtool bzip2

	Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.

    With Open JDK:

	    sudo apt-get update
    	sudo apt-get install -y tar wget git build-essential python-dev openjdk-8-jdk libcurl4-nss-dev libsasl2-dev libsasl2-modules maven libapr1-dev libsvn-dev zlib1g-dev libssl-dev autoconf automake libtool bzip2    

 
##### Set environment variables
```bash
export JAVA_HOME=<path to java>
export PATH=$JAVA_HOME/bin:$PATH
```   

*  Install Maven using the following steps (on RHEL and SLES only)

    ```bash
    cd /<source_root>/
    wget http://www-us.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
    tar zxvf apache-maven-3.3.9-bin.tar.gz
    export PATH=/<source_root>/apache-maven-3.3.9/bin:$PATH
    ```
*  Docker are prerequisites for Apache Mesos test cases. 
   

##### 1.2) Download source code and apply patch as given below
```bash
    cd /<source_root>/
    git clone https://github.com/apache/mesos
    cd mesos/
    git checkout 1.2.0
    wget https://reviews.apache.org/r/51053/diff/raw/ -O patch
    git apply patch
```      

##### 1.3) Update the files

      cd /<source_root>/mesos

Modify `src/java/mesos.pom.in`:
```diff
@@ -131,6 +131,7 @@
       <plugin>
         <artifactId>maven-javadoc-plugin</artifactId>
         <configuration>
+          <maxmemory>256m</maxmemory>
           <sourcepath>@abs_top_srcdir@/src/java/src:@abs_top_builddir@/src/java/generated</sourcepath>
           <subpackages>org.apache.mesos</subpackages>
```
Modify `configure.ac` to support both IBM JDK and Open JDK:
```diff
@@ -1030,7 +1030,8 @@ __EOF__
       AC_MSG_NOTICE([using JAVA_HOME=$JAVA_HOME])
     fi
   fi
-
+# Determine if current JDK is IBMJDK or not.
+  test -f $JAVA_HOME/include/jniport.h; IS_IBMJDK=$?
   # Determine linker flags for Java if not set.
   if test "$OS_NAME" = "darwin"; then
     dir="$JAVA_HOME/jre/lib/server"
@@ -1038,10 +1039,17 @@ __EOF__
     JAVA_JVM_LIBRARY=$dir/libjvm.dylib
   elif test "$OS_NAME" = "linux"; then
     for arch in amd64 i386 arm aarch64 ppc64 ppc64le s390 s390x; do
-      dir="$JAVA_HOME/jre/lib/$arch/server"
+      if test "$IS_IBMJDK" = "1"; then
+        dir="$JAVA_HOME/jre/lib/$arch/server"
+      else
+        dir="$JAVA_HOME/jre/lib/$arch/default"
+      fi
       if test -e "$dir"; then
        # Note that these are libtool specific flags.
        JAVA_TEST_LDFLAGS="-L$dir -R$dir -Wl,-ljvm"
+        if test "$IS_IBMJDK" = "0"; then
+          JAVA_TEST_LDFLAGS="$JAVA_TEST_LDFLAGS -ldl"
+        fi
        JAVA_JVM_LIBRARY=$dir/libjvm.so
        break;
       fi
```
##### 1.4) Build and Install Apache Mesos
```bash
    cd /<source_root>/mesos
    ./bootstrap
    mkdir build
    cd build
    ../configure
    make
    # Install (Optional).
    sudo make install
```

## Step 2: Testing (Optional)
_**NOTE:**_
_Test cases need to be executed as root user._

##### 2.1)  Steps to prepare images required for Apache Mesos test cases

Test cases of Apache Mesos uses the following images: alpine, mesosphere/alpine-expect, mesosphere/inky, mesosphere/test-executor and tnachen/test-executor. Dockerfiles for each of these images is given below 

* Dockerfile for image **alpine**
    ```
    FROM s390x/busybox

    RUN mkdir /sbin
    RUN ln -s /bin/ifconfig /sbin/ifconfig

    ```
* Dockerfile for image **mesosphere/alpine-expect**
    ```
    FROM s390x/debian

    RUN apt-get update
    RUN apt-get install -y expect
    ```
* Dockerfile for image **mesosphere/inky**
    ```bash
    FROM s390x/busybox

    CMD ["inky"]
    ENTRYPOINT ["echo"]
    ```
* Dockerfile for both the images **mesosphere/test-executor** and **tnachen/test-executor** 
    ```
	FROM s390x/debian
	RUN apt-get update
	RUN apt-get install -y wget tar git make libnss-myhostname
	WORKDIR /root
	RUN wget https://storage.googleapis.com/golang/go1.7.1.linux-s390x.tar.gz
	RUN tar -xzf go1.7.1.linux-s390x.tar.gz
	ENV PATH $PATH:/root/go/bin
	ENV GOROOT /root/go
	ENV GOPATH /root
	ENV CC gcc
	RUN mkdir -p src/github.com/mesos/mesos-go
	WORKDIR /root/src
	RUN git clone https://github.com/tnachen/go-mesos.git github.com/mesos/mesos-go
	WORKDIR /root/src/github.com/mesos/mesos-go/examples/
	RUN go get github.com/tools/godep
	ENV PATH $PATH:/root/bin
	RUN godep restore && go install ./...
	RUN sed -i 's/RACE := -race//g' Makefile
	RUN sed -i 's/$(RACE)//g' Makefile
	RUN make
	RUN cp /root/src/github.com/mesos/mesos-go/examples/_output/executor /bin/test-executor
    ```

* Command to create image from Dockerfile is
    ```bash
    docker build -t <name_of_image> .
    ```
* Steps to save images to `/opt/docker/images`
    ```bash
	mkdir -p /opt/docker/images
	docker pull s390x/debian
	mkdir -p /opt/docker/images/s390x
	docker save s390x/debian >> /opt/docker/images/s390x/debian.tar
	# Save alpine image created in previous step
	docker save alpine >> /opt/docker/images/alpine.tar
	# Save the mesosphere/inky image created in previous step
	mkdir -p /opt/docker/images/mesosphere
	docker save mesosphere/inky >> /opt/docker/images/mesosphere/inky.tar
    ```
##### 2.2) Modify docker_registry flag
In file ```/<source_root>/mesos/src/slave/flags.cpp```, docker_registry flag is by default set to local path ```/opt/docker/images```, where images are expected to be saved using docker save as given below. This flag can either be modified to any other local path or docker registry server URL as follows

```diff
@@ -136,7 +136,7 @@ mesos::internal::slave::Flags::Flags()
       "registry server url (i.e: `https://registry.docker.io`), or a local\n"
       "path (i.e: `/tmp/docker/images`) in which Docker image archives\n"
       "(result of `docker save`) are stored.",
-      "/opt/docker/images");
+      "<docker_registry_url/any_local_path>");

``` 


##### 2.3) Modify ```/<source_root>/mesos/src/tests/health_check_tests.cpp``` file (Only for RHEL 7.1, 7.2). This docker_registry flag should have same value as that used in section 2.2

```diff
@@ -396,7 +396,7 @@ TEST_F(HealthCheckTest, ROOT_HealthyTaskWithContainerImage)
   slave::Flags agentFlags = CreateSlaveFlags();
   agentFlags.isolation = "docker/runtime,filesystem/linux";
   agentFlags.image_providers = "docker";
-  agentFlags.docker_registry = directory;
+  agentFlags.docker_registry = "/opt/docker/images";
   agentFlags.docker_store_dir = path::join(os::getcwd(), "store");


```
##### 2.4) Modify files for unit test

* Modify `src/linux/ldcache.cpp`

```diff
@@ -117,7 +117,7 @@ struct HeaderNew

 struct EntryNew
 {
-  int16_t flags;        // Flags bits determine arch and library type.
+  int32_t flags;        // Flags bits determine arch and library type.
   uint32_t key;         // String table index.
```
* Modify `src/python/native_common/ext_modules.py.in`
```diff
@@ -31,7 +31,7 @@ def _create_module(module_name):
     ext_common_dir = os.path.join(
         'src', 'python', 'native_common')

-    leveldb = os.path.join('3rdparty', 'leveldb-1.4')
+    leveldb = os.path.join('3rdparty', 'leveldb-1.19')
     zookeeper = os.path.join('3rdparty', 'zookeeper-3.4.8', 'src', 'c')
     libprocess = os.path.join('3rdparty', 'libprocess')

@@ -74,7 +74,7 @@ def _create_module(module_name):
     # For leveldb, we need to check for the presence of libleveldb.a, since
     # it is possible to disable leveldb inside mesos.
     libglog = os.path.join(abs_top_builddir, glog, '.libs', 'libglog.a')
-    libleveldb = os.path.join(abs_top_builddir, leveldb, 'libleveldb.a')
+    libleveldb = os.path.join(abs_top_builddir, leveldb, 'out-static', 'libleveldb.a')
     libzookeeper = os.path.join(
         abs_top_builddir, zookeeper, '.libs', 'libzookeeper_mt.a')

```
* Modify `src/slave/cmake/FindCurl.cmake`
```diff
@@ -51,7 +51,10 @@ find_path(CURL_INCLUDE_DIR curl.h ${POSSIBLE_CURL_INCLUDE_DIRS})
 set(POSSIBLE_CURL_LIB_DIRS
   ${POSSIBLE_CURL_LIB_DIRS}
   /usr/lib
-  /usr/lib/x86_64-linux-gnu
+  /usr/lib,
+  /usr/lib64,
+  /lib,
+  /lib64/,
   /usr/local/lib
   )
```
* Modify `src/slave/flags.cpp`
```diff
@@ -147,7 +147,15 @@ mesos::internal::slave::Flags::Flags()
       "appc_store_dir",
       "Directory the appc provisioner will store images in.\n",
       path::join(os::temp(), "mesos", "store", "appc"));
-
+#if defined(__s390x__)
+  add(&Flags::docker_registry,
+      "docker_registry",
+      "The default url for pulling Docker images. It could either be a Docker\n"
+      "registry server url (i.e: `https://registry.docker.io`), or a local\n"
+      "path (i.e: `/tmp/docker/images`) in which Docker image archives\n"
+      "(result of `docker save`) are stored.",
+      "/opt/docker/images");
+#else
   add(&Flags::docker_registry,
       "docker_registry",
       "The default url for pulling Docker images. It could either be a Docker\n"
@@ -155,7 +163,7 @@ mesos::internal::slave::Flags::Flags()
       "path (i.e: `/tmp/docker/images`) in which Docker image archives\n"
       "(result of `docker save`) are stored.",
       "https://registry-1.docker.io");
-
+#endif
   add(&Flags::docker_store_dir,
       "docker_store_dir",
       "Directory the Docker provisioner will store images in",

```
* Modify `src/tests/containerizer/appc_spec_tests.cpp`
```diff
@@ -37,6 +37,48 @@ class AppcSpecTest : public TemporaryDirectoryTest {};

 TEST_F(AppcSpecTest, ValidateImageManifest)
 {
+#if defined(__s390x__)
+  Try<JSON::Object> json = JSON::parse<JSON::Object>(
+      R"~(
+        {
+          "acKind": "ImageManifest",
+          "acVersion": "0.6.1",
+          "name": "foo.com/bar",
+          "labels": [
+            {
+              "name": "version",
+              "value": "1.0.0"
+            },
+            {
+              "name": "arch",
+              "value": "s390x"
+            },
+            {
+              "name": "os",
+              "value": "linux"
+            }
+          ],
+          "app" : {
+            "workingDirectory": "/opt/work",
+            "environment": [
+               {
+                 "name": "REDUCE_WORKER_DEBUG",
+                 "value": "true"
+               }
+            ],
+            "exec": [
+              "/usr/bin/sh",
+              "--quiet"
+            ]
+          },
+          "annotations": [
+            {
+              "name": "created",
+              "value": "1438983392"
+            }
+          ]
+        })~");
+#else
   Try<JSON::Object> json = JSON::parse<JSON::Object>(
       R"~(
         {
@@ -77,7 +119,7 @@ TEST_F(AppcSpecTest, ValidateImageManifest)
             }
           ]
         })~");
-
+#endif
   ASSERT_SOME(json);
```
* Modify `src/tests/containerizer/docker_volume_isolator_tests.cpp`
```diff
@@ -881,7 +881,11 @@ TEST_F(DockerVolumeIsolatorTest,

   Image image;
   image.set_type(Image::DOCKER);
+#if defined(__s390x__)
+  image.mutable_docker()->set_name("s390x/debian");
+#else
   image.mutable_docker()->set_name("alpine");
+#endif

   ContainerInfo containerInfo;
   containerInfo.set_type(ContainerInfo::MESOS);
@@ -1021,8 +1025,11 @@ TEST_F(DockerVolumeIsolatorTest,

   Image image;
   image.set_type(Image::DOCKER);
+#if defined(__s390x__)
+  image.mutable_docker()->set_name("s390x/debian");
+#else
   image.mutable_docker()->set_name("alpine");
-
+#endif
   ContainerInfo containerInfo;
   containerInfo.set_type(ContainerInfo::MESOS);
```
* Modify `src/tests/containerizer/provisioner_appc_tests.cpp`
```diff
@@ -86,10 +86,17 @@ namespace tests {
  * @param os Operating system(e.g, linux).
  * @return Appc protobuff message object.
  */
+#if defined(__s390x__)
+static Image::Appc getAppcImage(
+    const string& name,
+    const string& arch = "s390x",
+    const string& os = "linux")
+#else
 static Image::Appc getAppcImage(
     const string& name,
     const string& arch = "amd64",
     const string& os = "linux")
+#endif
 {
   Image::Appc appc;
   appc.set_name(name);
@@ -192,8 +199,11 @@ protected:

     Label arch;
     arch.set_key("arch");
+#if defined(__s390x__)
+    arch.set_value("s390x");
+#else
     arch.set_value("amd64");
-
+#endif
     Label os;
     os.set_key("os");
     os.set_value("linux");
@@ -212,6 +222,36 @@ protected:
   // ability for customizing manifests for fixtures.
   virtual JSON::Value getManifest() const
   {
+#if defined(__s390x__)
+    return JSON::parse(
+        R"~(
+        {
+        "acKind": "ImageManifest",
+        "acVersion": "0.6.1",
+        "name": "foo.com/bar",
+        "labels": [
+        {
+            "name": "version",
+            "value": "1.0.0"
+          },
+          {
+            "name": "arch",
+            "value": "s390x"
+          },
+          {
+            "name": "os",
+            "value": "linux"
+          }
+        ],
+        "annotations": [
+          {
+            "name": "created",
+            "value": "1438983392"
+          }
+        ]
+      })~").get();
+
+#else
     return JSON::parse(
         R"~(
         {

@@ -239,6 +279,7 @@ protected:
             }
           ]
         })~").get();
+#endif
   }
 };

@@ -684,7 +725,37 @@ protected:
         "%s:%d/TestAppcImageServer/image",
         stringify(server.self().address.ip),
         server.self().address.port).get();
+#if defined(__s390x__)
+    const string manifest = strings::format(
+        R"~(
+        {
+          "acKind": "ImageManifest",
+            "acVersion": "0.6.1",
+            "name": "%s",
+            "labels": [
+            {
+              "name": "version",
+              "value": "latest"
+            },
+            {
+              "name": "arch",
+              "value": "s390x"
+            },
+            {
+              "name": "os",
+              "value": "linux"
+            }
+          ],
+            "annotations": [
+            {
+              "name": "created",
+              "value": "1438983392"
+            }
+          ]
+        })~",
+        imageName).get();

+#else
     const string manifest = strings::format(
         R"~(
         {
@@ -713,7 +784,7 @@ protected:
           ]
         })~",
         imageName).get();
-
+#endif
     return JSON::parse(manifest).get();
   }

@@ -765,8 +836,11 @@ protected:
 TEST_F(AppcImageFetcherTest, CURL_SimpleHttpFetch)
 {
   const string imageName = "image";
-
+#if defined(__s390x__)
+  const string imageBundleName = imageName + "-latest-linux-s390x.aci";
+#else
   const string imageBundleName = imageName + "-latest-linux-amd64.aci";
+#endif

   // Use the default server directory of the image server.
   const Path serverDir(path::join(os::getcwd(), "server"));
@@ -832,8 +906,11 @@ TEST_F(AppcImageFetcherTest, CURL_SimpleHttpFetch)
 TEST_F(AppcImageFetcherTest, SimpleFileFetch)
 {
   const string imageName = "image";
-
+#if defined(__s390x__)
+  const string imageBundleName = imageName + "-latest-linux-s390x.aci";
+#else
   const string imageBundleName = imageName + "-latest-linux-amd64.aci";
+#endif

   // This represents the directory where images volume could be mounted.
   const string imageDirMountPath(path::join(os::getcwd(), "mnt"));
@@ -898,6 +975,42 @@ protected:
   void prepareImageBundle(const string& imageName, const string& mntDir)
   {
     // TODO(jojy): Consider parameterizing the labels for image name decoration.
+#if defined(__s390x__)
+    const string imageBundleName = imageName + "-latest-linux-s390x.aci";
+
+    const string imagesPath = path::join(mntDir, "images");
+    const string imagePath = path::join(imagesPath, imageBundleName);
+
+    const string manifest = strings::format(
+        R"~(
+        {
+          "acKind": "ImageManifest",
+            "acVersion": "0.6.1",
+            "name": "%s",
+            "labels": [
+            {
+              "name": "version",
+              "value": "latest"
+            },
+            {
+              "name": "arch",
+              "value": "s390x"
+            },
+            {
+              "name": "os",
+              "value": "linux"
+            }
+          ],
+            "annotations": [
+            {
+              "name": "created",
+              "value": "1438983392"
+            }
+          ]
+       })~",
+        imageName).get();
+
+#else
     const string imageBundleName = imageName + "-latest-linux-amd64.aci";

     const string imagesPath = path::join(mntDir, "images");
@@ -931,7 +1044,7 @@ protected:
           ]
         })~",
         imageName).get();
-
+#endif
     const string rootfsPath = path::join(imagePath, "rootfs");

     // Setup image on the server.
```
* Modify `src/tests/containerizer/provisioner_docker_tests.cpp`
```diff
@@ -219,7 +219,11 @@ TEST_F(ProvisionerDockerLocalStoreTest, MetadataManagerInitialization)

   Image image;
   image.set_type(Image::DOCKER);
+#if defined(__s390x__)
+  image.mutable_docker()->set_name("s390x/debian");
+#else
   image.mutable_docker()->set_name("abc");
+#endif

   Future<slave::ImageInfo> imageInfo = store.get()->get(image, COPY_BACKEND);
   AWAIT_READY(imageInfo);
@@ -252,7 +256,11 @@ TEST_F(ProvisionerDockerLocalStoreTest, MissingLayer)

   Image image;
   image.set_type(Image::DOCKER);
+#if defined(__s390x__)
+  image.mutable_docker()->set_name("s390x/debian");
+#else
   image.mutable_docker()->set_name("abc");
+#endif

   Future<slave::ImageInfo> imageInfo = store.get()->get(
       image, flags.image_provisioner_backend.get());
@@ -419,7 +427,11 @@ TEST_F(ProvisionerDockerPullerTest, ROOT_LocalPullerSimpleCommand)

   Image image;
   image.set_type(Image::DOCKER);
+#if defined(__s390x__)
+  image.mutable_docker()->set_name("s390x/debian");
+#else
   image.mutable_docker()->set_name("alpine");
+#endif

   ContainerInfo* container = task.mutable_container();
   container->set_type(ContainerInfo::MESOS);
@@ -496,7 +508,11 @@ TEST_F(ProvisionerDockerPullerTest, ROOT_INTERNET_CURL_SimpleCommand)

   Image image;
   image.set_type(Image::DOCKER);
+#if defined(__s390x__)
+  image.mutable_docker()->set_name("s390x/debian");
+#else
   image.mutable_docker()->set_name("library/alpine");
+#endif

   ContainerInfo* container = task.mutable_container();
   container->set_type(ContainerInfo::MESOS);
@@ -571,7 +587,11 @@ TEST_F(ProvisionerDockerPullerTest, ROOT_INTERNET_CURL_Normalize)

   Image image;
   image.set_type(Image::DOCKER);
+#if defined(__s390x__)
+  image.mutable_docker()->set_name("s390x/debian");
+#else
   image.mutable_docker()->set_name("alpine");
+#endif

   ContainerInfo* container = task.mutable_container();
   container->set_type(ContainerInfo::MESOS);
@@ -645,7 +665,11 @@ TEST_F(ProvisionerDockerPullerTest, ROOT_INTERNET_CURL_ScratchImage)

   // 'hello-world' is a scratch image. It contains only one
   // binary 'hello' in its rootfs.
+#if defined(__s390x__)
+  image.mutable_docker()->set_name("s390x/debian");
+#else
   image.mutable_docker()->set_name("hello-world");
+#endif

   ContainerInfo* container = task.mutable_container();
   container->set_type(ContainerInfo::MESOS);
@@ -839,8 +863,11 @@ TEST_F(ProvisionerDockerPullerTest, ROOT_INTERNET_CURL_ImageDigest)

   Image image;
   image.set_type(Image::DOCKER);
+#if defined(__s390x__)
+  image.mutable_docker()->set_name("s390x/debian");
+#else
   image.mutable_docker()->set_name("library/alpine@" + digest);
-
+#endif
   ContainerInfo* container = task.mutable_container();
   container->set_type(ContainerInfo::MESOS);
   container->mutable_mesos()->mutable_image()->CopyFrom(image);
```


##### 2.5) Run test cases
```bash
cd /<source_root>/mesos/build
make check -k
```

_**NOTE:**_ 
 
_1. In case of any test case failures, execute the failed test case individually as given below_

```bash
cd /<source_root>/mesos/build
./bin/mesos-tests.sh --gtest_filter=<test_case>
```

_2. If the docker containers on your machine takes longer time to release the resources after exiting, then are chances of following 2 test case failures: ```DockerContainerizerTest.ROOT_DOCKER_NC_PortMapping, DockerTest.ROOT_DOCKER_CheckPortResource```_

_3. In case of the following test case failures: ```CgroupsAnyHierarchyWithCpuMemoryTest.ROOT_CGROUPS_Listen, CgroupsAnyHierarchyMemoryPressureTest.ROOT_IncreaseRSS``` execute ```swapoff -a``` command on your machine._

_4. If many test case failures related to ```LinuxFilesystemIsolatorTest``` occurs, there will be folders with patterns like ```dRmDeG```, ```p2Bc9U```, ```mesos-ALxExf``` accumulated in ```/tmp``` folder. Please delete such folders and execute the failed test cases individually._

_5. If you find test case failure related to slave showing following error message, this could be because of slow response of docker, try to restart docker service and try executing these test case individually._
```
    Value of: (response).get().status
    Actual: "503 Service Unavailable"
    Expected: OK().status
    Which is: "200 OK"
    Agent has not finished recovery
```

_6. Make sure ```/etc/hosts``` file have entry with following details: 
```<ipaddress> <Fully Qualified Domain Name> <hostname>```_

_7.```ContainerizerTest.ROOT_CGROUPS_BalloonFramework``` test case fails if 5432 port is already in use. Port can be changed in file ```/<source_root>/mesos/src/tests/balloon_framework_test.sh```_

_8. There are chances that ```CgroupsAnyHierarchyMemoryPressureTest.ROOT_IncreaseRSS``` test case might fail.
https://issues.apache.org/jira/browse/MESOS-3160_

## Step 3: Run Apache Mesos
##### 3.1) Start master
```bash
cd /<source_root>/mesos/build
sudo ./bin/mesos-master.sh --ip=<ip_address> --work_dir=/var/lib/mesos
```
_**NOTE:**  Ensure work directory exists and has required permissions_

##### 3.2) Start slave
```bash
cd /<source_root>/mesos/build
sudo ./bin/mesos-agent.sh --master=<ip_address>:5050 --work_dir=/var/lib/mesos
```

##### 3.3) Web UI

Open "http://\<ip_address\>:5050" in your browser.

## Reference:

[http://mesos.apache.org/](http://mesos.apache.org/)
