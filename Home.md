# Welcome To The Open Source Maxine VM Project: A Next Generation, Highly Productive Platform for Virtual Machine Research

## Quick Link Summary

  * [Team](./People), [Collaborations](), [Publications](#publications), [FAQ]()
  * [Contributing]()
  * [Download](), [Build & Run](), [Platforms]()
  * [Status](), [Bugs](), [Mailing List](), [Testing](), [Profiling](),
	[Virtual Machine Level Analysis]()
  * IDEs: [Eclipse](), [Netbeans](), [IntelliJ]()
  * Maxine Tools: [Inspector](Inspector.md), [mx script]()
  * Tech Topics: [Glossary](), [Actors](), [Assembler](), [Boot Image](),
    [C1X](), [Code Eviction](), [Code Dependencies](), [CompilationBroker](),
    [MaxineGraal](), [Inspector-VM Interaction](), [JDK](), [Logging and Tracing](),
    [Memory Management](), [Objects](), [ReferenceMapInterpreter](), [Schemes](),
    [Snippets](), [Stack Walking](), [T1X](), [Target Methods](), [Threads](),
    [VM Tooling Interface](), [VM Operation](), [VMOptions](), [XIR]()

## Project Overview

In this era of modern, managed languages we demand ever more from our
virtual machines: better performance, more scalability, and support for
the latest new languages.  Research and experimentation is essential but
challenging in the context of mature, complex, production VMs written in
multiple languages.  The Maxine VM is a next generation platform that
establishes a new standard of productivity in this area of research.  It
is written entirely in Java, completely compatible with modern Java IDEs
and the standard JDK, features a modular architecture that permits
alternate implementations of subsystems such as GC and compilation to be
plugged in, and is accompanied by a dedicated development tool
([the Maxine Inspector](Inspector.md)) for debugging and visualizing nearly every
aspect of the VM's runtime state.

As of the 2.0 release, September 2013, Maxine is no longer an active
project at Oracle Labs.  As of the 2.1 release, April 2017 Maxine VM is
actively maintained and developed at the University of Manchester.

We believe that Maxine represents the state of the art in a research VM,
and actively encourage community involvement.  The Maxine sources,
including VM, Inspector, and other supporting tools, are Open Source and
are licensed under GPL version 2.0.

## Publications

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
  * The VM integrates with Oracle's standard JDK. There's no need to
    download (and build) other implementations of the standard Java
    classes. In addition, Oracle's JDK is the most compliant and mature
    implementation of the standard Java classes available.
  * The source code supports development in Eclipse, Netbeans or
    IntelliJ all of which provide excellent support for
    cross-referencing and browsing the code. It also means that
    refactoring can be confidently employed to continuously improve the
    structure of the code.
  * The Maxine Inspector produces visualizations of nearly every aspect
    of the VM runtime state, and provides advanced, VM-specific
    debugging.
  * The workspace includes mx, a powerful command line tool for building
    the VM as well as launching other programs in the code base, such as
    the Inspector.
  * The VM and Inspector run on modern platforms.
  * The workspace is hosted in a Mercurial repository making downloading
    and collaboration easier.

## Getting Started

  * Download and build Maxine from source on any of the supported platforms.
  * Read the technical report "Maxine: An Approachable Virtual Machine
    For, and In, Java"
  * Send any questions or bug reports to this mailing list.
  * Read about the current status of the VM.
  * Learn more about the Maxine Inspector, the companion tool for
    visualizing internal state and debugging the VM: video introduction,
    video demos, and written documentation.
  * Learn more about Virtual Machine Level Analysis, an experimental
    extension for analysis the behavior of application (and eventually
    the VM).
  * View publications and presentations about Maxine.
  * Read the Glossary and FAQ.
  * Review some short notes on VM technical topics
  * Visit our Collaborations page and tell us about your work.


## Who writes this wiki?

  * Members of the core Maxine team at the Manchester University have
    write access.
  * External contributions are always welcome; please open an issue on
    GitHub with your contribution and a member of the Maxine team will
    review and incorporate it.
  * We encourage public comments on these pages, especially where a page
    should answer your question but doesn't.  Please open an issue on
    GitHub or post on our user mailing list if this doesn't work for
    you.

## Acknowledgements

This wiki is heavily based on the original wiki pages (by Oracle) that
can be
found
[here](https://web.archive.org/web/20150516045940/https://wikis.oracle.com/display/MaxineVM/Home) and
[here](https://community.oracle.com/community/java/java_hotspot_virtual_machine/maxine-vm).
