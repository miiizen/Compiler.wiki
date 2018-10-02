### Token.h
This header contains declarations for the base token class and also an enum defining the different token types

## Token types
Definition can be seen below.  The token types encompass all input tokens accepted.  This is used throughout the compiler.

```cpp
enum TokenType {
	// Operators
	PLUS, MINUS, STAR, SLASH, HAT,
	EQ, LESS, GREATER, LEQ, GREQ,
	AND, OR, NOT,
	ASSIGN, CONDITIONAL,
	
  // Other
	LEFTPAREN, RIGHTPAREN,
	NUMBER, STRING, IDENTIFIER, BOOL,
	IF, ENDIF, ELSE,
	NEWLINE, END
};
```

## Token class
This class represents a token.  This represents the most basic chunk of a program.

**Constructor**
This takes a token type and value as parameters.  The value field will hold the value of strings, identifiers and numbers.

**getType() const**
This method returns the type of token represented.  It is marked as `const` because it is a getter method and does not change the logical state of the class.

**getValue() const**
This method returns the value of the token represented.  This could be a string, number, identifier or, for most punctuation tokens, just a string representation of the operator/punctuation

**operator<< overload**
This is overloaded to pretty print the token with cout.  The format is `Token(type, value)`

**operator== overload**
This is overloaded to test equality between tokens.  This was necessary for testing, but is useful elsewhere.  This will test if token types AND values are equal.