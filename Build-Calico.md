# Building Calico


The instructions provided below specify the steps to build [Calicoctl](https://github.com/projectcalico/calicoctl) version v1.1.1 on Linux of the IBM z Systems for following distributions:


*    RHEL ( 7.2, )     
*    Ubuntu (16.04) 


_**General Notes:**_     
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Prerequisites
  * Go
  -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).
  * Docker -- Instructions for install Docker can be found [here](https://www.ibm.com/developerworks/linux/linux390/docker.html)
  * etcd  -- Instructions for building etcd can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-etcd)
### Building Calicoctl
### 1. Install the system dependencies

   * For RHEL (7.2)
```shell
   sudo yum install curl git wget tar gcc glibc-static.s390x make
```

 
   * For Ubuntu (16.04)
```shell
   sudo apt-get update
   sudo apt-get install git curl tar gcc wget make
```
   
### 2. Build dependent 3rd part packages

##### 2.1 Build `runit`

```shell
   cd /<source_root>/
   wget http://smarden.org/runit/runit-2.1.2.tar.gz
   tar xvf runit-2.1.2.tar.gz
   cd admin/runit-2.1.2/src
   make load
   cd ../
```
Modify file  `src/load` to add `-static` option to make link statically

```shell
   #!/bin/sh
   # WARNING: This file was auto-generated. Do not edit!
   main="$1"; shift
   exec gcc -s -o "$main" "$main".o -static ${1+"$@"}
```
Then build and pack executable files

```shell
   package/compile
   tar cvf runit.tar command/
   gzip runit.tar
```
This `runit.tar.gz` is used in building `calico/node` docker image.

##### 2.2 Build `glibc`

```shell
   cd /<source_root>/
   git clone https://github.com/sgerrand/docker-glibc-builder
   cd docker-glibc-builder/
```
Modify file `Dockerfile` to use `s390x/ubuntu` base image:

```diff
@@ -1,4 +1,4 @@
-FROM ubuntu-debootstrap:14.04
+FROM s390x/ubuntu
MAINTAINER Sasha Gerrand <github+docker-glibc-builder@sgerrand.com>

```

Build a docker image and then use it to build `glibc`

```shell
   docker build -t glibc-builder .
   docker run --rm -e STDOUT=1 glibc-builder 2.24 /usr/glibc-compat > glibc-bin-2.24.tar.gz
```   

`glibc` package is used in building `calico/node` and other docker images.

### 3. Build `calicoctl` and  `calico/node` image

##### 3.1 Build `go-build`
This builds a docker image `calico/go-build` that is used to build other components.

```shell
   cd /<source_root>/
   mkdir -p calico/src/github.com/projectcalico
   cd calico/src/github.com/projectcalico
   git clone https://github.com/projectcalico/go-build
   cd go-build
   git checkout v0.5
```
Modify `Dockerfile` for s390x

```diff
@@ -1,4 +1,4 @@
-FROM golang:1.8.1-alpine
+FROM tmh1999/alpine-s390x
MAINTAINER Tom Denham <tom@projectcalico.org>

# Install su-exec for use in the entrypoint.sh (so processes run as the right user)
@@ -9,22 +9,25 @@ MAINTAINER Tom Denham <tom@projectcalico.org>
# Install wget for fetching glibc
# Install make for building things
# Install util-linux for column command (used for output formatting).
+RUN apk update
RUN apk add --no-cache su-exec curl bash git mercurial make wget util-linux

+RUN apk add go
# Install glibc
RUN wget -q -O /etc/apk/keys/sgerrand.rsa.pub https://raw.githubusercontent.com/sgerrand/alpine-pkg-glibc/master/sgerrand.rsa.pub
-RUN wget https://github.com/sgerrand/alpine-pkg-glibc/releases/download/2.23-r3/glibc-2.23-r3.apk
-RUN apk add glibc-2.23-r3.apk
+COPY pkg /pkg/
+RUN  cd / && \
+     tar xvf pkg/glibc-bin-2.24.tar.gz && \
+     mv /pkg/ld.so.conf /usr/glibc-compat/etc/   &&  \
+     /usr/glibc-compat/sbin/ldconfig /lib /usr/glibc/usr/lib && \
+     rm -rf /pkg

# Disable cgo so that binaries we build will be fully static.
ENV CGO_ENABLED=0
+ENV GOROOT=/usr/lib/go
+ENV GOPATH=/go
+ENV PATH=$PATH:$GOROOT/bin:$GOPATH/bin

-# Apply patches to Go runtime and recompile.
-# See https://github.com/golang/go/issues/5838 for defails of vfork patch.
-COPY patches/use-clone-vfork-b7edfba429d982e3e065d637334bcc63ad49f8f9.patch \
-     /tmp/use-clone-vfork-b7edfba429d982e3e065d637334bcc63ad49f8f9.patch
-RUN cd /usr/local/go && \
-    patch -p 1 < /tmp/use-clone-vfork-b7edfba429d982e3e065d637334bcc63ad49f8f9.patch
RUN go install -v -a syscall

```

