## AST.h
This header contains the definitions for all different type of AST node.

### AST base class
The base class is a pure virtual class.  The definition looks like this:
```cpp
class AST
{
public:
	virtual ~AST() = default;
	virtual ASTType getType() = 0;
};
```
All AST nodes inherit from this base.  Inheritance/polymorphism in C++ is implemented through pointers.  When passing AST nodes around the program, they are passed in the form of smart pointers.  The type of the AST is returned by the `getType()` method, removing the need for dynamic casts as were used earlier.

### Names and numbers
The most basic AST nodes are those representing names (identifiers for functions and variables) and numbers.  These have one extra member representing the name (string) or value of the number (double).

### Operator nodes
Nodes that hold expressions together such as operators or assignments have members that represent the operands of the expression.  For example, a binary node is represented thus:
```cpp
class BinaryOpAST : public AST {
	ASTType type = ASTType::BINARYOP;
	TokenType op;
	std::unique_ptr<AST> lhs, rhs;

public:
	BinaryOpAST(TokenType op, std::unique_ptr<AST> lhs, std::unique_ptr<AST> rhs)
		: op(op), lhs(std::move(lhs)), rhs(std::move(rhs)) {}
	virtual ASTType getType() { return type; };
};
```
Prefix and postfix operators can be represented with just one unary operator class.

The most complex of these nodes is the ternary operator.  This works in a similar way to an if/else statement and has three members, the condition and two possible routes of execution.