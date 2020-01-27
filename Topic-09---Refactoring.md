https://medium.com/the-renaissance-developer/concepts-of-functional-programming-in-javascript-6bc84220d2aa
https://dev.to/healeycodes/refactoring-javascript-for-performance-and-readability-with-examples-1hec

### PURE functions
* Here is a very strict definition of purity:
* It returns the same result if given the same arguments (it is also referred as deterministic)
* It does not cause any observable side effects

***

* It returns the same result if given the same arguments
### Reading Files
If our function reads external files, it’s not a pure function — the file’s contents can change.
### Random number generation
Any function that relies on a random number generator cannot be pure.
### It does not cause any observable side effects
Examples of observable side effects include modifying a global object or a parameter passed by reference.