```shell
   mkdir pkg
   cp /<source_root>/docker-glibc-builder/glibc-bin-2.24.tar.gz pkg/
```

Create a file `pkg/ld.so.conf` with follow content:

```shell
     /usr/local/lib
     /usr/glibc-compat/lib
     /usr/lib
     /lib
```
Then  start to build `calico/go-build` image

```shell
   make
```
##### 3.2 Build `calicoctl`
This component  builds  interactive command interface `calicoctl`  and docker image `calico/node`

```shell
   cd /<source_root>/calico/src/github.com/projectcalico
   git clone https://github.com/projectcalico/calicoctl
   cd calicoctl
   git checkout v1.1.1
```
Modify `Makefile.calicoctl` for s390x:

```diff
@@ -6,7 +6,7 @@
###############################################################################
# Determine which OS / ARCH.
OS := $(shell uname -s | tr A-Z a-z)
-ARCH := amd64
+ARCH := s390x
###############################################################################
# Subcomponent versions:
GO_BUILD_VER:=latest
@@ -75,11 +75,11 @@ binary: $(CALICOCTL_FILES) vendor
        GOOS=$(OS) GOARCH=$(ARCH) CGO_ENABLED=0 go build -v $$INSTALL_FLAG -o dist/calicoctl-$(OS)-$(ARCH) $(LDFLAGS) "./calicoctl/calicoctl.go"

dist/calicoctl: $(CALICOCTL_FILES) vendor
-       $(MAKE) dist/calicoctl-linux-amd64
-       mv dist/calicoctl-linux-amd64 dist/calicoctl
+       $(MAKE) dist/calicoctl-linux-s390x
+       mv dist/calicoctl-linux-s390x dist/calicoctl

-dist/calicoctl-linux-amd64: $(CALICOCTL_FILES) vendor
-       $(MAKE) OS=linux ARCH=amd64 binary-containerized
+dist/calicoctl-linux-s390x: $(CALICOCTL_FILES) vendor
+       $(MAKE) OS=linux ARCH=s390x binary-containerized

```
Build the executable file   `dist/calicoctl`.


```shell
   make  dist/calicoctl
   mkdir -p /<source_root>/calico/src/github.com/projectcalico/calicoctl/calico_node/filesystem/bin/    ## store executable files built from other components
```
##### 3.3 Build `bird`

```shell
   cd /<source_root>/calico/src/github.com/projectcalico
   git clone https://github.com/projectcalico/bird
   cd bird
   git checkout v0.3.0
```
Modify `Dockerfile` for s390x

```diff
@@ -1,4 +1,4 @@
-FROM alpine:latest
+FROM tmh1999/alpine-s390x
MAINTAINER Tom Denham <tom@projectcalico.org>

```
Then run `build.sh` to build 3 executable files (`dist/`) that are required by building `calico/node` image.

```shell
   ./build.sh
   cp dist/* /<source_root>/calico/src/github.com/projectcalico/calicoctl/calico_node/filesystem/bin/
```
##### 3.4 Build `confd`

```shell
   cd /<source_root>
   git clone https://github.com/kelseyhightower/confd.git calico/src/github.com/kelseyhightower/confd
   cd calico/src/github.com/kelseyhightower/confd
   export GOROOT=<go_instll_dir>
   export PATH=$GOROOT/bin:$PATH
   export GOPATH=/<source_root>/calico
   go build -ldflags "-v -linkmode=external '-extldflags=-v -static'"
   cp confd /<source_root>/calico/src/github.com/projectcalico/calicoctl/calico_node/filesystem/bin/
```

The built executable file `confd` is required by  `calico/node`.

##### 3.4 Build `libnetwork-plugin`
```shell
   cd /<source_root>/calico/src/github.com/projectcalico
   git clone https://github.com/projectcalico/libnetwork-plugin
   cd libnetwork-plugin
   git checkout  v1.1.0
```
Modify `Dockerfile` to change `FROM alpine` to `FROM tmh1999/alpine-s390x`
  
```shell
   make calico/libnetwork-plugin
   cp dist/libnetwork-plugin /<source_root>/calico/src/github.com/projectcalico/calicoctl/calico_node/filesystem/bin/
```
This builds executable file `dist/libnetwork-plugin`  is required by `calico/node`.

