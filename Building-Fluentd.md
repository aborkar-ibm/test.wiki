# Building Fluentd

The instructions provided below specify the steps to build Fluentd 0.12.32 on IBM z Systems for following distributions:

*	RHEL (6.9, 7.1, 7.2, 7.3)
*	SLES (11 SP4, 12, 12 SP1, 12 SP2)
*	Ubuntu (16.04, 16.10)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._  

## Step 1: Building and Installing Fluentd
#### 1.1) Install dependencies 

  * RHEL 6.9  

    * GCC 6.0.0
      
	  Instructions for building GCC can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-gccgo?cm_mc_uid=60971096199214062909410&cm_mc_sid_50200000=1438603503)

  * SLES 11 SP4  

	  ```
	  sudo zypper install -y bison flex libopenssl-devel libffi-devel readline-devel zlib-devel gdbm-devel ncurses-devel tcl-devel tk-devel sqlite3-devel make wget tar bzip2 subversion wget tar make flex subversion gcc gcc48-c++ binutils-2.23.1-0.23.15.s390x bzip2 awk

	  sudo ln -sf /usr/bin/gcc-4.8 /usr/bin/gcc

	  cd </source_root>
	  wget http://cache.ruby-lang.org/pub/ruby/ruby-2.4.1.tar.gz
	  tar zxf ruby-2.4.1.tar.gz
	  cd ruby-2.4.1
	  ./configure
	  make
	  sudo -E make install
	  ruby -v
	  gem env
	  ```

  * RHEL (6.9, 7.1, 7.2, 7.3) and  SLES (12, 12 SP1, 12 SP2) build Ruby 2.x from the instructions [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Ruby)
  
  * Ubuntu (16.04, 16.10) 
  
	```
	sudo apt-get install -y ruby ruby-dev gcc make
	```

  Once the Ruby build is completed and installed continue with the instructions below

#### 1.2) Setup the gem HOME and PATH environment for a standard user

  ```shell
  export GEM_HOME=/home/<USER>/.gem/ruby
  export PATH=/home/<USER>/.gem/ruby/bin:$PATH
  ```  
  Where `<USER>` is the standard user you are logged in as
	
#### 1.3) Build and install the latest stable fluentd gem and dependencies

  Fluentd is a gem based product, so the rubygem install process will automatically build the necessary native parts
	
  ```shell
  gem install fluentd -v 0.12.32
  ```
  Once complete it should report that a number of gems including fluentd are installed. Verify the installed version with `gem list fluentd`

## Step 2: Testing (Optional)
#### 2.1) Quick test of the fluentd installation

This test is to setup/install a config directory, then start a fluent process which is put into the background. Finally a message is piped to `fluent-cat`

  ```shell
  fluentd -s conf
  fluentd -c conf/fluent.conf &
  echo '{"json":"message"}' | fluent-cat debug.test
  ```
  This should display similar to the following:
  ```shell
  2017-03-01 14:03:36 +0000 [info]: listening fluent socket on 0.0.0.0:24224
  ```
  If the fluent process is not running the response will be similar to the following:
  ```shell
  "connect failed: Connection refused - connect(2) for "127.0.0.1" port 24224"
  ```
  

 _**Note:** Typing `fluentd -help` gives an outline of `fluentd` commands available. If it throws error 'fluentd command not found', set `fluentd` binary path to PATH environment variable._

## References:
https://github.com/fluent/fluentd
