## Parser
This is quite complex, the real meat of the compiler.  The approach I have taken is known as [Pratt](https://tdop.github.io/) parsing or 'Top down operator precedence' parsing.  It appears to be the most flexible option for parsing expressions out there, despite the implementation becoming quite complex quite quickly.
Pratt's original paper is meant for functional languages in which everything is a nestable expression.  Small changes must be made for this algorithm to include statements found in most languages.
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

### Main parser class

#### Registering grammar
The parser class contains 4 methods for registering parts of the expression syntax.  `prefix` and `infixLeft/Right` call into `registerPrefixTok()` and `registerInfixTok()`.  These are used to insert a token type and shared pointer referring to a parser class into the map of prefix or infix operators. The map is used to check if an operator exists within the language and return its parser and precedence.
This method allows me to be flexible with the grammars I define.  Once the system is set up, it is very easy to add more operators and expression syntaxes to the parser.

#### Parser::parseExpression()
This method is responsible for advancing the token stream and dealing with the next token it finds.  The first token read is assumed to be a prefix, (numbers and identifiers are dealt with as prefixes).  If the prefix can't be found in the prefix map and error is returned.
Once the prefix has been parsed, we try to parse the next token as an infix operator.  We peek at the precedence of the next token and if this is greater than the current precedence, (and the token is an infix operator) we parse the next token.  This means that the compiler will parse an expression such as `1 + 2 * 3` correctly as `1 + (2 * 3)` instead of `(1 + 2) * 3`.