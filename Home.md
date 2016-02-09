# MicroJava specs

A MicroJava program consists of a single program file with static fields and static methods. There are no external classes but only inner classes that can be used as data types.

The main method of a MicroJava program is always called main(). When a MicroJava program is called this method is executed.

* There are
	-	Constants of type int (e.g. 3) and char (e.g. 'x') but no string constants.
	-	Variables: all variables of the program are static.
	-	Primitive types: int, char (Ascii)
	-	Reference types: onedimensional arrays like in Java as wellas classes with fields 
		but without methods.
	-	Static methods in the main class.

* There is no garbage collector (allocated objects are only deallocated when the program ends).

* Predeclared procedures are ord, chr, len.
