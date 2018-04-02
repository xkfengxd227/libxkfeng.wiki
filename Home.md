## Author
Hi, my name is xkfeng. I am a primer researcher in the area of high-dimensional indexing and approximate query processing, such as nearest neighbor (NN) search, furthest neighbor search, etc..

## Content
I like to make a realization by myself when encountering an amazing algorithms during the research. With time goes by, the amount of codes is getting bigger and bigger. Therefore I decide to maintain them on GitHub. Therefore, this is a collection them, and I name it libxkfeng. 

Most of the codes are related to NN search. And the content can be divided into two kinds.
- basic definitions and functions (in the root folder)
- small projects (in a sub folder)

## Necessary to run this library
### Platform
It runs on Linux OS (my version is Ubuntu 14.04 or Ubuntu 14.10)

### Base Library
It is strongly noticed that the **Yael library** must be installed in your computer to make a basic to run this library normally.

Yael is a library implementing computationally intensive functions used in large scale image retrieval, such as neighbor search (NN), clustering and inverted files. The library offers interfaces for C, Python and Matlab.

Libxkfeng mainly relies on Yael for many swift codes of essential operations for high-dimensional vector processing, such as vector operations, kmeans (including parallel version), etc. 

You can download Yael from https://gforge.inria.fr/projects/yael/. You can also make a reference of installing Yael in your computer to this blog, https://blog.csdn.net/xd227/article/details/48860635.

## Conponent
### linear order
Contains the realization of z-order, gray curve and hilbert curve. Including encode and decode.