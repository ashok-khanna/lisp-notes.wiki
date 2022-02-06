You have joined the channel
lisp123 has joined (~lisp123@5.30.23.247)
Topic: Common Lisp questions answered here! (Lisp-Koans #u"https://github.com/google/lisp-koans") (CL-on-Exercism #u"https://exercism.io/tracks/common-lisp") (Online-Tutorial #u"http://cliki.net/Online+Tutorial") (Books #u"http://cliki.net/Lisp+Books")
phoe set the topic at: 21 May 2021 at 6:00 pm
Mode: +nt
Created at: 19 May 2021 at 8:00 pm
lisp123
Practical Common Lisp on Lambda List Keywords: they must be declared in the order I've discussed them: first the names of the required parameters, then the optional parameters, then the rest parameter, and finally the keyword parameters.
lisp123
Is this actually true?
Bike
sure is.
lisp123
Interesting
lisp123
(defun test (&key a &rest b) (print a) (print b)) & then (test :a 3 4 5 6) gave an error on 'unpaired keyword'
Bike
clhs 3.4.4 lists the grammar for ordinary lambda lists
lisp123
I see, I didn't know it was in order (http://www.lispworks.com/documentation/lw60/CLHS/Body/03_da.htm)
lisp123
So [ ... ] is always in order right when reading these syntax descriptions?
Bike
it's in a slightly modified BNF. [whatever] means optional.
Bike
the required order is just the order of the clauses.
lisp123
Is there a particular reason why order is enforced?
Bike
the semantics don't make sense in any other order.
lisp123
Why is that?
Bike
like, what would having &rest before &optional mean?
lisp123
Thing is &rest collects all the items with keywords
Bike
What?
lisp123
So I thought the order in defining the (ordinary) lambda list in the function definition wouldn't matter
lisp123
but when calling it, it is more important
Bike
I don't understand what you mean by "collects all the items with keywords".
lisp123
PCL:  If both &rest and &key appear in a parameter list, then both things happen--all the remaining values, which include the keywords themselves, are gathered into a list that's bound to the &rest parameter, and the appropriate values are also bound to the &key parameters.
Bike
well, yes, but you can do &rest without also having &key.
Bike
&rest just gives you a list of all parameters subsequent to the required and optional ones.
lisp123
I see
Bike
i suppose you could imagine allowing &rest and &key to be reordered while not changing the meaning, but what would be the point? makes code potentially a little harder to read for no obvious reason.
lisp123
Yeah no point, was just curious because I was writing a parser for ordinary lambda lists
lisp123
And I was going to store the order in which the lambda-list keywords appeared, but now don't have to
tyson2 has left IRC (Read error: Connection reset by peer)
lisp123
One more question, is &key &rest &optional - symbols?
lisp123
(find-package (symbol-name &key)) &  (find-package '&key) both returned nil
lisp123
ignore me!
lisp123
I wish there was recall in IRC!!
lisp123
https://plaster.tymoon.eu/view/2924#2924
lisp123
Is there a way to get this to work?
lisp123
I want to push to the variable stored in CURRENT-PARAMETER-TYPE, not to CURRENT-PARAMETER-TYPE itself
lisp123
I get a bit closer with (symbol-value current-parameter-type)
lisp123
But it then seems to refer to a global variable and not the local version
lisp123
https://plaster.tymoon.eu/view/2925#2925
lisp123
Works
lisp123
But does anybody have a better way?
Bike
why do you want to make all of these special variables, exactly?
lisp123
(not so much on parsing the lambda list, but on storing pointers to local variables)
lisp123
I added that hack to get symbol-value to work
Bike
oh, i see what you're doing now. i can't recommend writing your code like this. i'd do something like (case current-parameter-type ((required-parameters) (push item required-parameters)) ...)
Bike
or you could have a list or array structure or something instead of variables
lisp123
Yeah, that's how I usually did it. Just tried something new
lisp123
or you could have a list or array structure or something instead of variables -> thanks
lisp123
that sounds like a better way
lisp123
(when trying to avoid the case)
ec has left IRC (Ping timeout: 276 seconds)
derelict has left IRC (Quit: bye)
derelict has joined (derelict@user/derelict)
lisp123
(defun inner (&rest a) (print a)) -> (inner 1) -> (1)
lisp123
(defun outer (&rest a) (inner a)) -> (outer 1) -> ((1))
lisp123
How to write outer so that it prints (1)?
lisp123
(defun outer (&rest a) (apply #'inner a))
lisp123
Now I hope it works with keyword & optional arguments...watch this space
mfiano
Use #'apply
mfiano
Oh sorry you answered your own question.
lisp123
mfiano: Thanks
lisp123
From Stack Overflow: By mixing &rest parameters and keyword parameters in the same parameter list, you won't be able to enter any rest parameters that don't match your keyword parameter which is why you enter into a breakloop here.
lisp123
Does that mean, in the absence of &allow-other-keys, there is no point to mixing &rest and &key unless one wants to collect all the arguments into a list?
lisp123
Seems like you can't have any more variables apart from those defined by keywords, but just want to confirm as I wasn't sure from reading this
bremner
well, not sure what you mean, but &aux variables are a thing
lisp123
bremner: Yeah, thats a whole another level of complexity :O
lisp123
CLHS: It is permitted to specify both &rest and &key. In this case the remaining arguments are used for both purposes; that is, all remaining arguments are made into a list for the rest parameter, and are also processed for the &key parameters. If &key is specified, there must remain an even number of arguments; see Section 3.5.1.6 (Odd Number of Keyword Arguments).
lisp123
This suggests that once I have &key, I must enter any parameters after required & optional in pairs?
bremner
it suggest to me you should avoid having both &rest and &key :P
lisp123
:)
mfiano
bremner: That is bad advice. It is a very common idiom
bremner
yeah, I know, but that documentation...
bremner
I mean, I guess I don't know what is common, but I use it
bremner
afair, it just works
bremner
the docs sound (to me) like keyword parameters end up in the &rest list
bremner
but I think that's wrong
lisp123
bremner: they do
bremner
blergh
lisp123
(defun test (&rest a &key b) (list a b))
lisp123
(test :b 2) -> ((:B 2 ) 2)
lisp123
(test 'a :b 2) -> error
lisp123
(test :b 2 'a) -> error
22:01 lisp123
https://stackoverflow.com/questions/55130957/lambda-list-error-with-rest-and-key-arguments-in-common-lisp/55131982 was the most useful source
bremner
huh. TIL. Or maybe I knew and forgot.
lisp123
probably the latter
lisp123
:)
22:03 bremner
and is there some standard function or macro to postprocess the &rest list and get rid of the keywords?
bremner
because hand parsing argument lists, not for me.
22:03 lisp123
just don't use &key?
lisp123
i think you may be after &optional
lisp123
the reason for &key is to allow for out of order arguments
bremner
no, I prefer &key to &optional
bremner
but whatever, it is what it is.
lisp123
I guess you can write something very easily, a quick funciton that takes the second argument of the list in &rest
lisp123
But from what I can see &rest and &key are combined to allow for &allow-other-keys in generic functions
lisp123
haven't see any another meaningful use cases
waleee has joined (~waleee@2001:9b0:21d:fc00:398f:b003:b90d:acf4)
lisp123
(although I guess it could be useful at times to analyse what was passed in, but then again there is supplied-argument-p for that too)