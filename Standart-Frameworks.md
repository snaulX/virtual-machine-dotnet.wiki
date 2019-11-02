# Standart Framework v 1.0.0
**Standart** - is framework where:
* _Add base expressions_
* _Add base classes_
# Classes
## void
**void** - is _the first class and parent of any classes in WoL Virtual_ - STRUCT - PUBLIC  
Parents ierarchy: _void_
### Constants
1. **null** - `<null:void>` - just nothing - `set : &@a, <null:void> ;`
## byte
**byte** - is _the structure for numbers until 256_ - STRUCT - PUBLIC  
Parents ierarchy: _void -> byte_
# Expressions
1. **PlusExpression** - `plus` - add two numbers - `print : (plus : <1:byte>, <2:byte>);`
2. **LoadsExpression** - `_loads` - load framework - `_loads : <wolSystem:string> ;`
3. **IfElseExpression** - `ifelse` - linearly finds the correct condition and if the condition is true, then the block run fulfills, otherwise the last block fulfills (if blocks > 1) - `ifelse : @cond, %if_block, %else_block ;`
4. **WhileExpression** - `while` - run the block while condition is true - `while : @cond, %loop_block ;`
