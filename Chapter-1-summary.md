# Basics
A **statement** is a type of instruction that causes the program to perform some action. Statements are often terminated by a semicolon.

A **function** is a collection of statements that execute sequentially. Every C++ program must include a special function named main. When you run your program, execution starts at the top of the main function.

In programming, the name of a function (or object, type, template, etc…) is called its **identifier**.

The rules that govern how elements of the C++ language are constructed is called syntax. A syntax error occurs when you violate the grammatical rules of the language.

# Comments
**Comments** allow the programmer to leave notes in the code. C++ supports two types of comments. Line comments start with a // and run to the end of the line. Block comments start with a /* and go to the paired */ symbol. Don’t nest block comments.

# Variables
**Data** is any information that can be moved, processed, or stored by a computer. A single piece of data is called a value. Common examples of values include letters (e.g. a), numbers (e.g. 5), and text (e.g. Hello).

A **variable** is a named piece of memory that we can use to store values. In order to create a variable, we use a statement called a definition statement. When the program is run, each defined variable is instantiated, which means it is assigned a memory address.

Initialization                  Type	        Example	Note
Default-initialization	        int x;	        In most cases, leaves variable with indeterminate value
Copy-initialization	        int x = 5;	
Direct-initialization	        int x ( 5 );	
Direct-list-initialization	int x { 5 };	Narrowing conversions disallowed
Copy-list-initialization	int x = { 5 };	Narrowing conversions disallowed
Value-initialization	        int x {};	Usually performs zero-initialization
