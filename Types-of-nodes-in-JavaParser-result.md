Each node has one of the next types:

* ### Compilation Unit
Root node. It has package declaration node and node with array of type nodes.

* ### Package declaration
Package. It has name node.

* ### Name
Identifier of something. It has string field.

* ### Type
Any types including primitive types, functions and class or interface types.

* ### Body declaration
Any declaration that can appear between the { and } of a class, interface, or enum.

* ### Parameter
The parameters to a method or lambda. 

* ### Comment
Abstract class for all AST nodes that represent comments.

* ### CatchClause
The catch part of a try-catch-finally.

* ### Expression
A base class for all expressions.

* ### ImportDeclaration
Any import expression.

* ### MemberValuePair
A value for a member of an annotation.

* ### ModuleDeclaration
A Java 9 Jigsaw module declaration.

* ### ModuleStmt
A node that describes module.

* ### SimpleName
A name that consists of a single identifier.

* ### Statement
A base class for all statements.

* ### VariableDeclarator
The declaration of a variable.

