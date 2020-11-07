# Java parser

There are some projects for converting java source code to AST.

## 1. [JavaParser](https://github.com/javaparser/javaparser)

Pluses:
* Community
* Documentation
* Introduction book
* Under develop
* Easy to use

## 2. [Eclipse JDT](https://github.com/eclipse/eclipse.jdt.core)

Pluses:
* Wiki
* Under develop

## 3. [effectivejava](https://github.com/ftomassetti/effectivejava)

Pluses:
* CLI

Minuses:
* Stopped in develop

## 4. [spoon](https://github.com/INRIA/spoon)

Pluses:
* Community
* Documentation
* CLI

Minuses:
* Uses Maven

***

As we see, JavaParser is better than everything else. So let me show a quick introduction for JavaParser.

The easiest way to get a first result is to create a Gradle project. 

1. Add the following line to build.gradle
`compile group: 'com.github.javaparser', name: 'javaparser-symbol-solver-core', version: '3.13.3'`

2. Create file `SomeClass.java` in src/main/java directory with the following code
```
public class SomeClass {
    private SomeClass(int a) {
        System.out.println("Oh, hello!");
    }
    public SomeClass() {}
    public void A(String X) {}
    private String B(int Y) { return ""; }
    protected SomeClass C() { return new SomeClass(); }
} 
```

3. To be continued