##### 3.5 Build `felix`
```shell
   cd /<source_root>/calico/src/github.com/projectcalico
   git clone https://github.com/projectcalico/felix
   cd felix
   git checkout 2.1.1
```
Modify `Makefile` to use `calico/go-build:latest`
  
```diff
@@ -80,7 +80,7 @@ help:

-GO_BUILD_CONTAINER?=calico/go-build:v0.4
+GO_BUILD_CONTAINER?=calico/go-build

```
To build `felix` it  needs `felixbackend.pb.go` that is generated by a docker image `calico/protoc`. Let's first built this image.
```shell
   cd /<source_root>/calico/src/github.com/projectcalico
   git clone https://github.com/tigera/docker-protobuf
   cd  docker-protobuf
```
Modify `Dockerfile` as follows:

```diff
@@ -1,4 +1,4 @@
-FROM golang:1.6
+FROM s390x/ubuntu

MAINTAINER Shaun Crampton <shaun@tigera.io>

@@ -8,6 +8,10 @@ WORKDIR /src
# We want v3.0.0 but the tag for v3.0.0 has broken download links.  Pin to
# master for now :-(
ENV PROTOBUF_TAG master
+RUN apt-get -y  update \
+     && apt-get -y  install golang git curl
+ENV GOROOT=/usr/lib/go
+ENV GOPATH=/usr/local

```   
Then build docker images `calico/protoc`

```shell
   docker build -t calico/protoc .
```
Let's come back to `felix` and build

```shell
   cd /<source_root>/calico/src/github.com/projectcalico/felix
   make bin/calico-felix
   cp bin/calico-felix /<source_root>/calico/src/github.com/projectcalico/calicoctl/calico_node/filesystem/bin/
```

The built executable file `calico-felix` is in `bin/`

##### 3.6 Build `calico-bgp-daemon`

```shell
   cd /<source_root>/calico/src/github.com/projectcalico
   git clone https://github.com/projectcalico/calico-bgp-daemon
   cd calico-bgp-daemon
   git checkout v0.2.0
```
Modify `Dockerfile` to change to `FROM tmh1999/alpine-s390x` and then build

```diff
@@ -1,4 +1,4 @@
-FROM alpine:3.4
+FROM tmh1999/alpine-s390x

```   

```shell
   make build-containerized
   cp dist/* /<source_root>/calico/src/github.com/projectcalico/calicoctl/calico_node/filesystem/bin/
```
Two executable files `calico-bgp-daemon` and `gobgp` are in `dist/`, which are required by `calico/node`.

##### 3.7 Build image `calico/node`
Now let's move beck to `calicoctl` and build image `calico/node`

```shell
   cd  /<source_root>/calico/src/github.com/projectcalico/calicoctl
   cp -r /<source_root>/calico/src/github.com/projectcalico/go-build/pkg  calico_node/
   cp /<source_root>/admin/runit-2.1.2/runit.tar.gz calico_node/pkg/
```
Modify `Makefile.calico-node`:

```diff
@@ -123,7 +123,7 @@ $(NODE_CONTAINER_BIN_DIR)/allocate-ipip-addr: dist/allocate-ipip-addr

## Build startup.go
startup:
-       GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -v -i -o dist/startup $(LDFLAGS) "./calico_node/startup/startup.go"
+       GOOS=linux GOARCH=s390x CGO_ENABLED=0 go build -v -i -o dist/startup $(LDFLAGS) "./calico_node/startup/startup.go"

dist/startup: $(STARTUP_FILES) vendor
        mkdir -p dist
@@ -139,7 +139,7 @@ dist/startup: $(STARTUP_FILES) vendor

## Build allocate_ipip_addr.go
allocate-ipip-addr:
-       GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -v -i -o dist/allocate-ipip-addr $(LDFLAGS) "./calico_node/allocateipip/allocate_ipip_addr.go"
+       GOOS=linux GOARCH=s390x CGO_ENABLED=0 go build -v -i -o dist/allocate-ipip-addr $(LDFLAGS) "./calico_node/allocateipip/allocate_ipip_addr.go"

dist/allocate-ipip-addr: $(ALLOCATE_IPIP_FILES) vendor
        mkdir -p dist
@@ -198,11 +198,11 @@ certs/.certificates.created:
        touch certs/.certificates.created

busybox.tar:
-       docker pull busybox:latest
-       docker save --output busybox.tar busybox:latest
+       docker pull s390x/busybox:latest
+       docker save --output busybox.tar s390x/busybox:latest

routereflector.tar:
-       docker pull calico/routereflector:latest
+       #docker pull calico/routereflector:latest
        docker save --output routereflector.tar calico/routereflector:latest

```
and modify docker file `calico_node/Dockerfile`

