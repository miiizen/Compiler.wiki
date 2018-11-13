### visitor.h

This header contains the definition for a generic AST visitor.  The [visitor pattern](https://en.wikipedia.org/wiki/Visitor_pattern) separates the data structure from the algorithm operating on it.  
The visitor pattern will act as an interface in order to create other classes which perform different actions on the AST.  For example, something to draw and visualize the AST, an interpreter or a machine code generator.

#### Visitor algorithm
The visitor will traverse the tree in postorder.  This ensures the deepest nodes will be visited first.
```
def visit(node):
  lhs = visit(node->left)
  rhs = visit(node->right)
  <<actions to complete postorder>>
```