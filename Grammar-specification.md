#### General grammatical elements:
- Strings with single quotes (') denote KEYWORDS

### STARTING RULES
file: [statements] ENDMARKER

### GENERAL STATEMENTS
statements: statement';' statements
block: simple_stmt ';' block

statement:
- simple_stmt
- if_stmt
- for_stmt
- while_stmt 
- function_def
- function_call

simple_stmt: 
- left_assignment 
- right_assignment
- return_stmt

### STATEMENTS
left_assignment:
> `NAME '<-' expression`

right_assignment:
> `NAME '->' expression`

return_stmt:
> `'returns' expression`

_**If statement**_\
if_stmt:
> `'if' condition 'then' block 'else' block`

_**While statement**_\
while_stmt:
> `'while' condition 'do' block 'endwhile'`

_**For statement**_\
for_stmt:
> `'for' var 'in' list 'do' block 'endfor'`

_**Function statement**_\
function_def:
> `'fun' funcname 'of' '(' parameters ')' 'is' block 'returns' expression 'endfun'`

function_call:
> `funcname 'of' '(' parameters ')'`

parameters:
> expression ','

expression: simple_stmt';'\
funcname: identifiers