```diff
@@ -11,25 +11,24 @@
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
-FROM alpine:3.4
+FROM  tmh1999/alpine-s390x
MAINTAINER Tom Denham <tom@projectcalico.org>

# Set the minimum Docker API version required for libnetwork.
ENV DOCKER_API_VERSION 1.21

+COPY pkg /pkg/
+RUN apk update
# Download and install glibc for use by non-static binaries that require it.
RUN apk --no-cache add wget ca-certificates libgcc && \
     wget -q -O /etc/apk/keys/sgerrand.rsa.pub https://raw.githubusercontent.com/sgerrand/alpine-pkg-glibc/master/sgerrand.rsa.pub && \
-    wget https://github.com/sgerrand/alpine-pkg-glibc/releases/download/2.23-r3/glibc-2.23-r3.apk && \
-    wget https://github.com/sgerrand/alpine-pkg-glibc/releases/download/2.23-r3/glibc-bin-2.23-r3.apk && \
-    apk add glibc-2.23-r3.apk glibc-bin-2.23-r3.apk && \
-    /usr/glibc-compat/sbin/ldconfig /lib /usr/glibc/usr/lib && \
-    apk del wget && \
-    rm -f glibc-2.23-r3.apk glibc-bin-2.23-r3.apk
-
+    tar xvf pkg/glibc-bin-2.24.tar.gz && \
+    mv pkg/ld.so.conf /usr/glibc-compat/etc/   &&  \
+    /usr/glibc-compat/sbin/ldconfig /lib /usr/glibc/usr/lib
# Install runit from the community repository, as its not yet available in global
-RUN apk add --no-cache --repository "http://alpine.gliderlabs.com/alpine/edge/community" runit
-
+RUN  tar xvf pkg/runit.tar.gz  && \
+     cp command/* /sbin/
```


Modify `calico_node/filesystem/etc/service/available/confd/run`
```diff
@@ -3,6 +3,6 @@ exec 2>&1

-exec confd -confdir=/etc/calico/confd -interval=5 -watch -no-discover --log-level=debug \
+exec confd -confdir=/etc/calico/confd -interval=5 -watch  --log-level=debug \
```

Start to build `calico/node`:

```shell
   make calico/node
```

##### 3.8 Start `calico/node`

1. `Calico/node` needs to start `etcd` first.

```shell
   etcd --listen-client-urls=http://<host-ip>:2379 --advertise-client-urls=http://<host-ip>:2379
```
2. Tag image `calico/node` to `quay.io/calico/node`

```shell
   docker tag  calico/node quay.io/calico/node
```
3. Start `calico/node` by commands:

```shell
   cd  /<source_root>/calico/src/github.com/projectcalico/calicoctl
   ETCD_ENDPOINTS=http://<host_run_etcd_ip>:2379 dist/calicoctl node run 
```


Check the output and confirm  that `calico/node` is  successfully started.



### 4. Calico Integration

#### 4. 1 [Calico with Docker](http://)
#### 4. 2 [Calico with Kubernetes](http://)
#### 4. 3 [Calico with Mesos](http://)





### References:
https://github.com/projectcalico

Inactive hide details for Docker integrationDocker integration
Docker integration

# Integrating Calico with Docker

Calico implements a Docker network plugin that can be used to provide routing and advanced network policy for Docker containers.


* Ubuntu 16.04
* RHEL 7.2

### Prerequisites
  * Docker -- Instructions for install Docker can be found [here](https://www.ibm.com/developerworks/linux/linux390/docker.html)
  * etcd  -- Instructions for building etcd can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-etcd)
 
