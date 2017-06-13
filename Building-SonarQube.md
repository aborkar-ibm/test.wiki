# Building SonarQube

[SonarQube](https://docs.sonarqube.org/display/SONAR/Documentation) is an open source quality management platform, dedicated to continuously analyze and measure technical quality, from project portfolio to method. The instructions provided here specify the steps to get SonarQube 6.3.1 running on IBM z Systems for following distributions:    
*    RHEL 7.x, Ubuntu 16.10 and SLES 12 SP2

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building and Installing SonarQube
#### 1.1) Apart from installing a supported OpenJDK, there are no special steps required to get SonarQube running on Linux distributions supported on IBM z Systems


 *    RHEL 7.x
    ```
        sudo yum install -y wget git java-1.8.0-openjdk unzip
    ```

 *    Ubuntu 16.10

    ```
        sudo apt-get install -y wget git openjdk-8-jdk unzip
    ```  

 *    SLES 12 SP2  
    ```
        sudo zypper install -y perl git wget unzip java-1_8_0-openjdk
    ```

#### 1.2) Download and extract SonarQube 6.3.1 and sonar-scanner-cli

```
cd `/<source_root>/`
wget https://sonarsource.bintray.com/Distribution/sonarqube/sonarqube-6.3.1.zip
unzip sonarqube-6.3.1.zip
wget https://sonarsource.bintray.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-3.0.3.778-linux.zip
unzip sonar-scanner-cli-3.0.3.778-linux.zip
rm -rf sonarqube-6.3.1.zip sonar-scanner-cli-3.0.3.778-linux.zip
```

## Step 2: Running SonarQube
```
cd `/<source_root>/`/sonarqube-6.3.1/lib/
java -jar sonar-application-6.3.1.jar
```

## Optional: Run sanity test cases which cover Java, JavaScript, Python, PHP and more
```
git clone https://github.com/khatilov/sonar-examples.git
```
Modify `/<source_root>/`/sonar-scanner-3.0.3.778-linux/bin/sonar-scanner to use system JVM
```
use_embedded_jre=false
```
Run scanner for Java
```
cd `/<source_root>/`/sonar-examples/projects/languages/java/sonar-runner/java-sonar-runner-simple/
`/<source_root>/`/sonar-scanner-3.0.3.778-linux/bin/sonar-scanner
```
Once the scanner completes its analysis results will be posted to SonarQube server for viewing. Results can be accessed by pointing a supported browser to http://your.sonarqube.server:9000/

    
## References:
* https://docs.sonarqube.org/display/SONAR/Documentation