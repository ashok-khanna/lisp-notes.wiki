Typically two approaches to naming slot accessors:

- slot name
- class name - slot name (or more accurately protocol name - slot name)

Use the former where multiple classes have this as a slot (i.e. the slot is itself a distinct object) and use the latter when the slot makes no sense on its own and is a subcomponent. When in doubt, go with the former

With the former, you should create the class for the slot and then inherit it to make the above clear

Better to inherit a class then to set a slot to it as this way you dont need two levels of access to read the class (first to get the slot / class then to access its slots)



We should try to be as modular as possible, thus every class should be in general defined 