After building `calictoctl` and `calico/node`, it is ready to run `calico with docker`. Please refer the details to [Tutoring](http://docs.projectcalico.org/v2.1/getting-started/docker/), which contains follows:

- [Start Calico with docker](http://docs.projectcalico.org/master/getting-started/docker/installation/manual)
- [Security using Calico Profiles](http://docs.projectcalico.org/master/getting-started/docker/tutorials/security-using-calico-profiles)
- [Security using Calico Profiles and Policy](http://docs.projectcalico.org/master/getting-started/docker/tutorials/security-using-calico-profiles-and-policy)
-  [Security using Docker Labels and Calico Policy](http://docs.projectcalico.org/master/getting-started/docker/tutorials/security-using-docker-labels-and-calico-policy)

Inactive hide details for Kubernetes integrationKubernetes integration
Kubernetes integration
# Integrating Calico with Kubernetes

Calico enables networking and network policy in Kubernetes clusters across the cloud. The instructions provided you the steps to integrate Calico with Kubernetes on Linux on z Systems for following distribution:

* Ubuntu 16.10

_**General Notes:**_     
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Prerequisites

  * Go -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go-1.7).
  * Docker -- Instructions for install Docker can be found [here](https://www.ibm.com/developerworks/linux/linux390/docker.html)
  * etcd  -- Instructions for building etcd can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-etcd)
  * Kubernetes  -- An existing Kubernetes cluster running Kubernetes >= v1.1. To use NetworkPolicy, Kubernetes >= v1.3.0 is required.

### 1. Build Calico basic components

Instructions for building the basic Calico components, which includes `calicoctl` and `calico/node` can be found [here](https://)

### 2. Build Kubernetes Support
#### 2.1. Install Calico CNI plugins
```
mkdir -p /opt/cni/bin
```

Build CNI plugins binaries `calico` and `calico-ipam`
```
cd /<source_root>/calico/src/github.com/projectcalico/
git clone https://github.com/projectcalico/cni-plugin.git
cd cni-plugin
git checkout v1.6.2
make dist/calico dist/calico-ipam
cp dist/* /opt/cni/bin
```

Build the standard CNI binary `loopback`
```
cd /<source_root>/calico/src/github.com/projectcalico/
git clone https://github.com/containernetworking/cni.git
cd cni
git checkout v0.5.2
./build.sh
cp bin/loopback /opt/cni/bin
```

#### 2.2. Build the Calico network policy controller
Build `calico/kube-policy-controller` image
```
cd /<source_root>/calico/src/github.com/projectcalico/
git clone https://github.com/projectcalico/k8s-policy.git
cd k8s-policy
git checkout v0.5.4
```

Make changes to `Dockerfile`
```diff
@@ -12,7 +12,7 @@
# See the License for the specific language governing permissions and
# limitations under the License.

-FROM alpine:3.4
+FROM tmh1999/alpine-s390x

ADD *.py /code/
ADD handlers /code/handlers
@@ -22,8 +22,8 @@ RUN /build.sh

# Symlinks needed to workaround Alpine/Pyinstaller incompatibilties
# https://github.com/gliderlabs/docker-alpine/issues/48
-RUN ln -s /lib/libc.musl-x86_64.so.1 ldd
+RUN ln -s /lib/libc.musl-s390x.so.1 ldd
RUN ln -s /lib /lib64
-RUN ln -s /lib/ld-musl-x86_64.so.1 /lib64/ld-linux-x86-64.so.2
+RUN ln -s /lib/ld-musl-s390x.so.1 /lib64/ld-linux-s390x.so.2

-ENTRYPOINT ["/dist/controller"]
+CMD python /code/controller.py
```

Make changes to `build.sh`
```diff
@@ -3,18 +3,10 @@ set -e
set -x

# Install the system packages needed for building the PyInstaller based binary
-apk -U add --virtual temp python-dev py-pip alpine-sdk python py-setuptools openssl-dev libffi-dev
+apk -U add --virtual temp python python-dev py-pip alpine-sdk python py-setuptools openssl-dev libffi-dev

# Install python dependencies
pip install --upgrade pip
pip install -r https://raw.githubusercontent.com/projectcalico/libcalico/master/build-requirements-frozen.txt
pip install git+https://github.com/projectcalico/libcalico.git
pip install simplejson
-
-# Produce a binary - outputs to /dist/controller
-pyinstaller /code/controller.py -ayF
-
-# Cleanup everything that was installed now that we have a self contained binary
-apk del temp && rm -rf /var/cache/apk/*
-rm -rf /usr/lib/python2.7
-rm -rf /build
```

Then build the image,
```
make docker-image
docker tag calico/kube-policy-controller quay.io/calico/kube-policy-controller:v0.5.4
```

### 3. Install Calico in Kubernetes environment
Once you have all necessary components built on z systems, you can

1. Configure and run your Kubernetes following [here](http://docs.projectcalico.org/v2.1/getting-started/kubernetes/installation/integration#configuring-kubernetes)

2. Run `calico/node` by
```
sudo ETCD_ENDPOINTS=http://<ETCD_IP>:<ETCD_PORT>; calicoctl node run
```
This assumes you already have `calicoctl` built from the [basic calico building instruction](https://) and its location is in your `PATH` environment variable.

3. Install the calico policy controller following [here](http://docs.projectcalico.org/v2.1/getting-started/kubernetes/installation/integration#installing-the-calico-network-policy-controller)
