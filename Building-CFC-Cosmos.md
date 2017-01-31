# Building CFC-Cosmos 

### Prerequisites:
  * sbt 
  -- Instructions for building sbt can be found [here](http://www.scala-sbt.org/0.13/docs/Manual-Installation.html).
  * Java 1.8
  -- Build the dockerfile for Ubuntu 16.04 from the link [here](https://github.com/ibmruntimes/ci.docker/blob/master/ibmjava/8-sdk/x86_64/ubuntu/Dockerfile) 

The instructions provided below specify the steps to build CFC-Cosmos 0.1.0 on Linux on  IBM z Systems for RHEL 7.2, Ubuntu 16.04 .

_**General Notes:**_  
* i) _When following the steps below please use a standard permission user unless otherwise specified._

* ii) _A directory /\<source_root\>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

###  Step 1: Install the dependencies

* RHEL7.2

	    sudo yum install -y git tar wget java-1.8.0-ibm-devel.s390x

* Ubuntu 16.04

	    sudo apt-get install -y git tar 
    
###  Step 2: Set environmental variables 
  
* RHEL7.2

	    export JAVA_HOME=/usr/lib/jvm/java


### Step 3: Download the source code

	cd /<source_root>
	git clone git@github.ibm.com:platformcomputing/cfc-cosmos.git
	cd /<source_root>/cfc-cosmos
	git checkout 0.1.0
    
### Step 4: Build CFC-Cosmos
      
	cd /<source_root>/cfc-cosmos
	sbt one-jar
     

### Step 5: Running test cases (Optional)
     
	cd /<source_root>/cfc-cosmos
	sbt clean test
     
    
