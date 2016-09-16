Do-it provides these built-in procedures (primitives):

## Numbers

* `(< x y)` &ndash; test if `x` is less than `y`.
* `(= x y)` &ndash; test if `x` is equal to `y`.
* `(> x y)` &ndash; test if `x` is more than `y`.
* `(+ x y)` &ndash; add `x` and `y`.
* `(- x y)` &ndash; subtract `y` from `x`.
* `(* x y)` &ndash; multiply `x` and `y`.
* `(/ x y)` &ndash; divide `x` by `y`.

## Characters (bytes)

* `(char=? char1 char2)` &ndash; return if two bytes `char1` and `char2` are equal.

## Booleans

* `(not obj)` &ndash; return `#t` if obj is false and `#f` otherwise.

## Pointers

* `(ref ptr)` &ndash; return the value stored at the address `ptr`.
* `(set* ptr obj)` &ndash; set the value stored at the address `ptr` to `obj`.

## Input and output

* `(display string)` &ndash; print the string `string` to standard output.
* `(display-line string)` &ndash; print the string `string` to standard output followed by a newline.
* `(newline)` &ndash; print a newline to standard output.

In addition to the primitives provided by do-it, you can call any C procedure from do-it (without any header files!), as long as the procedure's name is all lower case. If it isn't, you can still write a "wrapper" procedure in C. (C++ procedures must be declared as `extern "C"` to prevent name mangling.) Replace any underscores with hyphens.