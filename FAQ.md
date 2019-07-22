# Is TopShell a shell?

TopShell is not a traditional Unix shell. The experience is much closer Jupyter, ObservableHQ or Matlab than eg. Bash. However, [according to Wikipedia](https://en.wikipedia.org/wiki/Shell_(computing)), it might just be a shell in the more general sense:

> In computing, a shell is a user interface for access to an operating system's services. In general, operating system shells use either a command-line interface (CLI) or graphical user interface (GUI), depending on a computer's role and particular operation. It is named a shell because it is the outermost layer around the operating system kernel.


# Why are the binaries so big?

The TopShell binary is a single exectuable file with essentially no dependencies that includes a virtual machine, a standard library, a compiler, a web server, a code editor, and assets, in about 40 mb. Pretty big.

But then again - the [recommended way to run Jupyter](https://jupyter.org/install#installing-jupyter-notebook-using-anaconda) is to run a ~500 mb installer. 

You may also compare it to [Go](https://golang.org/dl/) (~120 mb), [GCC](ftp://ftp.lip6.fr/pub/gcc/releases/gcc-9.1.0/) (~120 mb) and [Java](https://www.oracle.com/technetwork/java/javase/downloads/jdk12-downloads-5295953.html) (~150 mb).

