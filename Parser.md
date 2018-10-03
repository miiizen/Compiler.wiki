## Parser
This is quite complex, the real meat of the compiler.  The approach I have taken is known as [Pratt](https://tdop.github.io/) parsing or 'Top down operator precedence' parsing.  It appears to be the most flexible option for parsing expressions out there, despite the implementation becoming quite complex quite quickly
The implementation found in my parser is composed of several small chunks of parsing code represented as different classes.  These all inherit from two interfaces.

### IPrefixParser
This class is an interface for all prefix operators.  It just specifies that a parse method is required.
This class is a pure virtual class.  This means that all classes inheriting from it must implement the methods marked `virtual ... = 0`.
```cpp
class IPrefixParser {
public:
	virtual ~IPrefixParser() = default;

	virtual std::unique_ptr<AST> parse(Parser* parser, const Token& tok) = 0;
};
```
This method takes a parser class and token as arguments.  The parser class is used to recursively parse expressions.  Most implementations of this method just take the value of the token and return an AST node with the required information.
Some (like the prefix operator parser) must create an additional AST node for the operand.  This is done by making another call to `parser->parseExpression()` which will return the next node.

### IInfixParser
This class is an interface for infix expression operators.  It has the same virtual methods as above, plus another called `getPrec()`.  This allows the field opPrec to be accessed by helper methods.
```cpp
class IInfixParser {
public:
	virtual ~IInfixParser() = default;

	virtual std::unique_ptr<AST> parse(Parser* parser, std::unique_ptr<AST> left, const Token& tok) = 0;
	// Virtual method to return children's data
	virtual Precedence getPrec() = 0;

};
```
Most of the parser methods for infix operators have a call back into `parser->parseExpression` to get the next AST node.  In addition, they pass in the precedence of the current operator in order to decide how tightly to bind the following parts of the expression.