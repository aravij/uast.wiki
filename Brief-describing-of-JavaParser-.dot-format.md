This document will briefly describe result graph of parsing by JavaParser library.

Let's analyze the graph of the following code

```java
package parser;

import java.io.*;

public class SomeClass {
    private SomeClass(int a) {
        System.out.println("Oh, hello!");
    }
    public SomeClass() {
        System.out.println("I'm here!");
    }
    public void A(String X, double Z) {
        int b = (int) Math.max(Z, 2.0);
        C1 c = new C1();
        c.c1 = b;
    }
    private String B(int Y) { return ""; }
    protected SomeClass C() { return new SomeClass(); }
    private class YetAnotherClass {}
    public class C1 {
        int c1;
    }
    private class C2{}
}
```

# You can find an output [**here**](https://yadi.sk/i/fc2Q0bbupHLUZg)

The root of the tree is compilation unit. It has 3 children: packageDeclaration, array of ImportDeclarations and array of ClassOrInterfaceDeclaration. 

The main code is in ClassOrInterfaceDeclaration and it has 4 children: isInterface field, it's name, modifiers of a class and members node that stores everything that is in braces.

