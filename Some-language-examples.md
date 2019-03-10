### Program structure
The program should be enclosed in `BEGIN..END`.  The top level should all be function definitions with a main function as an entry point.
```
BEGIN
    DEFINE average(x, y)
        (x + y) * 0.5
    ENDDEF

    DEFINE main()
        average(5, 8)
    ENDDEF
END
```

### Functions
Functions enclose reusable blocks of code.  They can take arguments (must be doubles) and return a value (also a double)
```
DEFINE average(x, y)
        (x + y) * 0.5
ENDDEF
```
The evaluation of the last expression is the return value of the function.

Functions can be defined as external.  This means that a definition exists elsewhere and will be linked later.
```
DEFINE EXT printd(x)
DEFINE EXT sin(x)
```
This allows the language to use functions from the c standard library and any user defined functions which may also be linked.

### If/else statements
```
IF 5 < 6 THEN
    ...
ELSE
    ...
ENDIF

IF 4==2 THEN
    ...
ENDIF
```

Using else-if is currently 'quirky' and needs fixing.  
```
IF a < b THEN
    ...
ELSE IF b < c THEN
    ...
ELSE IF c == d THEN
    ...
ENDIF
ENDIF
ENDIF
```

### For loops
An identifier, start value, end value and optional step are needed
```
FOR i = 1, i < n, 1 IN
    ...
ENDFOR