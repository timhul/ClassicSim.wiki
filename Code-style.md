# Code style

This is a page detailing function/member names.

# mixedCase() vs underscore_case() function names

TL:DR:

* mixedCase() is uniquely used for interface functions between QML and C++, *never* between C++ objects.
* underscore_case() is uniquely used between C++ objects, *never* between C++ and QML.

Long version:

You may have come across a strange mix of mixedCase() and python-like underscore_case() function names (see GUI/GUIControl.h as an example). Why is there a mix?

The reasons are simple: At the time of starting this project I had not worked in C++ for a few years and instead had worked in python almost exclusively, but was about to start a new assignment that was in C++. In order to refresh my memory (and because I, like everyone else, got bitten by the vanilla bug with BlizzCon 2017) this project was started with very pythonic function names. So, the project started out as only containing underscore names.

A few months after the start the project was converted from a regular console application to a QML application to leverage the advantages of the (fairly) easy to use QML language. It was soon discovered that QML *requires* mixedCase for properties and invokable C++ functions. I started converting everything to mixedCase, but realized fairly soon I found it difficult to distinguish the QML and C++ portions, so I reverted most of those changes and instead decided to define the naming policy as described in the TL;DR above.