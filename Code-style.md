# C++ Code Style

This is a page detailing C++ code style that shall be used in this project.

# mixedCase() vs underscore_case() function names

TL:DR:

* mixedCase() is uniquely used for interface functions between QML and C++, *never* between C++ objects.
* underscore_case() is uniquely used between C++ objects, *never* between C++ and QML.

Long version:

You may have come across a strange mix of mixedCase() and python-like underscore_case() function names (see GUI/GUIControl.h as an example). Why is there a mix?

The reasons are simple: At the start of the project my professional background had been python for a few years (in python function names should contain underscores), where C++ was only tangentially relevant, and therefore practically unused since university.

A few months after the start the project was converted from a regular console application to a QML application to leverage the advantages of the QML language. QML *requires* mixedCase for properties and invokable C++ functions. Everything was converted to mixedCase, but it was difficult to distinguish the C++ to QML interface from the regular C++ to C++ object interface, so I reverted most of those changes and instead decided to define the naming policy as described in the TL;DR above.

# Header inclusion order and forward declarations

This is the inclusion order of headers that shall be used. Internal order shall be alphabetically sorted. If using QtCreator the hotkey (with lines to sort selected) is Alt+Shift+S. Note that each section shall have 1 newline at the end of it, regardless if there is an upcoming section.

1. Own class header if applicable
2. stdlibs + third party libs (e.g. Qt)
3. CSIM headers
4. Forward declarations (in header files)

Example of "MyClass.cpp":

    #include "MyClass.h"
    
    #include <QSet>
    #include <QVector>

    #include "bar.h"
    #include "baz.h"
    #include "foo.h

    MyClass::MyClass():
    ...