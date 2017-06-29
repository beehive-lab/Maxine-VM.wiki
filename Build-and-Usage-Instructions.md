# Build and Usage Instructions

## Platform

Maxine is being developed and tested on the following configurations:

| Architecture | OS           | Java           | MaxineVM Version         |
| ------------ | ------------ | -------------- | ------------------------ |
| X86          | Ubuntu 16.04 | OpenJDK 7 u131 | 2.1.1                    |
| ARMv7        | Ubuntu 14.04 | OpenJDK 7 u25  | 2.1.0 (2.1.1 not tested) |

To get OpenJDK 7 u131 in Ubuntu 16.04 you can use the *experimental*
debian packages:

``` shell
cd /tmp
wget http://ftp.uk.debian.org/debian/pool/main/o/openjdk-7/openjdk-7-jdk_7u131-2.6.9-3_amd64.deb
wget http://ftp.uk.debian.org/debian/pool/main/o/openjdk-7/openjdk-7-jre_7u131-2.6.9-3_amd64.deb
wget http://ftp.uk.debian.org/debian/pool/main/o/openjdk-7/openjdk-7-jre-headless_7u131-2.6.9-3_amd64.deb
wget http://ftp.uk.debian.org/debian/pool/main/libj/libjpeg-turbo/libjpeg62-turbo_1.5.1-2_amd64.deb
sudo dpkg -i openjdk-7-jdk_7u131-2.6.9-3_amd64.deb openjdk-7-jre_7u131-2.6.9-3_amd64.deb openjdk-7-jre-headless_7u131-2.6.9-3_amd64.deb libjpeg62-turbo_1.5.1-2_amd64.deb
sudo apt-get install -f
```

### MaxineVM - JDK version compatibility table

The table below shows the JDK version required to build each version of MaxineVM.

| MaxineVM Version | Java Version     |
| ---------------- | ---------------- |
| 2.1.1            | Open JDK 7 u131  |
| 2.0 - 2.1.0      | Oracle JDK 7 u25 |
| < 2.0            | Oracle JDK 7 u6  |

## Structure of the Source Code

