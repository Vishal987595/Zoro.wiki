## Functions in Zoro
By default, any function declared is recursive.

### Function declaration and call
Function declaration syntax is:
```
fun <funcname> of <params> is 
    <funcbody>
    returns variable;
endfun;

var <variable> <- <funcname> of <arguments>;
```
If there is no return no need to store the return to the variable.

Example:
[images/functions.png]

### Recursive and multiple returns function
Our function implementation could handle inbetween return statement in the function body.

Example:
[images/func_recursive_multireturn.png]