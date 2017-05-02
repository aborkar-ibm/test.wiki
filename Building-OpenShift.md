<!---PACKAGE:OpenShift Origin--->
<!---DISTRO:RHEL 7.x:1.5.0--->

# Building OpenShift Origin

[OpenShift Origin V3](https://github.com/openshift/origin) is a distribution of Kubernetes optimized for continuous application development and multi-tenant deployment. The instructions provided below specify the steps to build OpenShift Origin 1.5.0 on IBM z Systems for following distributions:    
*	RHEL (7.1, 7.2, 7.3)

### _**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Building and Installing OpenShift Origin

### Step 1: Install the Dependencies

    sudo yum install git tar which wget make gcc

### Step 2: Install Docker
See instructions [here](http://www.ibm.com/developerworks/linux/linux390/docker.html)    

_**Note:** The above link provides Docker binaries for RHEL 7.1 and RHEL 7.2 but RHEL 7.3. However, you may use either of them to install Docker on RHEL 7.3 as the binaries are expected to have backward compatibility._

### Step 3: Install Go

See instructions [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go-1.7).  

### Step 4: Build OpenShift Origin by following steps 1 through 5
See instructions [here](https://github.com/openshift/origin/blob/master/CONTRIBUTING.adoc#develop-locally-on-your-host) to develop locally on your host

####In summary:
```
     export GOPATH=/<source_root>/go
     export PATH=$PATH:$GOPATH/bin
     export OS_OUTPUT_GOPATH=1
     mkdir -p $GOPATH/src/github.com/openshift
     cd $GOPATH/src/github.com/openshift
     git clone https://github.com/openshift/origin.git  
     cd origin  
     git checkout tags/v1.5.0 -b v1.5.0 
     make clean build
```

Above steps will generate OpenShift Origin executable in the directory specified in the instructions.  You are now ready to use OpenShift Origin.

_**Note:** In order to use OpenShift Origin you must generate core OpenShift Docker images. Here we provide guidance on how to do that on RHEL (7.1, 7.2, 7.3). Feel free to adapt it to your environment._

### Optional: Build required Docker images

1. Build base RHEL image - see [details](http://containerz.blogspot.ca/2015/03/creating-base-images.html#more)

2. Modify dockerfiles and scripts, assuming your current working directory is `$GOPATH/src/github.com/openshift/origin/`
  - The scripts need to be modified:   

    * `Makefile`, add s390x support:  

        ```diff
		@@ -221,7 +221,7 @@ clean:
		# Example:
		#   make release
		release: clean
		-       OS_ONLY_BUILD_PLATFORMS="linux/amd64" hack/build-release.sh
		+       OS_ONLY_BUILD_PLATFORMS="linux/s390x" hack/build-release.sh
				hack/build-images.sh
				hack/extract-release.sh
		.PHONY: release
		@@ -258,7 +258,7 @@ install-travis:
		# Example:
		#   make build-rpms
		build-rpms:
		-       OS_ONLY_BUILD_PLATFORMS='linux/amd64' hack/build-rpm-release.sh
		+       OS_ONLY_BUILD_PLATFORMS='linux/s390x' hack/build-rpm-release.sh
		.PHONY: build-rpms
        ```

    * `hack/build-images.sh`, add s390x support:  

        ```diff
		@@ -12,7 +12,7 @@ source "${OS_ROOT}/contrib/node/install-sdn.sh"

		if [[ "${OS_RELEASE:-}" == "n" ]]; then
				# Use local binaries
		-       imagedir="${OS_OUTPUT_BINPATH}/linux/amd64"
		+       imagedir="${OS_OUTPUT_BINPATH}/linux/s390x"
				# identical to build-cross.sh
				os::build::os_version_vars
				OS_RELEASE_COMMIT="${OS_GIT_VERSION//+/-}"
		@@ -34,7 +34,7 @@ else
				fi

				# Extract the release archives to a staging area.
		-       os::build::detect_local_release_tars "linux-64bit"
		+       os::build::detect_local_release_tars "linux-s390x"

				echo "Building images from release tars for commit ${OS_RELEASE_COMMIT}:"
				echo " primary: $(basename ${OS_PRIMARY_RELEASE_TAR})"
        ```

    * `hack/common.sh`, change some variables and add s390x support:
        ```diff
		@@ -39,7 +39,7 @@ function os::build::host_platform_friendly() {
		elif [[ $platform == "linux/arm64" ]]; then
			echo "linux-arm64"
		elif [[ $platform == "linux/s390x" ]]; then
		-    echo "linux-s390"
		+    echo "linux-s390x"
		else
			echo "$(go env GOHOSTOS)-$(go env GOHOSTARCH)"
		fi
		@@ -371,14 +371,14 @@ function os::build::place_bins() {
				elif [[ $platform == "linux-arm64" ]]; then
				OS_RELEASE_ARCHIVE="openshift-origin-client-tools" os::build::archive_tar "${OS_BINARY_RELEASE_CLIENT_LINUX[@]}"
				OS_RELEASE_ARCHIVE="openshift-origin-server" os::build::archive_tar "${OS_BINARY_RELEASE_SERVER_LINUX[@]}"
		-        elif [[ $platform == "linux-s390" ]]; then
		+        elif [[ $platform == "linux-s390x" ]]; then
				OS_RELEASE_ARCHIVE="openshift-origin-client-tools" os::build::archive_tar "${OS_BINARY_RELEASE_CLIENT_LINUX[@]}"
				OS_RELEASE_ARCHIVE="openshift-origin-server" os::build::archive_tar "${OS_BINARY_RELEASE_SERVER_LINUX[@]}"
				else
				echo "++ ERROR: No release type defined for $platform"
				fi
			else
		-        if [[ $platform == "linux-64bit" || $platform == "linux-powerpc64" || $platform == "linux-arm64" || $platform == "linux-s390" ]]; then
		+        if [[ $platform == "linux-64bit" || $platform == "linux-powerpc64" || $platform == "linux-arm64" || $platform == "linux-s390x" ]]; then
				os::build::archive_tar "./*"
				else
				echo "++ ERROR: No release type defined for $platform"
        ```


  - The docker files need to be changed: 

    * `images/base/Dockerfile`, all images should be based on our rhel7 base, so package installation should follow the rhel flavor, e.g., `yum install`:  

        ```diff
		@@ -4,10 +4,11 @@
		#
		# The standard name for this image is openshift/origin-base
		#
		-FROM centos:centos7
		+FROM <RHEL-base-image>

		-RUN INSTALL_PKGS="which git tar wget hostname sysvinit-tools util-linux bsdtar epel-release \
		-      socat ethtool device-mapper iptables tree findutils nmap-ncat e2fsprogs xfsprogs lsof device-mapper-persistent-data ceph-common" && \
		+RUN INSTALL_PKGS="which git tar wget hostname sysvinit-tools util-linux bsdtar \
		+      socat ethtool device-mapper iptables tree findutils nmap-ncat e2fsprogs xfsprogs lsof device-mapper-persistent-data" && \
		+    yum remove -y findutils && \
			yum install -y $INSTALL_PKGS && \
			rpm -V $INSTALL_PKGS && \
			yum clean all && \
        ```
	_**Note:** `<RHEL-base-image>`- RHEL base image for required distribution i.e RHEL (7.1, 7.2, 7.3)._
	
    * `images/builder/docker/custom-docker-builder/Dockerfile`, add scripts for docker installation on s390x:

        ```diff
		@@ -16,11 +16,16 @@
		#
		FROM openshift/origin-base

		-RUN INSTALL_PKGS="gettext automake make docker" && \
		+RUN INSTALL_PKGS="gettext automake make" && \
			yum install -y $INSTALL_PKGS && \
			rpm -V $INSTALL_PKGS && \
			yum clean all

		+# Install docker
		+RUN mkdir /docker && cd /docker && \
		+    wget ftp://ftp.unicamp.br/pub/linuxpatch/s390x/redhat/rhel7.1/docker/docker-1.12.1-rhel7.1-20161012.tar.gz && \
		+    tar -xvzf docker-1.12.1-rhel7.1-20161012.tar.gz && cp docker-1.12.1-rhel7.1-20161012/docker /usr/bin && rm -rf docker-1.12.1-rhel7.1-20161012*
		+
		LABEL io.k8s.display-name="OpenShift Origin Custom Builder Example" \
			io.k8s.description="This is an example of a custom builder for use with OpenShift Origin."
		ENV HOME=/root
        ```
	    _**Note:** Download Docker binaries with version 1.10.0 or higher for required RHEL distributions from [here](ftp://ftp.unicamp.br/pub/linuxpatch/s390x/redhat/). For RHEL 7.3,either of the Docker binaries i.e RHEL 7.1 or RHEL 7.2 may be used due to backward compatibility._
		
    * `images/ipfailover/keepalived/Dockerfile`, add build steps to install keepalive on s390x.
        ```diff  
		@@ -5,10 +5,17 @@
		#
		FROM openshift/origin

		-RUN INSTALL_PKGS="kmod keepalived iproute psmisc nmap-ncat net-tools" && \
		+RUN INSTALL_PKGS="kmod iproute psmisc nmap-ncat net-tools wget tar git gcc openssl-devel make" && \
			yum install -y $INSTALL_PKGS && \
			rpm -V $INSTALL_PKGS && \
			yum clean all
		+
		+# Build and install keepalived
		+RUN git clone https://github.com/acassen/keepalived.git && \
		+    cd keepalived && \
		+    git checkout v1.2.13 && \
		+    ./configure && make && make install && rm -rf ../keepalived*
		+
		COPY . /var/lib/ipfailover/keepalived/

		LABEL io.k8s.display-name="OpenShift Origin IP Failover" \
        ```

    * `images/node/Dockerfile`, add scripts for openvswitch installation on s390x.
        ```diff
		@@ -17,7 +17,7 @@ COPY etc/cni/net.d/* /etc/cni/net.d/
		COPY conf/openshift-sdn-ovs.conf /usr/lib/systemd/system/origin-node.service.d/
		COPY scripts/* /usr/local/bin/

		-RUN INSTALL_PKGS="libmnl libnetfilter_conntrack conntrack-tools openvswitch \
		+RUN INSTALL_PKGS="wget tar make gcc openssl python perl libmnl libnetfilter_conntrack \
			libnfnetlink iptables iproute bridge-utils procps-ng ethtool socat openssl \
			binutils xz kmod-libs kmod sysvinit-tools device-mapper-libs dbus \
			iscsi-initiator-utils" && \
		@@ -27,6 +27,9 @@ RUN INSTALL_PKGS="libmnl libnetfilter_conntrack conntrack-tools openvswitch \
			mkdir -p /usr/lib/systemd/system/origin-node.service.d /usr/lib/systemd/system/docker.service.d && \
			chmod +x /usr/local/bin/* /usr/bin/openshift-* /opt/cni/bin/*

		+RUN mkdir openvswitch && cd ./openvswitch && wget http://openvswitch.org/releases/openvswitch-2.4.0.tar.gz && \
		+  tar -xvf openvswitch-2.4.0.tar.gz && cd openvswitch-2.4.0/ && ./configure && make && make install && rm -rf ../openvswitch-2.4.0*
		+
		LABEL io.k8s.display-name="OpenShift Origin Node" \
			io.k8s.description="This is a component of OpenShift Origin and contains the software for individual nodes when using SDN."
		VOLUME /etc/origin/node
        ```

    * `images/openvswitch/Dockerfile`, add scripts for openvswitch installation on s390x.
        ```diff
		@@ -7,12 +7,13 @@ FROM openshift/origin-base

		COPY scripts/* /usr/local/bin/

		-RUN curl -L -o /etc/yum.repos.d/origin-next-epel-7.repo https://copr.fedoraproject.org/coprs/maxamillion/origin-next/repo/epel-7/maxamillion-origin-next-epel-7.repo && \
		-    INSTALL_PKGS="openvswitch" && \
		-    yum install -y $INSTALL_PKGS && \
		-    rpm -V $INSTALL_PKGS && \
		-    yum clean all && \
		-    chmod +x /usr/local/bin/*
		+RUN yum install -y wget tar make gcc openssl python perl && yum clean all
		+
		+# Install openvswitch from the source
		+RUN mkdir openvswitch && cd ./openvswitch && \
		+    wget http://openvswitch.org/releases/openvswitch-2.4.0.tar.gz && \
		+    tar -xvf openvswitch-2.4.0.tar.gz && \
		+    cd openvswitch-2.4.0/ && ./configure && make && make install && rm -rf ../openvswitch-2.4.0* && yum clean all && chmod +x /usr/local/bin/*

		LABEL io.k8s.display-name="OpenShift Origin OpenVSwitch Daemon" \
			io.k8s.description="This is a component of OpenShift Origin and runs an OpenVSwitch daemon process."
        ```

    * `images/release/Dockerfile`, add scripts for go installation on s390x. 

        __Note:__ We copy the compiled go directory to the image directly. 

        ```diff
		@@ -15,14 +15,29 @@ ENV VERSION=1.6 \
		ENV PATH=$PATH:$GOROOT/bin:$GOPATH/bin

		RUN mkdir $TMPDIR && \
		-    INSTALL_PKGS="make gcc zip mercurial krb5-devel bsdtar bc rsync bind-utils file jq openssl" && \
		+    INSTALL_PKGS="make gcc zip mercurial krb5-devel bsdtar bc rsync bind-utils file wget automake tar wget gzip openssl" && \
			yum install -y $INSTALL_PKGS && \
			rpm -V $INSTALL_PKGS && \
			yum clean all && \
		-    curl https://storage.googleapis.com/golang/go$VERSION.linux-amd64.tar.gz | tar -C /usr/local -xzf - && \
		-    go get golang.org/x/tools/cmd/cover github.com/tools/godep github.com/golang/lint/golint && \
		+    wget https://storage.googleapis.com/golang/go1.7.1.linux-s390x.tar.gz && \
		+    chmod ugo+r go1.7.1.linux-s390x.tar.gz && \
		+    tar -C /usr/local -xzf go1.7.1.linux-s390x.tar.gz && \
		+    cd /usr/bin && \
		+    ln gcc s390x-linux-gnu-gcc && rm -rf go1.7.1.linux-s390x.tar.gz
		+
		+    RUN go get golang.org/x/tools/cmd/cover github.com/tools/godep github.com/golang/lint/golint && \
			touch /os-build-image

		+#Install JQ
		+RUN wget https://github.com/stedolan/jq/releases/download/jq-1.5/jq-1.5.tar.gz && \
		+    tar xvfz jq-1.5.tar.gz && \
		+    cd jq-1.5 && \
		+    ./configure && \
		+    make && \
		+    make install && \
		+    cd ../ && \
		+    rm -rf jq-1.5*
		+
		# Allows building Origin sources mounted using volume
		COPY openshift-origin-build.sh /usr/bin/openshift-origin-build.sh
        ```
		
    * `images/router/haproxy-base/Dockerfile`, add scripts for haproxy installation on s390x.
        ```diff
		@@ -11,9 +11,13 @@ FROM openshift/origin-base
		#       this is temporary and should be removed when the container is switch to an empty-dir
		#       with gid support.
		#
		-RUN INSTALL_PKGS="haproxy iptables lsof" && \
		+RUN INSTALL_PKGS="git  java-1.8.0-openjdk gcc-c++ tar openssl openssl-devel pcre pcre-devel make iptables lsof " && \
			yum install -y $INSTALL_PKGS && \
		-    rpm -V $INSTALL_PKGS && \
		+    rpm -V $INSTALL_PKGS
		+
		+# Build and install HAProxy
		+RUN wget http://www.haproxy.org/download/1.6/src/haproxy-1.6.9.tar.gz && tar xzvf haproxy-1.6.9.tar.gz && \
		+    cd haproxy-1.6.9 && make TARGET=linux26 USE_OPENSSL=1 && make install && cp /usr/local/sbin/haproxy /usr/sbin/ && rm -rf ../haproxy-1.6.9* && \
			mkdir -p /var/lib/containers/router/{certs,cacerts} && \
			mkdir -p /var/lib/haproxy/{conf,run,bin,log} && \
			touch /var/lib/haproxy/conf/{{os_http_be,os_edge_http_be,os_tcp_be,os_sni_passthrough,os_reencrypt,os_edge_http_expose,os_edge_http_redirect}.map,haproxy.config} && \
        ```

    * `images/router/haproxy/Dockerfile`.
        ```diff
		@@ -10,10 +10,15 @@ FROM openshift/origin
		#       this is temporary and should be removed when the container is switch to an empty-dir
		#       with gid support.
		#
		-RUN INSTALL_PKGS="haproxy" && \
		+RUN INSTALL_PKGS="git java-1.8.0-openjdk gcc-c++ tar openssl openssl-devel pcre pcre-devel make" && \
			yum install -y $INSTALL_PKGS && \
			rpm -V $INSTALL_PKGS && \
		-    #yum clean all && \
		+    yum clean all
		+
		+# Build and install HAProxy
		+RUN wget http://www.haproxy.org/download/1.6/src/haproxy-1.6.9.tar.gz && tar xzvf haproxy-1.6.9.tar.gz && \
		+cd haproxy-1.6.9 && make TARGET=linux26 USE_OPENSSL=1 && make install && cp /usr/local/sbin/haproxy /usr/sbin/ && rm -rf ../haproxy-1.6.9* && \
		+    mkdir -p /var/lib/haproxy/router/{certs,cacerts} && \
			mkdir -p /var/lib/haproxy/router/{certs,cacerts} && \
			mkdir -p /var/lib/haproxy/{conf,run,bin,log} && \
			touch /var/lib/haproxy/conf/{{os_http_be,os_edge_http_be,os_tcp_be,os_sni_passthrough,os_reencrypt,os_route_http_expose,os_route_http_redirect,cert_config,os_wildcard_domain}.map,haproxy.config} && \
        ```

    * `images/router/haproxy/conf/haproxy-config.template`:

        ```diff
		@@ -84,9 +84,11 @@ defaults
		{{end}}

		{{ if (gt .StatsPort 0) }}
		-listen stats :{{.StatsPort}}
		+listen stats
		+   bind :{{.StatsPort}}
		{{ else }}
		-listen stats :1936
		+listen stats
		+   bind :1936
		{{ end }}
			mode http
			# Health check monitoring uri.
        ```

3. Build base images 
	
    ```
    cd $GOPATH/src/github.com/openshift/origin/
    hack/build-base-images.sh
    ```

4. Build release 

    _**Note:** If you want to build your own release, you must git commit all changes back to your git server so that no dirty version remains._    
   
   Build below Dockerfile explicitly with tag `openshift/origin-release:golang-1.7` for s390x before running `make release` command.

    ```
    #
    # This is the image that controls the standard build environment for releasing OpenShift Origin.
    # It is responsible for performing a cross platform build of OpenShift.
    #
    # The standard name for this image is openshift/origin-release
    #
    FROM openshift/origin-base

    ENV VERSION=1.7 \
    GOARM=5 \
    GOPATH=/go \
    GOROOT=/usr/local/go \
    OS_VERSION_FILE=/go/src/github.com/openshift/origin/os-version-defs \
    TMPDIR=/openshifttmp

    ENV PATH=$PATH:$GOROOT/bin:$GOPATH/bin

    RUN mkdir $TMPDIR && \
        INSTALL_PKGS="make gcc zip mercurial krb5-devel bsdtar" && \
        yum install -y $INSTALL_PKGS && \
        rpm -V $INSTALL_PKGS && \
        yum clean all && \
        wget https://storage.googleapis.com/golang/go1.7.1.linux-s390x.tar.gz && \
        chmod ugo+r go1.7.1.linux-s390x.tar.gz && \
        tar -C /usr/local -xzf go1.7.1.linux-s390x.tar.gz && \
        cd /usr/bin && \
        ln gcc s390x-linux-gnu-gcc && \
        go get golang.org/x/tools/cmd/cover github.com/tools/godep github.com/golang/lint/golint && \
        touch /os-build-image

    WORKDIR /go/src/github.com/openshift/origin
    LABEL io.k8s.display-name="OpenShift Origin Release Environment (golang-$VERSION)" \
          io.k8s.description="This is the standard release image for OpenShift Origin and contains the necessary build tools to build the platform."

     # Expect the working directory to be populated with the repo source
    CMD hack/build-cross.sh
    ```

    and now run  

    ```
    make release
    ```

5. If you intend to use Auto-scaling feature of OpenShift Origin then OpenShift [origin-metrics](https://github.com/openshift/origin-metrics) images are required to be built:
  - Git clone origin-metrics in a directory of your choosing: 
    ```
      cd /<source_root>/
      git clone https://github.com/openshift/origin-metrics.git
      cd /<source_root>/origin-metrics
      git checkout v1.5.0
    ```

  - Create [wildfly](https://hub.docker.com/r/jboss/wildfly/) images required by origin-metrics. You will also need to build dependent Docker images for wildfly. Dockerfile of hawkular-metrics uses this docker image as base image and should look like as follows:

    ```diff
    @@ -20,7 +20,7 @@
     # This dockerfile can be used to create a Hawkular-Metrics docker
     # image to be run on Openshift.

    -FROM jboss/wildfly:10.0.0.Final
    +FROM wildfly

     #TODO: remove this section once wildfly:10.1.0.CR1 is available in a docker image
     ENV WILDFLY_SHA1 e44dffaff2ed88e834dfcb592b8473083089a56d
    @@ -80,9 +80,14 @@ COPY logging.properties $JBOSS_HOME/standalone/configuration/logging.properties

     # Install Hawkular-Metrics Python client, only available on EPEL
     USER root
    -RUN yum -y install epel-release \
    -    && yum -y install python-pip \
    -    && yum clean all \
    +
    +RUN yum install -y wget && \
    +    wget https://bootstrap.pypa.io/get-pip.py && \
    +    python get-pip.py && \
    +    yum clean all \
         && pip install --no-cache-dir 'hawkular-client==0.4.4'

    # Change the permissions so that the user running the image can start up Hawkular Metrics
    ```

  - Modify Cassandra Dockerfile to include Linux on Z system changes. You will need to integrate Cassandra changes as per [Apache Cassandra 3.x](https://github.com/linux-on-ibm-z/docs/wiki/Building-Apache-Cassandra)

  - Modify Heapster Base dockerfile to remove `go` dependency from 'yum install ..' command and add `gcc` dependency instead. Also modify it to replace Go installation steps by the steps mentioned in [Go 1.7](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go-1.7) recipe.

  - You will need to build dependent Docker images for Heapster Base. Heapster dockerfile uses this docker image as base image.

  - Modify `deployer` dockerfile to add created `openshift/origin:latest` as base image:
    ```diff
    @@ -15,7 +15,7 @@
     # limitations under the License.
     #

    -FROM openshift/origin:v1.3.0-alpha.3
    +FROM openshift/origin:latest

     # The image is maintained by the Hawkular Metrics team
    ```

  - Run `hack/build-images.sh` to create origin-metrics images

  
### Optional: Run all tests including unit, integration, etc.  

  * Modify `$GOPATH/src/github.com/openshift/origin/hack/test-go.sh` to remove `-race` check for s390x:  

    ```diff
    @@ -71,7 +71,7 @@ fi
	dry_run="${DRY_RUN:-}"
	test_kube="${TEST_KUBE:-}"
	test_timeout="${TIMEOUT:-120s}"
	-detect_races="${DETECT_RACES:-true}"
	+detect_races="${DETECT_RACES:-}"
	coverage_output_dir="${COVERAGE_OUTPUT_DIR:-}"
	coverage_spec="${COVERAGE_SPEC:--cover -covermode atomic}"
	gotest_flags="${GOTEST_FLAGS:-}"
    ```

  * Run all tests  

      ```
      cd $GOPATH/src/github.com/openshift/origin/
	  make test PERMISSIVE_GO=y
      ```

_**Notes:**_         
  _1. PERMISSIVE_GO=y argument is used to bypass a check for Go 1.6.
  _2. Ensure that you commit all changes back to your git server so that no dirty version remains that may cause error in the `make test` command._     
  _3. There is one failing test case regarding HTTPProbeChecker, etc. which we can skip for this version. This is believed to be fixed in the newer version of OpenShift._     
  _4. If in case you require to rerun `make test` command, run `make update` first to update to clean up cache._     
  _5. If in case while running `oc cluster up` command, it starts pulling `openshift/origin:v1.5.0`, tag already created `openshift/origin:latest` image with `openshift/origin:v1.5.0`._   
  _6. When running tests you may need to run `hack/update-generated-docs.sh` in case generated man pages are out of date._  
  _7. When running tests you may need to update `test/cmd/basicresources.sh` to ensure correct git tag is included._  
  _8. When running tests you may need to install [Protobuf](https://github.com/linux-on-ibm-z/docs/wiki/Building-ProtoBuf) and [JQ](https://stedolan.github.io/jq/download/) if not present._  
   
## Reference
https://github.com/openshift/origin

