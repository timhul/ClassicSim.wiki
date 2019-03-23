# C++ Code Style

This is a page detailing C++ code style that shall be used in this project.

## mixedCase() vs underscore_case() function names

TL:DR:

* mixedCase() shall be uniquely used for interface functions between QML and C++, *never* between C++ objects or internally.
* underscore_case() shall be uniquely used between C++ objects or internally, *never* between C++ and QML.

Long version:

You may have come across a strange mix of mixedCase() and python-like underscore_case() function names (see GUI/GUIControl.h). Why is there a mix?

The reasons are simple: At the start of the project my professional background had been python for a few years (in python function names should contain underscores), where C++ was only tangentially relevant, and therefore practically unused since university. The project was eventually converted from a regular console application to a QML application. QML *requires* mixedCase for properties and invokable C++ functions. Everything was therefore first converted to mixedCase, but it was difficult to distinguish the C++ to QML interface from the regular C++ to C++ object interface, so most of those changes were reverted and the naming policy in the TL;DR was adopted instead.

Note that only GUIControl and the C++ implementations of QAbstractListModel should ever interface with the GUI so the inconsistency in function names is limited to these two.

## Header inclusion order and forward declarations

The following paragraph details the inclusion order of headers that shall be used. Internal order shall be alphabetically sorted. If using QtCreator the hotkey is Alt + Shift + S (lines to sort must be selected first). Note that each section shall have 1 newline at the end of it, regardless if there is an upcoming section.

1. Own class header for .cpp files, base class for .h files if applicable
2. stdlibs + third party libs (e.g. Qt)
3. CSIM headers
4. Forward declarations (in header files)

Example "MyClass.h":

    ... (include guard)
    #include "Base.h"

    #include <QVector>

    #include "BarEnum.h"

    class Foo;

    class MyClass(Base) {
    public:
        void set_bar(BarEnum);

    private:
        QVector<int> vec;
        Foo* foo;
        BarEnum bar;
    };

Example "MyClass.cpp" (unrelated to the previous example):

    #include "MyClass.h"
    
    #include <QSet>
    #include <QVector>

    #include "bar.h"
    #include "baz.h"
    #include "foo.h"

    MyClass::MyClass():
    ...

## Class members

The rules in [General variable names](#general-variable-names) apply to class member names.

`this` shall be used over prefixes/suffixes like `m_<variable>`, `_<variable`, `<variable>_` or other such variations. Duplicate names for arguments and members is OK; use `this` to ambiguate between the two when necessary. The exception to this rule is if `this` is not sufficient to resolve the difference (constructor initialization using arguments of types that would require a deep copy).

Example "MyClass.h":

    ...
    class MyClass {
    public:   
        void set_foo(unsigned foo);

    private:
        unsigned foo;
    };

Example usage of `this` in "MyClass.cpp":

    void MyClass::set_foo(unsigned foo) {
        this->foo = foo;
    }

## General variable names

Variable names shall be lower-case and use underscore as separator. Prefer clarity over initialisms/dropping vowels, e.g. `hdr_f` is "bad", `header_file` is "good".

## Function arguments

Function arguments shall use empty parenthesis if the function has no arguments, e.g. `void foo(void)` is "bad", `void foo()` is "good".