Maxine depends on the Graal compiler which, although originally started
in the Maxine project, is now independent and hosted in the OpenJDK
project on java.net.
Since Graal evolves independently from Maxine, it is necessary to use a
specific version of Graal that is known to be compatible with Maxine.
In addition, currently Maxine requires some patches to Graal, so we
provide the patched version
as
[a separate git repository](https://github.com/beehive-lab/Maxine-Graal).

When downloaded, the Maxine and Graal repositories should be placed in
the file system in sibling directories, for example
/Users/acme/ws/maxine and /Users/acme/ws/graal.

## Environment variables

1. Define the directory you want to work in:

        export WORKDIR=/path/to/workdir

2. Define the JDK to be used:

        export JAVA_HOME=/usr/lib/jvm/java-7-openjdk-amd64

3. Define `MAXINE_HOME`:

        export MAXINE_HOME=$WORKDIR/maxine

4. Define `GRALL_HOME`:

        export GRAAL_HOME=$WORKDIR/graal

5. Extend `PATH` to include the `mx` tool and the *to be generated* maxvm:

        export PATH=$PATH:$GRAAL_HOME/mxtool/:$MAXINE_HOME/com.oracle.max.vm.native/generated/linux/

## Building Maxine

Maxine can be developed, built and run either from the command line in a
shell or within an IDE.
This flexibility should suit a wide range of common workflows and
personal preferences.
For instance, developing in an IDE is productive for browsing,
modifying, and refactoring source code, while other tasks such as
running the VM with different command line options are better suited to
the shell.

### The mx script

To simplify working in the shell, the Maxine code base includes a Python
script that provides a command line interface to the Maxine system.
This script is modeled after the `hg` executable that comes with
Mercurial.
The script is found in the `$GRAAL_HOME/mxtool` directory and is named
`mx.py`.
The prerequisites for using this script are:

    /usr/bin/python must be Python 2.7

In addition to a set of global commands, `mx` supports the concept of a
"suite", which is a set of projects that comprise the suite,
dependencies on other suites, and a set of suite-specific commands.
The current working directory in which `mx` is executed defines the
"primary" suite.
When working with Maxine, Maxine is the primary suite and Graal is the
dependent.
The Maxine suite-specific information is stored in the mxmaxine
subdirectory.
Note, however, that in Graal it is stored in the mx subdirectory, not
mxgraal.

### Get the source code

Maxine is open source software, licensed under the GPL version 2.0 and
is hosted on [GitHub](https://github.com/beehive-lab/Maxine-VM).

This paragraph provides instructions on how to check out the Maxine
source code using Git.
To use these instructions, first install Git so that the `git` command
is available in your shell.
Once you can successfully execute the `git` command, you can checkout
Maxine Source Code by using the `git clone` command.

1. Create a directory for the project and enter it:

        mkdir $WORKDIR
        cd $WORKDIR

2. Get the Maxine VM source code:

        git clone https://github.com/beehive-lab/Maxine-VM.git maxine

   This command will create a directory named `maxine` with the contents
   checked out from the git repository.

3. Get the Graal compiler source code:

        git clone https://github.com/beehive-lab/Maxine-Graal.git graal

   This command will create a directory named `graal` with the contents
   checked out from the git repository.

### Updating your workspace with the latest changes

Later, when updates are available, you can use the standard git commands
to request the changes:

    git pull

Whenever you pull new changes into your working directory, it's
important to do a refresh.
If you are developing on the command line, then you should run mx clean
before running mx build.
If you are developing in an IDE, then you need to perform the
IDE-specific "refresh" action to inform it that the underlying source
files may have changed.
For example, in Eclipse, this means selecting all the projects in the
Package Explorer view and performing a refresh `File -> Refresh`.

For more information on how to use Git, see
the [Git site](https://git-scm.com/).

### Build

1. Enter the maxine source directory:

        cd $MAXINE_HOME

2. Compile the source code:

        mx build

   Executing `mx build` in the `$MAXINE_HOME` directory compiles the
   Java source code of Maxine to class files using `javac` (or the
   Eclipse batch compiler if you use the `-jdt` option) and compiles the
   native code of Maxine to executable code using your platform's C
   compiler.

   The build process attempts to download some necessary files from the
   internet.
   If you are behind a firewall set the `HTTP_PROXY` environment
   variable appropriately before starting the build.

3. Generate the boot image:

        mx image

   The `mx image` command is used to generate a boot image.
   This command runs Maxine on a host JVM to configure a prototype, then
   compiles its own code and data to create an executable program for
   the target platform.

#### Choice of Optimizing Compiler

Maxine provides two optimizing compilers, C1X and Graal.
The former, an evolution of the Hostpot client compiler, is very stable
but no longer under development.
Graal is more akin to the Hotspot server compiler and is under active
development and improvement.
The default image build still uses C1X as the optimizing compiler, but
it is possible to select Graal, both for runtime compilations and for
compiling the VM boot image (the latter is currently unstable).
To build a boot image with Graal as the runtime optimizing compiler, use
the following command:

    mx image @c1xgraal

In this case the optimizing compiler is actually a hybrid of C1X and
Graal, with C1X being used as a fallback option if the Graal compilation
fails.
Note that the VM boot image is considerably larger (~100MB) with Graal
included.

To compile the boot image itself with Graal, do:

    mx image @c1xgraal-boot

The Graal-compiled VM boot image will execute a few simple test programs
but currently is not robust enough to be the default.

## Running

With the native substrate and a boot image built, the Maxine VM can now
be executed.

The `mx vm` command handles the details of class and library paths and
provides an interface similar to the standard java launcher command.

The `mx` script includes a command to run a simple HelloWorld program to
verify that the VM is working.

    mx helloworld

Now let's use Maxine to run a more substantial program.

    mx vm -cp com.oracle.max.tests/bin test.output.GCTest2

To launch the VM (or any other command for that matter) without using
`mx`, the `-v` option echoes the commands issued by the mx script.

    mx -v helloworld

## Debugging

### Inspector

The Inspector is the tool co-developed with the VM for debugging.
Launching the Inspector is as simple as using the `mx inspect` command.

    mx inspect -cp com.oracle.max.tests/bin test.output.GCTest2

The Inspector window should appear in a few moments.
Go [here](./Inspector) for other ways of launching the
Inspector.

### Testing Maxine

#### Benchmarks

The most useful way to test Maxine is to execute some of the standard
benchmarks on the image previously built with the `mx image` command.
In this example, we will use the SpecJVM98 and DaCapo benchmarks.
After downloading the benchmarks, set the following environment
variables:

    export SPECJVM98_ZIP=/Users/acme/benchmarks/specjvm98.zip
    export DACAPOBACH_JAR=/Users/acme/benchmarks/dacapo-9.12-bach.jar

Then execute the following command:

    mx test -insitu -tests=specjvm98,dacapobach
    ----------------------------------------------------------------------------------------
    Running reference       SpecJVM98 _201_compress:               1607 ms
    Running maxvm (std)     SpecJVM98 _201_compress:               3309 ms           2.059x
    ----------------------------------------------------------------------------------------
    ...
    Running reference       DaCapo-bach avrora:                    3960 ms
    Running maxvm (std)     DaCapo-bach avrora:                   13815 ms           3.488x
    ----------------------------------------------------------------------------------------
    ...

Note that the harness used to run the benchmarks against a reference VM
is a little brittle.
In particular, it compares the output written to `stdout` by the two
executions and if they don't match, it determines the Maxine VM
execution to have failed.
We've noticed that for some benchmarks on some platforms, the execution
output is not such a reliable fingerprint.
To see the actual output of the benchmark, and the exact command used to
run it, look in the `maxine-tester/insitu` directory.

#### Regression testing

Maxine includes a set of tests that are useful in catching regressions
and measuring progress when making changes.
The two types of tests included in the distribution are described below.

##### JUnit tests

Tests the Maxine code base prior to building and running the VM.
For example, there are JUnit tests for the general purpose utility
classes in the Base project.
There are also JUnit tests that use the various IR interpreters to
ensure that each level of IR in Maxine's compiler produces the correct
output.

##### VM tests

These are tests that are executed on the VM.
The first subcategory of VM tests are very simple unit tests that test a
specific VM feature and/or Java bytecode instruction in isolation (i.e.
avoiding as many other VM features as possible).
To ensure strong isolation, these tests are built into the boot image
and executed in such a way that precludes using a more general testing
framework such as JUnit.
The second subcategory of VM tests are called output tests.
These tests are comprised of standard Java programs (i.e.
they have a class containing a main method) that produce some
deterministic output via System.out.
These tests compare the output of these programs when run under Maxine
VM and another trustworthy JVM (such as HotSpot).

### Debugging Maxine Java Tasks

The Maxine project includes a number of Java programs that can be
launched as commands of the `mx` script.
For example, the `mx image` command described above runs the
`com.sun.max.vm.prototype.BootImageGenerator` class on a host JVM.
This simplest way to debug such a command is to use the `-d` global
option of the mx script.
This will launch the Java program with extra options telling it to wait
and listen for a JDWP-capable debugger on port 8000.
You then configure a JDWP-enabled debugger to attach to this port.

The advantage of this approach is that you can easily launch the command
with different command line arguments without having to create/modify an
IDE launch configuration.

### Core dump

To get a core dump from a Maxine VM process, it is simplest to do `gcore
<pid>` from another shell.
This forces a core dump but does not terminate the process, which
continues after the dump is taken.
An alternative is to use `kill -s ABRT <pid>` which does kill the
process after the dump is taken.
One other difference is that `gcore` allows the path to the core dump
file to be specified with the `-c <corefile>` option, whereas `kill`
puts it in a default location, typically `core` in the current working
directory.

It is possible to force a core dump on a fatal VM error by setting the
option `-XX:+CoreOnError` when running the VM.

The following invocation:

    mx inspect --mode=attach --target=file --location=dumpfile

will then bring up the Inspector on the core dump.
If you omit the `--location` argument, it will put up a dialog box.

Unfortunately this will only work if the associated Maxine VM was run
with the `-XX:+MakeInspectable` option, otherwise some key data
structures needed by the Inspector will not have been created.

## Profiling

Various profiling tools are available for the Java platform, with
varying degrees of overhead.
Some tools require VM support and the Maxine VM includes two such
tools.
The first is a simple sampling based profiler with minimal overhead that
is provided in the standard VM image and enabled by the `-Xprof` command
line option.
The second tool is
the [Virtual Machine Level Analysis](./Virtual-Machine-Level-Analysis)
(VMA) system that works by instrumenting compiled code.
Using VMA requires a custom VM image to be built.

### Sampling Profiler

Maxine includes a simple sampling-based profiler. 
It is enabled with the `-Xprof` command line option.
The full syntax for the option is
`-Xprof:frequency=f,depth=d,dump=s,flat=t,sort=t,systhreads=t`, where
everything after the `-Xprof` is optional.
The control arguments have the following interpretation:

  * **frequency=f**: Sets the frequency of the samples to `f`
    milliseconds.
    The default is 10.
  * **depth=d**: Records the stacks of threads at sample points to a
    depth of `d`.
    The default is 16.
  * **dump=s**: Dumps the accumulated stack traces every s seconds.
    The default is zero which results in the traces being output only at
    VM termination.
  * **sort=t**: Sorts the stack traces by thread and sample counts if t
    is true.
    The default value is true unless dump is non-zero, as the sorting
    incurs both CPU and allocation overhead.
    In unsorted mode the stack traces are output in an arbitrary order,
    each followed by the list of threads and sample counts for that
    trace.
    In sorted mode, the traces for each thread are output separately,
    with the traces ordered from highest to lowest sample count.
  * **flat=t**: If t is true, the output is sorted and, for each sample,
    only the method at the top of the stack is listed.
    Therefore, this option also implies `depth=1`.
    The default value is `true`.
  * **systhreads=t**: Include system (VM) threads in the analysis if `t`
    is `true`.
    The default is false.

If the `=t` in the truth-valued options is omitted, it is the same as `t=true`.

The profiler is implemented as a separate thread that wakes up
periodically, based on the given frequency (slightly randomized), stops
all threads and records their stack traces.
Since threads only stop at safepoints there is some inevitable
inaccuracy in the reported trace.
In particular, a hot method that contains no loops will not appear in
the output.
However, the stack trace will likely show the closest caller that
contains a loop (or a system call that will cause the thread to reach a
safepoint).

The data is output using the Maxine log mechanism, so can be captured in
a file by setting the `MAXINE_LOG_FILE` environment variable.
