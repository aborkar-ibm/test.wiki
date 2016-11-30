<!---PACKAGE:Apache Mesos--->
<!---DISTRO:SLES 12:0.28.x--->
<!---DISTRO:RHEL 7.1:0.28.x--->
<!---DISTRO:Ubuntu 16.x:0.28.x--->

# Building Apache Mesos
The instructions provided below specify the steps to build Apache Mesos version 1.0.x on IBM z Systems for RHEL 7.2, SLES 12-SP1 and Ubuntu 16.04. 


##### General Notes:
i) When following the steps below please use a standard permission user unless otherwise specified.

ii) A directory  ```/<source_root>/ ``` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it.

## Step 1 : Building and Installing Apache Mesos
####1.1) Install dependencies
•	RHEL 7.2 
```
sudo yum install -y make git tar wget java-1.8.0-openjdk-devel gcc gcc-c++ patch libzip-devel zlib-devel libcurl-devel apr apr-util apr-devel subversion subversion-devel cyrus-sasl-md5 python-devel which autoconf automake libtool bzip2
```
##### Set environment variables
```
export JAVA_HOME=/usr/lib/jvm/java-1.8.0
export PATH=/usr/lib/jvm/java-1.8.0/bin:$PATH
```
•	SLES 12-SP1 
```
sudo zypper install -y wget tar gcc gcc-c++ git patch java-1_8_0-openjdk-devel libzypp-devel libapr1 libapr1-devel subversion subversion-devel cyrus-sasl-devel cyrus-sasl-crammd5 python-devel libclang autoconf automake libtool bzip2
```
##### Set environment variables
```
export JAVA_HOME=/usr/lib64/jvm/java-1.8.0
export PATH=/usr/lib64/jvm/java-1.8.0/bin:$PATH
```
•	Ubuntu 16.04
```
sudo apt-get install -y tar wget git build-essential python-dev openjdk-8-jdk libcurl4-nss-dev libsasl2-dev libsasl2-modules maven libapr1-dev libsvn-dev zlib1g-dev libssl-dev autoconf automake libtool bzip2
```

##### Install Maven using the following steps on SLES 12-SP1 and RHEL 7.2 only
```
cd /<source_root>/
wget http://apache.parentingamerica.com/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
tar zxvf apache-maven-3.3.9-bin.tar.gz
export PATH=/<source_root>/apache-maven-3.3.9/bin:$PATH
```

####1.2) Download source code and apply patch as given below 
```
cd /<source_root>/
git clone https://github.com/linux-on-ibm-z/mesos
cd mesos/
git checkout 1.0.x
wget https://reviews.apache.org/r/51053/diff/raw/
git apply index.html
```

####1.3) Build and Install Apache Mesos
```
cd /<source_root>/mesos
./bootstrap
mkdir build
cd build
../configure
make
sudo make install
```

## Step 2: Testing (Optional)
####2.1) Prerequisites
Hadoop and Docker are prerequisites for Apache Mesos test cases. 
Hadoop can be installed from [link](https://github.com/linux-on-ibm-z/docs/wiki/Building-Apache-Hadoop-2.7.1).

Test cases need to be executed as root user.
####2.2)  Instructions for preparing the images required for Mesos test cases are given below.
Create a file with name as Dockerfile with content given below for each image. 
And command to create image from Dockerfile is
```
docker build -t <name_of_image> .
```
Content of Dockerfile for image name alpine
```
FROM s390x/busybox

RUN mkdir /sbin
RUN ln -s /bin/ifconfig /sbin/ifconfig

```
Content of Dockerfile for image name mesosphere/alpine-expect
```
FROM s390x/debian

RUN apt-get update
RUN apt-get install -y expect
```
Content of Dockerfile for image name mesosphere/inky 
```
FROM s390x/busybox

CMD ["inky"]
ENTRYPOINT ["echo"]
```
Content of Dockerfile for image name mesosphere/test-executor and tnachen/test-executor 
```
FROM sles:12

RUN zypper install -y wget tar git make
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
####2.3) In file ```/<source_root>/mesos/src/slave/flags.cpp``` at line number 139 the value can be either changed to your docker registry url or you can save your images as tar files to path /opt/docker/images as given below
```
mkdir -p /opt/docker/images
docker pull s390x/debian
mkdir /opt/docker/images/s390x
docker save s390x/debian >> /opt/docker/images/s390x/debian.tar
# Save alpine image created in previous step
docker save alpine >> /opt/docker/images/alpine.tar
# Save the mesosphere/inky image created in previous step
mkdir /opt/docker/images/mesosphere
docker save mesosphere/inky >> /opt/docker/images/mesosphere/inky.tar
``` 
####2.4)In file ```/<source_root>/mesos/src/tests/containerizer/rootfs.hpp``` modify the following
•	RHEL 7.2 
```
-      "/lib/x86_64-linux-gnu",
-      "/lib64/ld-linux-x86-64.so.2",
+      "/usr/lib",
+      "/usr/lib64",
+      "/lib",
+      "/lib64",
+      "/lib64/ld64.so.1",
```
•	SLES 12-SP1 
```
-      "/lib/x86_64-linux-gnu",
-      "/lib64/ld-linux-x86-64.so.2",
+      "/usr/lib64/libpcre.so.1",
+      "/lib",
+      "/lib64",
+      "/lib64/ld64.so.1",
```
•	Ubuntu 16.04
```
-      "/lib/x86_64-linux-gnu",
-      "/lib64/ld-linux-x86-64.so.2",
+      "/lib",
+      "/lib64/",
```
####2.5) Run test cases
```
make check -k
```
## Step 3: Run Apache Mesos
####3.1)Start master
```
cd /<source_root>/mesos/build
./bin/mesos-master.sh --ip=<ip_address> --work_dir=/var/lib/mesos
```
Note: Ensure work directory exists and has required permissions

####3.2)Start slave
```
cd /<source_root>/mesos/build
./bin/mesos-slave.sh --master=<ip_address>:5050 --work_dir=/var/lib/mesos
```

####3.3)Web UI

Open "http://\<ip_address\>:5050" in your browser.

## Reference:

[http://mesos.apache.org/](http://mesos.apache.org/)
