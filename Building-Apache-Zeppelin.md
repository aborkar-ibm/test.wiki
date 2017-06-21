# Building Apache Zeppelin
The instructions provided below specify the steps to build Apache Zeppelin version 0.7.1 on the IBM z Systems for following distributions:
* RHEL (7.1, 7.2, 7.3)
* SLES (12, 12 SP1, 12 SP2) 
* Ubuntu (16.04, 16.10)

_**General Notes:**_  

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._


### Step 1 : Install Dependencies 

#### 1.1) Install packages

* RHEL (7.1, 7.2, 7.3)

    ```
    sudo yum install git tar wget  java-1.8.0-openjdk-headless.s390x java-1.8.0-openjdk-devel.s390x
    ```

* SLES 12
    ```
    sudo zypper install java-1_7_0-openjdk-devel java-1_7_0-openjdk-headless java-1_7_0-openjdk tar wget git 
    ```
  
* SLES (12 SP1, 12 SP2)

    ```
    sudo zypper install git  tar wget java-1_8_0-openjdk java-1_8_0-openjdk-devel
    ```

 * Ubuntu (16.04, 16.10)

    ```
    sudo apt-get update
    sudo apt-get install git tar wget maven openjdk-8-jdk-headless openjdk-8-jdk 
    ```

#### 1.2 ) Download maven binary executable (Only for RHEL/SLES)

	cd <source_root> 
	wget https://archive.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
	tar -zxvf apache-maven-3.3.9-bin.tar.gz
	export PATH=<source_root>/apache-maven-3.3.9/bin:$PATH

#### 1.3) Set environment variable

	export MAVEN_OPTS="-Xmx2g -XX:MaxPermSize=1024m"
	export JAVA_HOME=/usr/lib64/jvm/java                 # SLES(12, 12 SP1, 12 SP2)
	export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-s390x   # Ubuntu (16.04, 16.10)
	export JAVA_HOME=/usr/lib/jvm/java                   # RHEL (7.1, 7.2, 7.3)
	export PATH=$PATH:$JAVA_HOME/bin

#### 1.4) Install Node.js

Follow screen instruction to install  `Node.js`  to a folder (for example,  `IBM_NODE_HOME` ) . 

	wget http://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/nodejs/6.9.1.0/linux/s390x/ibm-6.9.1.0-node-v6.9.1-linux-s390x.bin
	chmod +x ibm-6.9.1.0-node-v6.9.1-linux-s390x.bin
	./ibm-6.9.1.0-node-v6.9.1-linux-s390x.bin
	export PATH=<IBM_NODE_HOME>/ibm/node/bin:$PATH          
	
#### 1.5) Install Yarn 

* For Ubuntu (16.04, 16.10)
    ```
	cd <source_root>
	wget https://github.com/yarnpkg/yarn/releases/download/v0.24.1/yarn_0.24.1_all.deb
	sudo dpkg -i yarn_0.24.1_all.deb
    ```  
* For RHEL (7.1, 7.2, 7.3) and SLES (12, 12 SP1, 12 SP2)
    ```
	cd <source_root>
	wget https://yarnpkg.com/latest.tar.gz
	tar zvxf latest.tar.gz
	export PATH=$PATH:<source_root>/dist/bin
    ```

### Step 2 : Build and Install Apache Zeppelin

  ```
git clone https://github.com/apache/zeppelin.git
cd zeppelin/
git checkout v0.7.1
mvn clean package -DskipTests
  ```

You might find the following error while  building  module `Zeppelin: web Application ` which is because of amd64 binary of Nodejs:

    /home/$USER/source/zeppelin/zeppelin-web/node/yarn/dist/bin/yarn: line 13: /home/test/source/zeppelin/zeppelin-web/node/node

You can run the following commands to resolve the above error and continue the build:
	
    cd /home/$USER/.m2/repository/com/github/eirslett/node/6.9.1/
	wget https://nodejs.org/dist/v6.9.1/node-v6.9.1-linux-s390x.tar.gz
	mv node-6.9.1-linux-x86.tar.gz node-6.9.1-linux-x86.tar.gz_old
	mv node-v6.9.1-linux-s390x.tar.gz node-6.9.1-linux-x86.tar.gz
	tar xvf node-6.9.1-linux-x86.tar.gz
	mv node-v6.9.1-linux-s390x node-v6.9.1-linux-x86
	tar czf node-6.9.1-linux-x86.tar.gz node-v6.9.1-linux-x86
	
    
### Step 3 : Testing (Optional)

  ```
cd <source_root>/zeppelin/
mvn clean package 
  ```

 _**Note:**_ 

* _Individual test case can be executed  by running command `mvn clean test` in the respective modules_

* _Test case failures in modules `Zengine `, `Spark` , `python Interpreter `, `web Application` can be ignored as they are seen on x86 system as well_

* _Test case failures in modules `Cassandra` passed on increasing server wait time in Achilles source code_


### Step 4 : Start Apache Zeppelin 

	cd /<source_root>/zeppelin/
	bin/zeppelin-daemon.sh start 

 Open ```http://<ip_address>:8080/#/``` in your browser to access Web UI.  
  
  
### References
* https://zeppelin.apache.org/


