Do-it provides these built-in procedures (primitives):

## Numbers

* `(+ x y)` add `x` and `y`.
* `(- x y)` subtract `y` from `x`.
* `(* x y)` multiply `x` and `y`.
* `(/ x y)` divide `x` by `y`.
* `(< x y)` test if `x` is less than `y`.
* `(= x y)` test if `x` is equal to `y`.
* `(> x y)` test if `x` is more than `y`.
* `(<= x y)` test if `x` is less than or equal to `y`.
* `(>= x y)` test if `x` is more than or equal to `y`.

## Characters (bytes)

* `(char=? char1 char2)` return if two bytes `char1` and `char2` are equal.

## Booleans

* `(not obj)` return `#t` if obj is false and `#f` otherwise.

## Pointers

* `(peek ptr)` return the value stored at the address `ptr`.
* `(poke ptr obj)` set the value stored at the address `ptr` to `obj`.

## Input and output

* `(display string)` print the string `string` to standard output.
* `(display-line string)` print the string `string` to standard output followed by a newline.
* `(newline)` print a newline to standard output.

In addition to the primitives provided by do-it, you can call any C procedure from do-it (without any header files!), as long as the procedure's name is all lower case. If it isn't, you can still write a "wrapper" procedure in C. (C++ procedures must be declared as `extern "C"` to prevent name mangling.) Replace any underscores with hyphens.