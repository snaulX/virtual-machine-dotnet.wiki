## Welcome to documentation for writing programs on WoL Virtual
We start from theory. When we run program in virtual machine - in vm creating context of thread: parse arguments of command line, load stack and add base classes and other more; and only then run code of your program. Virtual machine have one stack - mainstack.  
This stack have three dictionaries:
* Classes (their names and structures)
* Variables (their names and values to which they point)
* Functions (their names and structures)

Script is a list of expressions. **Expression - is a string who have keyword (of expression) and arguments (of expression). And this expression can be executed in accordance with this keyword.**  The script may also not have a keyword but a function.  
### How release classes
Classes need for declaring type of values and other more. Class can have:
* Constants (enum, struct)
* Fields (all without enum)
* Methods and static methods (all without enum)
* Constructors (default and struct but only private)
* Destructors
* Static fields