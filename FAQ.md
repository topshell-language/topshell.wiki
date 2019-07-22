# Is TopShell a shell?

TopShell is not a traditional Unix shell. The experience is much closer Jupyter, ObservableHQ or Matlab than eg. Bash. However, [according to Wikipedia](https://en.wikipedia.org/wiki/Shell_(computing)), it might just be a shell in the more general sense:

> In computing, a shell is a user interface for access to an operating system's services. In general, operating system shells use either a command-line interface (CLI) or graphical user interface (GUI), depending on a computer's role and particular operation. It is named a shell because it is the outermost layer around the operating system kernel.

Regardless, it's perhaps better to think of it as a purely functional scripting language and environment.


# Why are the binaries so big?

The TopShell binary is a single exectuable file that includes a virtual machine, a standard library, a compiler, a web server, a code editor, and assets, in about 40 mb. Pretty big.

To put that into perspective - [the recommended way of running Jupyter is to run a 500+ mb installer](https://jupyter.org/install#installing-jupyter-notebook-using-anaconda).

Compared to most language distributions, TopShell is actually rather slim. Consider the following downloads: [Go](https://golang.org/dl/) (~120 mb), [GCC](ftp://ftp.lip6.fr/pub/gcc/releases/gcc-9.1.0/) (~120 mb) and [Java](https://www.oracle.com/technetwork/java/javase/downloads/jdk12-downloads-5295953.html) (~150 mb). 

And this is as it should be, considering that TopShell is still a young project.


# Why does TopShell run in a browser?

The browser contains the only cross-platform UI framework that's preinstalled on practically all desktop systems, and one of the most widely implemented virtual machines. It's quite common to have a browser running all day long. In that light, running in a browser tab is actually quite lightweight.


# Is TopShell written in JavaScript?

The compiler is written in Scala and compiled to JavaScript using Scala.js. TopShell itself also compiles to JavaScript, and there's a simple FFI for exposing JavaScript functions to TopShell in a statically typed manner.

