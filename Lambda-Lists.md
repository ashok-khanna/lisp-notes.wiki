Would it be fair to say, any non trivial function API meant for external use should use keyword parameters exclusively to aide in documenting the arguments to a function call, within the call, and to future proof the interface (allowing for the addition of new keyword parameters in the future), and then leave it to the programmer to write their own convenience functions to then avoid having to keep writing keyword parameters in their call?
ck_
I wouldn't agree to that in these general terms, but it doesn't sound like a bad idea for an interface with many or varying arguments
pjb
lisp123: indeed, it may be a good style to use only mandatory and &key parameters for API functions.
pve has joined (~pve@188-67-196-180.bb.dnainternet.fi)
lisp123
pjb & ck_: Thanks. I will add that to my personal style guide
13:06 beach
lisp123: Your functions could not be generic then.
beach
lisp123: Also, terminology issue, in a function call, we pass "arguments", not "parameters".
lisp123
beach: Thanks. By "keyword paramters in their call" I was referring to the :something-something part vs. for example the "3" in ':something-something 3'. Is there a term for that (keyword option? keyword argument?)
Colleen has left IRC (Quit: Colleen)
Colleen has joined (~fermion@supersolid.equilibrium.tymoon.eu)
beach
I would just call it a "keyword" or perhaps an "argument keyword".
lisp123
beach: Sorry, what would you mean by functions could not be generic then?
lisp123
Got it, thanks
beach
Generic functions need required parameters for methods to specialize to.  If you have no required parameters, generic functions are pointless, and you deprive yourself of all the conveniences of generic functions.