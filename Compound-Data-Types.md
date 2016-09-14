Do-it does not have any compound data types built in. But it isn't very hard to implement some yourself, using the C library procedure `malloc`, and the do-it primitives `ref` and `set*`.

Here is an example program, implementing pairs (aka cons cells):
```
(defvar word-size 4) ; how many bytes can fit into a register

;;; The pair constructor
(defproc cons (car cdr)
  (defvar pair (malloc (* word-size 2)))
  (set-car pair car)
  (set-cdr pair cdr)
  pair)

;;; Pair mutators
(defproc set-car (pair car) (set* pair car))
(defproc set-cdr (pair cdr) (set* (+ pair word-size) cdr))

;;; Pair selectors
(defproc car (pair) (ref pair))
(defproc cdr (pair) (ref (+ pair word-size)))
```
Pairs have two word-sized fields, so `cons` allocates 2 words (8 bytes on 32-bit systems). `Car` returns the first word and `cdr` returns the second and `set-car` replaces the first and `set-cdr` replaces the second.

Then pairs can be used:
```
(defvar x (cons 1 2))
(car x) ===> 1
(cdr x) ===> 2
(set-car x 42)
(set-cdr x 1337)
(car x) ===> 42
(cdr x) ===> 1337
(free x) ; free the memory used by the pair
```