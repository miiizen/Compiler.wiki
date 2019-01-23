### visitor.h

This header contains the definition for a generic AST visitor.  The [visitor pattern](https://en.wikipedia.org/wiki/Visitor_pattern) separates the data structure from the algorithm operating on it.  
The visitor pattern will act as an interface in order to create other classes which perform different actions on the AST.  For example, something to draw and visualize the AST, an interpreter or a machine code generator.

#### Visitor algorithm
The visitor pattern abstracts the logic away from the data structure.  This makes it easier to add more AST nodes in the future without having to make huge amounts of changes to supporting code.  The visitor interface exposes several `visit` nodes overridden for different argument types.  The arguments are the AST node types.  
```cpp
class Visitor {
public:
	virtual void visit(unique_ptr<BlockAST> node) = 0;
	virtual void visit(unique_ptr<NumberAST> node) = 0;
	...
};
```

Each AST node has an `accept` method.  This is a hook in for the visitor class and calls back to `Visitor::visit()` passing the AST node.
```cpp
// Visitor hook
virtual void accept(Visitor &v) { v.visit(unique_ptr<NumberAST>(this)); };
```
The visitor should be used to implement classes that will perform different passes on the tree.  For example, one might check types, another will create a symbol table for all the variables, another to check for dead code.  These will all need different traversal methods. eg postorder.  This ensures the deepest nodes will be visited first.
```
def visit(node):
  lhs = visit(node->left)
  rhs = visit(node->right)
  <<actions to complete postorder>>
```