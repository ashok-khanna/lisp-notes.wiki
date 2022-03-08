CodeBitCookie[m]: packages and files are independent.
pjb
CodeBitCookie[m]: you can have code that is read in the same package stored in different files. You just put a (in-package "YOUR-PACKAGE") at the beginning of each file.
pjb
CodeBitCookie[m]: you can also have code read in different packages stored in a single file. You just put in-package forms in the middle of the file.
pjb
CodeBitCookie[m]: spreading code over files would be motivated on physical or tooling constraints, or also, for ease of dependency specification (asdf systems define dependencies between _files_ to be compiled and loaded).
pjb
CodeBitCookie[m]: so for example, you could want to put all defpackage forms in a single file, since it would have to be compiled and loaded before the other files (that contain in-package forms) can be loaded.
pjb
CodeBitCookie[m]: similarly, you could want to put your macros and the functions they use in a separate file, that would have to be compiled and loaded before you can compile the files that use those macros.
pjb
(there are ways to put everything is a single file still, using EVAL-WHEN forms (or implicit EVAL-WHEN forms such as in the IN-PACKAGE macro)).
pjb
Now, concerning packages. 1- they are namespaces.  You can use packages to define separate namespaces, in which you can have homonym symbols that are different.  For example, you can have a VEHICULE package in which the symbol CAR doesn't denote a slot in a cons cell, but a kind of vehicule.
pjb
2- they can be used to represent software "components", with a defined (small) API and an implementation.  The API of the component is represented by the export list of the package, and the implementation by the code read in the package.  The dependencies between package (use lists or imports) can represent the dependencies between the components.
pjb
So if you have to export too much from a package, it may be a sign that you are not defining your components properly. Components must be cohesive and have a small API (small export list).

Sometimes the export list can be long, but conceptually simple. Eg. you may have large enumerations, but conceptually, it's a single thing that is exported.
pjb
In CL, enumerations can often be represented using keywords.  But you may still want to use specific symbols to avoid collisions between homonyms.

Now, beach advocates for avoiding :use or use-package, and instead, use short package names, and use qualified symbols to refer symbols from another package: foo:bar ;  one problem I see with this way of doing, is that there's no declaration of the dependency between the current package and the package FOO: you have to scan the whole sources to detect those dependencies.  If you use a package in a defpackage form, then you only have to
pjb
scan the defpackage forms to see the dependencies between the package. 