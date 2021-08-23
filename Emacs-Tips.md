[From BPalmer] To help in debugging: tdoe is M-x toggle-debug-on-error RET, reproduce the problem, then <,paste> the backtrace (or study it yourself). Make sure you don't mess with inhibit-modifications-hooks, as well, or you'll potentially be triggering more after-change functions as you change the text in the buffer. Also, if you've introduced any asynchrony, the inhibition may be bypassed, and you'll be triggering yourself over and over.

[Dired Mode]
- C-x d directory (but can also do ~/foo/*.el to get all files of type)
- j jump to
- n p move up down
- d flag for deletion
- u unflag for deletion
- x delete
- f to visit files
- v to visit files in "view mode"
- C copy the file The argument new is the directory to copy into, or (if copying a single file) the new name. This is like the shell command cp.
- R rename the file Rename the specified files (dired-do-rename). If you rename a single file, the argument new is the new name of the file. If you rename several files, the argument new is the directory into which to move the files (this is like the shell command mv).
- T touch the file to change timestamp
- =compare files
- i insert contents of subdirectory into dired buffer
- g update contents of dired buffer
- s toggle between alphabetical and date time order
- + create directory
- m mark files
- u unmark files
- t toggle marks
* s - select all
D - delete file (marked not flagged vs. x which does for latter)
L - load emacs lisp file
Instead of flagging a file with ‘D’, you can mark the file with some other character (usually ‘*’). Most Dired commands to operate on files use the files marked with ‘*’. The only command that operates on flagged files is x, which deletes them.

