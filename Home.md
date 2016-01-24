### Welcome to the IterativeBiconnectedDecomposition wiki!

This repository contains methods for efficient Iterative Biconnected Components Decomposition
It also contains some other tools such as Community Degeneracy and Degeneracy programs. This project also contains a program which is used to prune a graph based on a degree threshold using GPU.


Following is the Structure of the project.


* .
* ├── bicc
* │   ├── include
* │   │   ├── bicc.h
* │   │   ├── connected_component.h
* │   │   ├── dfs.h
* │   │   └── dfs_helper.h
* │   ├── Makefile
* │   └── src
* │       └── bcc_decomposition.cpp
* ├── Community_Degeneracy
* │   ├── Community_Degeneracy.cpp
* │   ├── Degeneracy.cpp
* │   ├── file_list.txt
* │   ├── Makefile
* │   └── temp.txt
* ├── cub
* ├── Helper
* │   ├── ConvertToDesireFormat.cpp
* │   ├── helper
* │   ├── Makefile
* ├── include
* │   ├── CsrGraph.h
* │   ├── FileReader.h
* │   ├── Files.h
* │   ├── FileWriter.h
* │   ├── gputimer.h
* │   ├── Host_Timer.cpp
* │   ├── Host_Timer.h
* │   ├── mmio.cpp
* │   ├── mmio.h
* │   └── utils.h
* ├── LICENSE.TXT
* ├── pruning
* │   ├── KernelFilter.cu
* │   ├── KernelPruning.h
* │   ├── Main
* │   ├── Main.cpp
* │   └── Makefile
* ├── README.md


### Description of some important files.

**Subdirectory: include**

1. include/CsrGraph.h
   This file contains the graph representation in the Compressed Sparse Row format.
2. include/FileReader.h
   This file contains the class that handles input from a matrix-market format.This class is an added     abstraction over the mmio files.
3. include/FileWriter.h
   This file contains the class that handles output to a matrix-market format.This class is an added     abstraction over the mmio files.
4. include/Files.h
   This file contains a method that returns the names of all files in a directory.
5. include/mmio.cpp include/mmio.h
   This file contains the bare-bones matrix-market file handling logic.
6. include/HostTimer.cpp
   This file is used for obtaining the timing information in any cpu based program.
7. include/gputimer.h
   This file contains method for collecting timing information for gpu programs.

