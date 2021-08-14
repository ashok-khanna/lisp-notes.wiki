In general, it is good to be as consistent with the style used by the built-in functions and macros of the language. In Common Lisp's terms, this means generally following a "Lisp 2.0" style where variables and functions can share the same name. Thus, one will likely do something like the following:

```lisp
(let ((list (list 1 2 3))
      ...)
   ...)
```

where `list` refers both to a variable and the function `list` that generates a list. Thus, mostly we should use the same name (a noun) for both variables and lists:

```lisp
(let ((output-map (output-map ...))
      ...)
  ...)
```

One of the exceptions to this is creation of CLOS objects. Here, we use `make-instance` to create new objects, thus introducing `make` as a viable word in our naming conventions. Ideally we would have liked to follow the above naming convention, but this clashes with another naming condition - to name our slot accessor functions as 'class-name-slot-name', such as in the below:

```lisp
(defclass person ()
  ((height :accessor person-height
           :initarg :height)
   (weight :accessor person-weight
           :initarg :weight)))
```

Now say we created a wrapper function to create objects of class person:

```lisp
(defun person (input-a input-b)
  (make-instance 'person
                 :height (person-height input-a)
                 :weight (person-weight input-b)))

(defun person-height (input-a)
  ...)

(defun person-weight (input-b)
  ...)
```
We would have an issue because the symbols `person-height` and `person-weight` are being used for two purposes (accessor and a helper function to help calculate heights and weights). One way around this is to use `height` and `weight` instead:

```lisp
(defun person (input-a input-b)
  (make-instance 'person
                 :height (height input-a)
                 :weight (weight input-b)))

(defun height (input-a)
  ...)

(defun weight (input-b)
  ...)
```

This would work generally. The issue however is what if we defined another class that also has a height and/or weight object? Then in many instances we cannot reuse the functions `height` and `weight` and need to distinguish between these functions for one class and one for another class.

One may think of going down the generic function route. However, this will only work if we can distinguish on inputs to these functions by type. And since in many cases we are likely to pass in lists or symbols or other relatively general types, this is unlikely to work in a reasonable amount of cases. We want our solution to work everywhere to minimise inconsistencies.

To overcome this, the below appears to be the best way.

```lisp
(defun person (input-a input-b)
  (make-instance 'person
                 :height (make-person-height input-a)
                 :weight (make-person-weight input-b)))

(defun make-person-height (input-a)
  ...)

(defun make-person-weight (input-b)
  ...)
```

The rationale here is the accessor function is generally more important and what the external programs are to call to - thus it should get the primetime `person-height` and `person-weight` functions, being consistent with the naming convention at the start of this guide. The functions to calculate these attributes, we append with `make-` which is somewhat similar to presence of make in `make-instance`, so it also seems somewhat natural from that perspective.

Finally note that we have kept the `person-` in our forms, to avoid clashing with other classes. An alternative would be to define each class within its own package and refer to it by something like `person:height` (where person is now also a package). In fact `package-name:...` and `package-name-...` are just two ways to avoid name clashes. Elisp does the latter, and in the case of classes, as there is a general convention to prepend the class name to the accessor functions, we continue this approach in our `make-person-height` and `make-person-weight` examples. Of course we can store classes in their own packages, but we will try and stick to this naming convention. Which may be a little overboard, as we would be doing `person:person-name` vs. `person:name`, but this is keeping consistent with a general convention around CLOS naming.

Finally, when working with packages, it is annoying having to export symbols to make them easily accessible (and that too would cause name clashes if two exported symbols from different packages had the same name), so I think the above approach is the best way. I'm generally moving towards putting most things into own package and not single file single package approaches. However, I haven't finalised my view on that.

Also note that using make- helps distinguish between the accessor functions, which for CLOS, magically access the elements vs. _making_ the elements.