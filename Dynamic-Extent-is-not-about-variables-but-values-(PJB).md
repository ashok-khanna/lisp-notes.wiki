I am trying to add a declare within a progn within a macro but getting an erro
ec_ has joined (~ec@gateway/tor-sasl/ec)
lisp123
https://plaster.tymoon.eu/view/2625#2625
lisp123
Reason I am using progn within a macro is because I have multiple forms (please correct me if I'm wrong here), and then since some of these variables will be special, I am declaring them
lisp123
I can avoid the error by adding a " ' " in front of the declare, but I'm not sure if this is interfering with the declare expression
lotuseater
you should use LOCALLY there
lisp123
lotuseater: Thanks!
lotuseater
cause a declare is not intended for being a toplevel form
22:50 lisp123
I see, that lines up with the error message I was getting
lotuseater
I've used it sometimes to wrap a DEFCLASS in it with setting safety to 3 so the types given for slots really get checked.
lisp123
That's pretty nifty
lotuseater
in CLHS you can see a listing in what lexical scope of which symbols declare can be used
lisp123
I have a related question
lisp123
if i do (let ((x 0)) (declare (special x) (my-function x))
lisp123
does the x in my-function still refer to the x created in the LET?
lisp123
I'm trying to nest dynamic extent / indefinite scope variables
lotuseater
I don't know.
lotuseater
this dynamic-extent thingy is hairy
lisp123
seems to work
lotuseater
yes but how long?
lisp123
one sec
lotuseater
this was a rhetorical question
lisp123
https://plaster.tymoon.eu/view/2626#2626
tyson2 has left IRC (Quit: ERC (IRC client for Emacs 27.2))
tyson2 has joined (~user@bras-base-toroon0628w-grc-46-142-112-141-177.dsl.bell.ca)
pjb
lisp123: that depends.
pjb
is the x in your function declared special?
pjb
(defun my-function (y) (declare (special x)) (+ x y)) (let ((x 21)) (declare (special x)) (my-function x)) #| --> 42 |#
lisp123
pjb: yes, declared special
pjb
lisp123: you don't need to declare special the variables that are already special!
lisp123
I was able to get nested dynamic extent to work, but need to step through my code in detail as I feel I had to add an unnecessary let
pjb
defparameter makes a global special declaration of *x* This is why we use the stars around the x for *x* !
lisp123
I am shadowing global special variables, via let
lisp123
but the local variables in let I want to have dynamic extent as well
pjb
But you don't need a global variable just to use a special variable betwee two functions, as the variable x in my example.
pjb
lisp123: dynamic-extend has nothing to do wtih dynamic scope.
pjb
I mean, dynamic-extend is not about the variables, but about the values!
pjb
A lexical variable can be bound top a value that has dynamic-extend!
lisp123
https://plaster.tymoon.eu/view/2627#2627
lisp123
It's a work in progress
pjb
(let ((lexi (list 1 2 3))) (declare (dynamic-extend lexi))  (mapcar '1+ lexi)) #| --> (2 3 4) |#
pjb
lisp123: always read clhs when you use a new operator!
lisp123
But to give you the background - I am trying to write a wrapper function =defun that stores all the parameter values, results, etc. of the defined function in a global *flat-list*
pjb
clhs locally
pjb
don't use progn, use locally!
lisp123
However when those functions call themselves, I want to have some nesting done, so I need to shadow *counter*
lisp123
its in very bad shape, hopefully in a few days, I'll clean it up and it will make more sense
lisp123
pjb: thanks!
lisp123
so always use locally when having multiple forms in a defmacro?
lisp123
multiple lists*
lotuseater
pjb: what I said about 1h ago
lotuseater
lisp123: no.
pjb
No, never use it.
lotuseater
when you generate multiple toplevel forms then PROGN
pjb
Why is not *counter* a global variable?
pjb
The other can be declared in their LET.
lisp123
No, never use it. --> never use progn in a macro do you mean?
lisp123
Its a WIP, I have been manually defining *counter* as a global variable outside of it, but I'll add that in to the macro
pjb
No, locally is rarely useful, because you can put the declaration in the LET or some other form that accept declarations.
lotuseater
I'll stop talking.
lotuseater has left (ERC (IRC client for Emacs 27.2))
lisp123
I see, thanks
lisp123
I will share an example to illustrate what I'm doing, but never mind the code for now - it will take me a few days to fix up
lisp123
https://plaster.tymoon.eu/view/2628#2628
00:01 lisp123
(sorry my indenting is not working, so will need to C-M-\ on your end to see it properly)
lisp123
If you look at *flat-list* at the end, you can see its a list of all the function calls with their values and also reflecting the nesting
lisp123
My aim is to then parse this and create something similar to the STEP function where one can step through each of the results, but also backwards
lisp123
since we have a full history
lisp123
(and then add all the bells & whistles for pretty printing etc.)
aeth has left IRC (Ping timeout: 245 seconds)
pjb
lisp123: https://termbin.com/nbx5
aeth has joined (~aeth@user/aeth)
lisp123
pjb: Wow, great much cleaner. Will read through carefully
lisp123
Also I wanted to replace a & b with their values in the forms, it was on my list to figure out. Do you think this is a useful macro?
lisp123
Plan was to write to file or somehow transfer to the elisp side, and then build something similar to STEP to step through of these calls
lisp123
And it can work backwards & forwards nicely
pjb
you can add the arguments; https://termbin.com/2w4o
lisp123
Great! Is it possible to add their values into the body forms as well? e.g. (+ 3 10) vs. (+ a b)
pjb
of course whatever you want. it's just list processing.
lisp123
Great
lisp123
Thanks

```lisp
(defparameter *flat-list* nil)

(defparameter *counter* 0)

(defparameter *levels* "0")


(defmacro =defun (name parameters &body body)
  (let ((f (intern (concatenate 'string "=" (symbol-name name)))))
    `(progn
       (defmacro ,name ,parameters
         `(progn
	        (incf *counter*)
	        (let ((*levels*  (format nil "~A.~A" *levels* *counter*))
		          (*counter* 0))
	          (let ((result (,',f *counter* *levels* ,,@parameters)))
		        (push (cons *levels* (list (list ',',f ',',parameters ',',body result))) *flat-list*)
		        result))))
       (defun ,f (*counter* *levels* ,@parameters)
         ,@body)
       ',name)))


(=defun sum (a b) (+ a b))

(progn (sum 1 2) (sum 3 (sum 4 6)))

*flat-list*
--> (("0.2" (=sum (a b) ((+ a b)) 13))
     ("0.2.1" (=sum (a b) ((+ a b)) 10))
     ("0.1" (=sum (a b) ((+ a b)) 3)))
```

```lisp
(defparameter *flat-list* nil)

(defparameter *counter* 0)

(defparameter *levels* "0")


(defmacro =defun (name parameters &body body)
  (let ((f (intern (concatenate 'string "=" (symbol-name name)))))
    `(progn
       (defmacro ,name ,parameters
         `(progn
	        (incf *counter*)
	        (let ((*levels*  (format nil "~A.~A" *levels* *counter*))
		          (*counter* 0))
	          (let ((result (,',f *counter* *levels* ,,@parameters)))
		        (push (cons *levels* (list (list ',',f ',',parameters ',',body (list ,,@parameters) '-> result))) *flat-list*)
		        result))))
       (defun ,f (*counter* *levels* ,@parameters)
         ,@body)
       ',name)))


(=defun sum (a b) (+ a b))

(progn (setf *flat-list* nil)
       (sum 1 2)
       (sum 3 (sum 4 6)))
13
*flat-list*
(("0.6" (=sum (a b) ((+ a b)) (3 10) -> 13))
 ("0.6.2" (=sum (a b) ((+ a b)) (4 6) -> 10))
 ("0.6.1" (=sum (a b) ((+ a b)) (4 6) -> 10))
 ("0.5" (=sum (a b) ((+ a b)) (1 2) -> 3)))
```