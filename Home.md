# Welcome to the Maxine VM project

A next generation, highly productive platform for virtual machine research.

## Quick Link Summary

  * [Team](./People), [Publications](./Publications), [FAQ](./FAQ)
  * [Contributing](#contributing-to-maxine)
  * [Download, Build & Run](./Build-and-Usage-Instructions)
  * [Status](./Status),
    [Bugs](https://github.com/beehive-lab/Maxine-VM/issues),
    [Mailing List](https://groups.google.com/forum/#!forum/maxinevm),
    [Testing](./Build-and-Usage-Instructions#testing-maxine),
    [Profiling](./Build-and-Usage-Instructions#profiling),
    [Virtual Machine Level Analysis](./Virtual-Machine-Level-Analysis)
  * IDEs: [Eclipse](./IDEs#eclipse), [Netbeans](./IDEs#netbeans),
    [IntelliJ](./IDEs#intellij)
  * Maxine Tools: [Inspector](./Inspector),
    [mx script](./Build-and-Usage-Instructions#the-mx-script)
  * Tech Topics:
    [Glossary](./Glossary),
    [Actors](./Glossary#Actors),
    [Boot Image](./Boot-Image),
    [Code Eviction](./Code-Eviction),
    [Code Dependencies](./Code-Dependencies),
    [CompilationBroker](./Schemes.md#compiler-strategy-(compilationbroker)),
    [Inspector-VM Interaction](./Inspector‐VM-Interaction),
    [JDK](./Glossary#jdk-interoperation),
    [Logging and Tracing](./Glossary#logging-and-tracing),
    [Memory Management](./Memory-Management),
    [Objects](./Objects),
    [ReferenceMapInterpreter](./Glossary#referencemapinterpreter),
    [Schemes](./Schemes),
    [Snippets](./Snippets),
    [Stack Walking](./Stack-Walking),
    [T1X](./Glossary#t1x-compiler),
    [Target Methods](./Glossary#target-method),
    [Threads](./Threads),
    [VM Tooling Interface](./VM-Tooling-Interface),
    [VM Operation](./VM-Operations)

## Project Overview

In this era of modern, managed languages we demand ever more from our
virtual machines: better performance, more scalability, and support for
the latest new languages.
Research and experimentation is essential but challenging in the context
of mature, complex, production VMs written in multiple languages.
The Maxine VM is a next generation platform that establishes a new
standard of productivity in this area of research.
It is written entirely in Java, completely compatible with modern Java
IDEs and the standard JDK, features a modular architecture that permits
alternate implementations of subsystems such as GC and compilation to be
plugged in, and is accompanied by a dedicated development tool
([the Maxine Inspector](./Inspector)) for debugging and visualizing
nearly every aspect of the VM's runtime state.

As of the 2.0 release, September 2013, Maxine is no longer an active
project at Oracle Labs.
As of the 2.1 release, April 2017 Maxine VM is actively maintained and
developed at the University of Manchester.

We believe that Maxine represents the state of the art in a research VM,
and actively encourage community involvement.
The Maxine sources, including VM, Inspector, and other supporting tools,
are Open Source and are licensed under GPL version 2.0.

## Citation

For the original Maxine VM please cite:  
[C. Wimmer et al, “Maxine: An approachable virtual machine for, and in, java”, In ACM TACO 2013.](http://dl.acm.org/citation.cfm?id=2400689&dl=ACM&coll=DL&CFID=748733895&CFTOKEN=73017278)

For Maxine VM >= v2.1 please cite:  
[Christos Kotselidis, et al. Heterogeneous Managed Runtime Systems: A Computer Vision Case Study. In 13th ACM SIGPLAN/SIGOPS International Conference on Virtual Execution Environments (VEE), 2017.](http://dl.acm.org/citation.cfm?id=3050764)

## Features

Some of the features of Maxine that make it a compelling platform for
(J)VM research include:

  * Nearly all of the code base is written in Java and exploits advanced
    language features appearing in JDK 5 and beyond: for example
    annotations, static imports, and generics.
  * The VM integrates with openJDK.
    There's no need to download (and build) other implementations of the
    standard Java classes.
  * The source code supports development in Eclipse, Netbeans or
    IntelliJ all of which provide excellent support for
    cross-referencing and browsing the code.
    It also means that refactoring can be confidently employed to
    continuously improve the structure of the code.
  * [The Maxine Inspector](./Inspector) produces visualizations of
    nearly every aspect of the VM runtime state, and provides advanced,
    VM-specific debugging.
  * The workspace includes `mx`, a powerful command line tool for
    building the VM as well as launching other programs in the code
    base, such as the [Inspector](./Inspector).
  * The source code is hosted on GitHub making downloading and
    collaboration easier.

## Getting Started

  * [Download and build Maxine](./Build-and-Usage-Instructions) from
    source on any of the
    supported [platforms](./Build-and-Usage-Instructions#platform).
  * Read the technical report
    ["Maxine: An Approachable Virtual Machine For, and In, Java"](https://community.oracle.com/docs/DOC-917520)
  * Send any questions to
    [this mailing list](https://groups.google.com/forum/#!forum/maxinevm) (maxinevm@googlegroups.com).
  * [Report bugs](#reporting-bugs).
  * Read about the current [status of the VM](./Status).
  * Learn more about [the Maxine Inspector](./Inspector), the companion
    tool for visualizing internal state and debugging the VM: video
    introduction, video demos, and written documentation.
  * Learn more about
    [Virtual Machine Level Analysis](./Virtual-Machine-Level-Analysis),
    an experimental extension for analysis the behavior of application
    (and eventually the VM).
  * View [publications and presentations](./Publications) about Maxine.
  * Read the [Glossary](./Glossary) and [FAQ](./FAQ).
  * Review some short notes on VM [technical topics](./VM-Internals)
  * Contact us on the
    [the mailing list](https://groups.google.com/forum/#!forum/maxinevm)
    (or [in private](mailto:christos.kotselidis@manchester.ac.uk)) and
    tell us about your work.

## Contributing to Maxine

Maxine is an open-source project, and we invite researchers and
developers to make contributions in the form of bug fixes, performance
enhancements, features, and so forth.

To push your code upstream use pull requests on GitHub.
However, note that we are doing most development in a private git tree
and we are working on a number of features which are not quite ready for
public release.
Therefore, we would strongly encourage you to get in touch before
starting to work on anything large, to avoid duplication of effort.
We can probably expedite our release of any work-in-progress (WIP)
features you might be interested in, if you do that

Contributors should adopt the following process once they think their
changes are ready to push:

1. Merge the latest changes from the Maxine master branch.
2. Test their code.
3. Make sure the code complies to the coding style of Maxine VM using
   `mx checkstyle`.
4. Open a new pull request where they explain their contribution and how
   it works in case of complex implementations.

The changes will then be reviewed and tested.
In case there are no errors, the contribution will be included in the
head repository.
In any other case the maintainer will be asked to resolve any issues and
update his code.

### Reporting Bugs

If you think you have found a bug which is not in the list of Known
issues, please open a new
issue [here](https://github.com/beehive-lab/Maxine-VM/issues), on
GitHub.
However, note that we have limited time available to investigate and fix
bugs which are not affecting the workloads we are using.
Therefore, if you can't pinpoint the cause of the bug yourself, we ask
that you provide as many details on how to reproduce it, and preferably
provide a statically linked executable which triggers it.

## Who writes this wiki?

  * Members of the core Maxine team at the Manchester University have
    write access.
  * External contributions are always welcome; please open an issue on
    GitHub with your contribution and a member of the Maxine team will
    review and incorporate it.
  * We encourage public comments on these pages, especially where a page
    should answer your question but doesn't.
    Please open an issue on GitHub or post on our user mailing list if
    this doesn't work for you.

## Acknowledgements

This wiki is heavily based on the original wiki pages (by Oracle) that
can be found
[here](https://web.archive.org/web/20150516045940/https://wikis.oracle.com/display/MaxineVM/Home) and
[here](https://community.oracle.com/community/java/java_hotspot_virtual_machine/maxine-vm).
