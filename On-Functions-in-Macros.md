lisp123_: Also, try using the backquote reader macro.
beach
lisp123_: Another possibility is to use LOOP with destructuring.
beach
lisp123_: [untested] (loop for (variable form) in bindings collect `(,variable (,variable ,form)))
lisp123_
beach: Thanks! Guess I have been struggling writing my first macros, hence the ridiculous fallback to (cons car cdr)
lisp123_
I wanted to do it without the extra make-bindforms function (I assume this is what you mean by using the backquote reader macro), but I got confused on how to do  it
22:45 beach
I meant `(,(car b) ,b) rather than (list (car b) b)
pjb
lisp123_: when you write functions to be used by macros, at macroexpansion time, you must ensute that those functions are known to the compiler at macroexpansion time.
beach
For code, the backquote macro makes it look more like the resulting code.
lisp123_
Ah I see, yes that I can understand
beach
Anyway, I'm off to spend time with my (admittedly small) family.
lisp123_
Enjoy :)
lisp123_
pjb: thanks
pjb
lisp123_: this can be done 2 ways: 1- put those functions in a separate file, compile it first, and load it before compiling the files that defines the macro (so that you don't get a warning about undefined funcitons), and compile and load that file containing the macro before the files that use the macro.
pjb
lisp123_: 2- wrap the function in an (eval-when (:compile-toplevel :load-toplevel :execute) …) form.
22:48 pjb
lisp123_:  the first solution is why you may have files named packages.lisp macfun.lisp macros.lisp my-program.lisp  so that you may compile and load them each in turn, since each is needed to load and compile the following.
lisp123_
pjb: Thanks, I will use the latter
pjb
it's simplier, but sometimes the macro is complex and needs a lot of functions (eg. it could be a whole compiler).
thrig
FLET them eat cake
lisp123_
And its not possible to simply put the function in the same file, but above?
pjb
No, because CL doesn't ask the compiler to load into itself the functions it compiles.
pjb
It only asks the compiler to know that there is such a function, and not issue warning about undefined functions.
pjb
To load the function into the compiler, you need to do it explicitely with a load before compile-file, or with eval-when.
lisp123_
pjb: Thanks!