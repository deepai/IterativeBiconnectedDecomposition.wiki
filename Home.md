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

