# ScyllaDB

# Building ScyllaDB on Linux on z Systems

Scylla (https://github.com/scylladb/scylla) is a new approach to NoSQL data store design, optimized for modern hardware. The typical design of NoSQL data stores (left) consists of a JVM which runs on top of Linux, utilizes the page cache, and uses complex memory allocation strategies to “trick” the JVM garbage collector to avoid stop-the-world pauses. Such a design suffers from sudden latency hiccups, expensive locking, and low throughput due to low processor utilization.

![Image of Yaktocat](http://www.scylladb.com/wp-content/uploads/architecture.png)

The Scylla design, right, is based on a modern shared-nothing approach. Scylla runs multiple engines, one per core, each with its own memory, CPU and multi-queue NIC. We can easily reach 1 million CQL operations on a single commodity server. In addition, Scylla targets consistent low latency, under 1 ms, for inserts, deletes, and reads.

credit: scylladb.com

At the moment, ScyllaDB is not available in the supported operating systems yet. Following these instructions, ScyllaDB can be built on RHEL7+, SLES12+ and Ubuntu 16.04+ on Linux on z Systems


## Prerequisite

- GCC 5.2
- ninja (https://github.com/ninja-build/ninja)
- ragel (https://github.com/bnoordhuis/ragel)
- thrift (https://thrift.apache.org/docs/install/)
- yamlcpp 0.5.3 (https://github.com/jbeder/yaml-cpp/blob/master/install.txt)
- antlr3 (https://github.com/linux-on-ibm-z/docs/wiki/Building-ANTLR-3)
- Boost Library 1.55 (http://www.boost.org/doc/libs/1_55_0/doc/html/bbv2/installation.html)
- libcrypto (https://github.com/openssl/openssl/blob/master/INSTALL)
- jsoncpp-1.7.7 (https://github.com/open-source-parsers/jsoncpp)
- lz4 (https://github.com/lz4/lz4)

## STEP1: Download the source code

```
git clone https://github.com/scylladb/scylla scylla-1.3
```

## STEP2: Switch to the branch 1.3

```
cd scylla-1.3/
git checkout branch-1.3
SRC_DIR=`pwd`
```

## STEP3: Initialize the submodules

```
git submodule init
git submodule update --init --recursive
```

## STEP4: Configure scyllaDB

`./configure.py --mode=release --with=scylla --disable-xen`


## STEP5: Make Changes to the build scripts `build.ninja`


`-march=nehalem` is an Intel target, change it to `-march=zEC12` to support s390x.

```bash
for build_script in `find . -name "build.ninja"`
do
sed -i 's/-march=nehalem/-march=zEC12/g' $build_script
done
```

## STEP6: Make Code Changes to: `./build/release/gen/Cassandra.cpp`

First, run the following build command to trigger the source code generation for Cassandra files.
```
ninja -j8
```

The above command will fail at some point, now is time to execute the following command

```bash
cd build/release/gen
sed -i "s/apache::thrift::protocol::TInputRecursionTracker/::apache::thrift::protocol::TInputRecursionTracker/" Cassandra.cpp cassandra_types.cpp
sed -i "s/apache::thrift::protocol::TOutputRecursionTracker/::apache::thrift::protocol::TOutputRecursionTracker/" Cassandra.cpp cassandra_types.cpp
cd -
```

After these `sed` commands, rerun the build process:

```
ninja -j8
```

## STEP7: Make Code Changes to: ./utils/crc.hh

1. Remove the include statement of `smmintrin.h` which is Intel specific, for the crc32 function calls in this module
2. Comment out all the function calls of `_mm_crc32_*()`. This should be replaced by Boost library's CRC32 utility or the CRC32-S390x implementation in the future.

The following is the `diff` log for the changes, in short, replace the `_mm_crc32_` function calls with `0`, this is to skip CRC32 checksum in the server.

```c++
diff --git a/utils/crc.hh b/utils/crc.hh
index 0a82905..9b23e6e 100644
--- a/utils/crc.hh
+++ b/utils/crc.hh
@@ -22,7 +22,10 @@
#pragma once

#include <cstdint>
-#include <smmintrin.h>
+//#include <smmintrin.h>

class crc32 {
     uint32_t _r = 0;
@@ -31,28 +34,28 @@ class crc32 {
     // host byte order (i.e. equivalent to storing
     // the value in a buffer and crcing the buffer).
     void process(int8_t in) {
-        _r = _mm_crc32_u8(_r, in);
+        _r = 0; // _mm_crc32_u8(_r, in);
     }
     void process(uint8_t in) {
-        _r = _mm_crc32_u8(_r, in);
+        _r = 0; //_mm_crc32_u8(_r, in);
     }
     void process(int16_t in) {
-        _r = _mm_crc32_u16(_r, in);
+        _r = 0; //_mm_crc32_u16(_r, in);
     }
     void process(uint16_t in) {
-        _r = _mm_crc32_u16(_r, in);
+        _r = 0; //_mm_crc32_u16(_r, in);
     }
     void process(int32_t in) {
-        _r = _mm_crc32_u32(_r, in);
+        _r = 0; //_mm_crc32_u32(_r, in);
     }
     void process(uint32_t in) {
-        _r = _mm_crc32_u32(_r, in);
+        _r = 0; //_mm_crc32_u32(_r, in);
     }
     void process(int64_t in) {
-        _r = _mm_crc32_u64(_r, in);
+        _r = 0; //_mm_crc32_u64(_r, in);
     }
     void process(uint64_t in) {
-        _r = _mm_crc32_u64(_r, in);
+        _r = 0; //_mm_crc32_u64(_r, in);
     }
```

## STEP8: Making Code Changes to: ./main.cc

Comment out the block in `static bool cpu_sanity()` where it checks if the platform has SSE 4.2 support, which is only available on Intel platform.

```c++
diff --git a/main.cc b/main.cc
index e3a2eac..c55ee66 100644
--- a/main.cc
+++ b/main.cc
@@ -228,10 +228,12 @@ class directories {
}

static bool cpu_sanity() {
+    /*
     if (!__builtin_cpu_supports("sse4.2")) {
         std::cerr << "Scylla requires a processor with SSE 4.2 support\n";
         return false;
     }
+    */
     return true;
}

```

## STEP9: Make Code Changes to: ./seastar/core/reactor.cc

1. Remove the include statement of `xmmintrin.h`
2. Remove the function call of `_mm_pause()`
3. Enable the option of `num-io-queues` option

> `#include <xmmintrin.h>` is an Intel specific header file contains a set of utilities that are implemented with hardware exploitation including `_mm_pause()`, which is to hint the CPU that it can pause there. Removing `_mm_pause()` may cause performance degradation and energy waste in this busy loop.

```c++
diff --git a/core/reactor.cc b/core/reactor.cc
index 4cd9107..32ad099 100644
--- a/core/reactor.cc
+++ b/core/reactor.cc
@@ -81,7 +81,8 @@
#include <osv/newpoll.hh>
#endif

-#include <xmmintrin.h>
+//#include <xmmintrin.h>

using namespace std::chrono_literals;

@@ -1989,7 +1990,7 @@ int reactor::run() {
                 report_exception("Exception while running idle cpu handler", std::current_exception());
             }
             if (go_to_sleep) {
-                _mm_pause();
+                //_mm_pause();
                 if (idle_end - idle_start > _max_poll_time) {
                     sleep();
                     // We may have slept for a while, so freshen idle_end
@@ -2541,12 +2542,12 @@ sstring network_stack_registry::default_stack() {
         ("hugepages", bpo::value<std::string>(), "path to accessible hugetlbfs mount (typically /dev/hugepages/something)")
         ("lock-memory", bpo::value<bool>(), "lock all memory (prevents swapping)")
         ("thread-affinity", bpo::value<bool>()->default_value(true), "pin threads to their cpus (disable for overprovisioning)")
-#ifdef HAVE_HWLOC
+//#ifdef HAVE_HWLOC
         ("num-io-queues", bpo::value<unsigned>(), "Number of IO queues. Each IO unit will be responsible for a fraction of the IO requests. Defaults to the
         ("max-io-requests", bpo::value<unsigned>(), "Maximum amount of concurrent requests to be sent to the disk. Defaults to 128 times the number of IO qu
-#else
-        ("max-io-requests", bpo::value<unsigned>(), "Maximum amount of concurrent requests to be sent to the disk. Defaults to 128 times the number of proce
-#endif
+//#else
+//        ("max-io-requests", bpo::value<unsigned>(), "Maximum amount of concurrent requests to be sent to the disk. Defaults to 128 times the number of pro
+//#endif
         ;
     return opts;
}
```

## STEP10: Make Code Changes to ./transport/server.cc

Replace all occurrences of `column_count()` with `value_count()`

Line 1090, change:
```
for (auto&& cell : row | boost::adaptors::sliced(0, rs.get_metadata().column_count())) {
```
to
```
for (auto&& cell : row | boost::adaptors::sliced(0, rs.get_metadata().value_count())) {
```

Line 1741, change:
```
write_int(m.column_count());
```
to
```
write_int(m.value_count());
```

Line 1759, change:
```
for (uint32_t i = 0; i < m.column_count(); ++i, ++names_i) {
```
to
```
for (uint32_t i = 0; i < m.value_count(); ++i, ++names_i) {
```


## STEP11: Compile and Link

```
ninja -j2
```


## STEP12: Run ScyllaDB

* Run Scylla
```
./build/release/scylla
```
* run Scylla with one CPU and ./tmp as data directory
```
./build/release/scylla --datadir tmp --commitlog-directory tmp --smp 1
```

* For more run options:
```
./build/release/scylla --help
```

# Reference

https://github.com/scylladb/scylla
https://github.com/scylladb/seastar/wiki/Building-Seastar
