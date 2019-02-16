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

### For loops
An identifier, start value, end value and optional step are needed
```
FOR i = 1, i < n, 1 IN
    ...
ENDFOR