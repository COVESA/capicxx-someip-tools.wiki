## CommonAPI C++ in 10 minutes (with SOME/IP)

### Table of contents
[Step 1: Preparation / Prerequisites](#### Step 1: Preparation / Prerequisites)
[Step 2: Build the CommonAPI Runtime Library](#### Step 2: Build the CommonAPI Runtime Library)
[Step 3: Build the CommonAPI SOME/IP Runtime Library](#### Step 3: Build the CommonAPI SOME/IP Runtime Library)
[Step 4: Write the Franca file and generate code](#### Step 4: Write the Franca file and generate code)
[Step 5: Write the client and the service application](#### Step 5: Write the client and the service application)
[Step 6: Build and run](#### Step 6: Build and run)

#### Step 1 & 2: Preparation / Prerequisites

The following description is tested with CommonAPI 3.1.10 and assumes that you use a standard Linux distribution (I tested it with Xubuntu 14.04) and that you have installed git and (CMake >=2.8). Please note that the  code generators need the java 8 runtime environment. If you didn't pass the instructions of the page "CommonAPI C++ D-Bus in 10 minutes" then do now step 2 in order to get and build the CommonAPI runtime library.

#### Step 3: Build the CommonAPI SOME/IP Runtime Library

Start again with cloning the source code of CommonAPI-SomeIP:

```bash
$ git clone https://github.com/GENIVI/capicxx-someip-runtime.git
```
Just as CommonAPI C++ D-Bus requires the D-Bus library libdbus, the SOME/IP binding builds on the SOME/IP core library vsomeip. Fortunately. the source code of this library can be easily downloaded from github. Just clone the vsomeip repository:

```bash
$ git clone https://github.com/GENIVI/vsomeip.git
```

Before you can go ahead with compiling vsomeip you must ensure that the prerequisites are fulfilled. vsomeip uses the standard cross-platform C++ library Boost.Asio for the implementation of some core network functions. Before you can compile the vsomeip library make sure that Boost is installed on your system. You can follow the installation instructions at http://www.boost.org/doc/libs/1_59_0/more/getting_started/unix-variants.html, but if you have an Ubuntu platform it is easier to install it with the package manager APT (see also the README on https://github.com/GENIVI/vsomeip):

- Ubuntu 14.04:
-- sudo apt-get install libboost-system1.54-dev libboost-thread1.54-dev libboost-log1.54-dev
- Ubuntu 12.04: a PPA is necessary to use version 1.54 of Boost:
-- URL: https://launchpad.net/~boost-latest/+archive/ubuntu/ppa
-- sudo add-apt-repository ppa:boost-latest/ppa
-- sudo apt-get install libboost-system1.54-dev libboost-thread1.54-dev libboost-log1.54-dev

When Boost has been successfuly installed, you can build vsomeip without further difficulty as usual:

```bash
$ cd vsomeip
<.>/vsomeip$ mkdir build
<.>/vsomeip$ cd build
<.>/vsomeip/build$ cmake ..
<.>/vsomeip/build$ make
```

On my system CMake prints out the following lines concerning BOOST:

```bash
-- Boost version: 1.55.0
-- Found the following Boost libraries:
--   system
--   thread
--   log
```

This works, but in order to avoid some special problems afterwards I recommend to add some parameters to your CMake call:

```bash
<.>/vsomeip/build$ cmake -DENABLE_SIGNAL_HANDLING=1 -DDIAGNOSIS_ADDRESS=0x10 ..
```

With `ENABLE_SIGNAL_HANDLING=1` the signal handling of vsomeip (SIGINT/SIGTERM) is enabled; that you can abort vsomeip applications by ctrl-c. The second parameter `DIAGNOSIS_ADDRESS` specifies the first byte of the SOME/IP client ID (don't care if you do not know at the moment what it is). You just have to know that the client ID is a number in the SOME/IP message header which has to be unique in the system. In order to make sure that it is unique, for each device (or node) the vsomeip implementation sets the first byte of this client ID to a fixed value which must be different for all devices in the SOME/IP network. If you only intend to communicate locally via SOME/IP this is not necessary.

Now it should be no problem to build the CommonAPI C++ SOME/IP runtime library:

```bash
$ cd capicxx-someip-runtime
<.>/capicxx-someip-runtime$ mkdir build
<.>/capicxx-someip-runtime$ cd build
<.>/capicxx-someip-runtime/build$ cmake -DUSE_INSTALLED_COMMONAPI=OFF ..
<.>/capicxx-someip-runtime/build$ make
```

As with D-Bus we do not install the CommonAPI C++ SOME/IP library, the library `libCommonAPI-SomeIP.so` is (should be :sweat_drops:) just in the actual build directory.

#### Step 4: Write the Franca file and generate code

Now follow again the instructions of the page "CommonAPI C++ D-Bus in 10 minutes", Step 4:
- Create a sub-directory project in your work directory and then the sub-directory fidl in the project directory.
- Change to this sub-directory.
- Now create HelloWorld.fidl as described in the D-Bus tutorial. It's CommonAPI: concerning the interface definition in the fidl there is no difference.

But the SOME/IP specification additionally requires the definition of service and method identifiers. Franca IDL provides the possibility to provide this kind of IPC framework specific parameters by means of so-called Franca deployment files. These deployment files have the ending `.fdepl` and have a Franca-like syntax (deployment parameter file). The exact content (which deployment parameters must be provided) must be specified also in a fdepl-file (deployment specification file). The deployment specification file which is implemented by the CommonAPI C++ SOME/IP specification can be found in the SOME/IP code generator project. If you don't want to check out the complete tools project just have a look at https://github.com/GENIVI/capicxx-someip-tools; you will find the file `CommonAPI-SOMEIP_deployment_spec.fdepl` in the directory *org.genivi.commonapi.someip/deployment*.

Based on this deployment specification it is possible to write the deployment parameter file; usually we call it like the fidl file, just with the ending `fdepl`.

```java
import "platform:/plugin/org.genivi.commonapi.someip/deployment/CommonAPI-SOMEIP_deployment_spec.fdepl"
import "HelloWorld.fidl"

define org.genivi.commonapi.someip.deployment for interface commonapi.HelloWorld {
	SomeIpServiceID = 4660

	method sayHello {
		SomeIpMethodID = 123
	}
}

define org.genivi.commonapi.someip.deployment for provider MyService {
	instance commonapi.HelloWorld {
		InstanceId = "test"
		SomeIpInstanceID = 22136
	}
}
```

The SOME/IP deployment specification has some mandatory parameters; it imports the binding independent CommonAPI deployment specification. Therefore we find the parameter InstanceId in the instance deployment.

Now you need the SOME/IP code generator. It can be downloaded for a certain release just as the other code generators from github. Call the SOME/IP generator similar to the  CommonAPI C++ D-Bus code generator before (I assume again that you have the code generator executables in cgen subfolder):

```bash
<.>/project$ ./cgen/commonapi-generator/commonapi-generator-linux-x86 -sk ./fidl/HelloWorld.fidl
<.>/project$ ./cgen/commonapi_someip_generator/commonapi-someip-generator-linux-x86 ./fidl/HelloWorld.fdepl
```

***
:exclamation: Please note that there are some SOME/IP parameters mandatory. Therefore the input file for the code generator is the deployment parameter file (fdepl); the fidl file itself cannot be used.
***

Go to the directory with the generated sources and have a look:

```bash
$ cd src-gen/v1/commonapi
<.>/src-gen/v1/commonapi$ ls
HelloWorld.hpp HelloWorldSomeIPDeployment.cpp HelloWorldSomeIPProxy.hpp HelloWorldStubDefault.cpp HelloWorldProxyBase.hpp HelloWorldSomeIPDeployment.hpp HelloWorldSomeIPStubAdapter.cpp HelloWorldStubDefault.hpp HelloWorldProxy.hpp HelloWorldSomeIPProxy.cpp HelloWorldSomeIPStubAdapter.hpp HelloWorldStub.hpp
```

#### Step 5: Write the client and the service application

It's CommonAPI C++ :clap: Just follow step 5 of "CommonAPI C++ D-Bus in 10 minutes". There is no difference.

#### Step 6: Build and run

Since you must have installed CMake in order to build the CommonAPI runtime libraries, the fastest way to compile and build our applications is to write a simple CMake file. Create a new file CMakeLists.txt directly in the project directory:

```cmake
cmake_minimum_required(VERSION 2.8)

set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -pthread -std=c++0x")
include_directories(
    src-gen
    $ENV{RUNTIME_PATH}/capicxx-core-runtime/include
    $ENV{RUNTIME_PATH}/capicxx-someip-runtime/include
    $ENV{RUNTIME_PATH}/vsomeip/interface
)
link_directories(
    $ENV{RUNTIME_PATH}/capicxx-core-runtime/build
    $ENV{RUNTIME_PATH}/capicxx-someip-runtime/build
    $ENV{RUNTIME_PATH}/vsomeip/build
)
add_executable(HelloWorldClient
	src/HelloWorldClient.cpp
	src-gen/v1/commonapi/HelloWorldSomeIPProxy.cpp
	src-gen/v1/commonapi/HelloWorldSomeIPDeployment.cpp
)
target_link_libraries(HelloWorldClient CommonAPI CommonAPI-SomeIP vsomeip)
add_executable(HelloWorldService
	src/HelloWorldService.cpp
	src/HelloWorldStubImpl.cpp
	src-gen/v1/commonapi/HelloWorldSomeIPStubAdapter.cpp
	src-gen/v1/commonapi/HelloWorldStubDefault.cpp
	src-gen/v1/commonapi/HelloWorldSomeIPDeployment.cpp
)
target_link_libraries(HelloWorldService CommonAPI CommonAPI-SomeIP vsomeip)
```

Now call CMake and make (remember that we created the build directory before):

```bash
<.>/build$ cmake ..
<.>/build$ make
```

Now we are on the verge to start the service and the client application. With earlier vsomeip versions it was necessary to create a configuration file for vsomeip but for simple HelloWorld applications without any external communication this is not necessary. Therefore we go ahead without any further activities:

```bash
<.>/build$ ./HelloWorldService &
2016-12-12 08:44:33.260469 [info] Default configuration module loaded.
2016-12-12 08:44:33.260517 [info] Initializing vsomeip application "service-sample".
2016-12-12 08:44:33.260637 [info] SOME/IP client identifier configured. Using 1001 (was: 0000)
2016-12-12 08:44:33.260690 [info] No routing manager configured. Using auto-configuration.
2016-12-12 08:44:33.260724 [info] Instantiating routing manager [Host].
2016-12-12 08:44:33.260841 [info] init_routing_endpoint Routing endpoint at /tmp/vsomeip-0
2016-12-12 08:44:33.260950 [info] Client [1001] is connecting to [0] at /tmp/vsomeip-0
2016-12-12 08:44:33.261012 [info] Service Discovery enabled. Trying to load module.
2016-12-12 08:44:33.261231 [info] Service Discovery module loaded.
2016-12-12 08:44:33.261331 [info] Application(service-sample, 1001) is initialized (11, 100).
2016-12-12 08:44:33.261895 [info] OFFER(1001): [1234.5678:1.0]
Successfully Registered Service!
Waiting for calls... (Abort with CTRL+C)
2016-12-12 08:44:33.262143 [info] Starting vsomeip application "service-sample" using 2 threads
2016-12-12 08:44:33.263693 [info] Watchdog is disabled!
2016-12-12 08:44:33.263989 [info] vSomeIP 2.5.2
2016-12-12 08:44:33.264096 [info] Network interface "lo" is up and running.
2016-12-12 08:44:33.466823 [info] Port configuration missing for [1234.5678]. Service is internal.
<.>/build$ ./HelloWorldClient
2016-12-12 08:45:40.470731 [info] Parsed vsomeip configuration in 0ms
2016-12-12 08:45:40.471458 [info] Default configuration module loaded.
2016-12-12 08:45:40.471644 [info] Initializing vsomeip application "client-sample".
2016-12-12 08:45:40.472069 [info] SOME/IP client identifier configured. Using 1002 (was: 0000)
2016-12-12 08:45:40.472246 [info] No routing manager configured. Using auto-configuration.
2016-12-12 08:45:40.472378 [info] Instantiating routing manager [Proxy].
2016-12-12 08:45:40.472808 [info] Client [1002] is connecting to [0] at /tmp/vsomeip-0
2016-12-12 08:45:40.473233 [info] Listening at /tmp/vsomeip-1002
2016-12-12 08:45:40.473411 [info] Application(client-sample, 1002) is initialized (11, 100).
Checking availability!
2016-12-12 08:45:40.476118 [info] Starting vsomeip application "client-sample" using 2 threads
2016-12-12 08:45:40.497001 [info] Client 1002 successfully connected to routing  ~> registering..
2016-12-12 08:45:40.497741 [info] Application/Client 1002 is registering.
2016-12-12 08:45:40.497881 [info] Client [1001] is connecting to [1002] at /tmp/vsomeip-1002
2016-12-12 08:45:40.498225 [info] Application/Client 1002 is registered.
2016-12-12 08:45:40.498408 [info] REGISTERED_ACK(1002)
2016-12-12 08:45:40.498539 [info] REQUEST(1002): [1234.5678:1.4294967295]
Available...
2016-12-12 08:45:40.502828 [info] Client [1002] is connecting to [1001] at /tmp/vsomeip-1001
sayHello('Bob'): 'Hello Bob!'
Got message: 'Hello Bob!'
Waiting abort... (Abort with CTRL+C)
<.>/build$
```