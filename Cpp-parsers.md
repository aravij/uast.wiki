## [Cppast project](https://github.com/foonathan/cppast)

[Story of cppast](https://foonathan.net/2017/04/cppast/)

- [Standardese](https://github.com/standardese/standardese) (Doxygen alternative)

### Missing features
- Support modification of parsed entities: they're currently all immutable, need to find a decent way of implementing that
- Full support for expressions: currently only literal expressions are exposed;
- Support for statements: currently function bodies aren't parsed at all;
- Support for member specialization: members of a template can be specialized separately, this is not supported.


## [Clang AST](https://clang.llvm.org/docs/IntroductionToTheClangAST.html)

Powerful C/C++ parser that is mostly recommended on internet. 

`clang -Xclang -ast-dump /path/to/the/source.cpp` (make sure it doesn't contain `bits/stdc++.h` include :sweat_smile:)

## [DMS](http://www.semanticdesigns.com/Products/FrontEnds/CppFrontEnd.html)

Not opensource :pensive:  

## [CastXML](https://github.com/CastXML/CastXML)

XML representation of C++ AST

Some features such as function bodies or templates representation have not been implemented because the driving project for which CastXML was written had no need for them.


***

After all I decided to use Clang AST for parsing C++ code. It has solid advantages such as:
- Detailed documentation
- Clang support
- Community

## Example: 

```cpp
#include <iostream>

using namespace std;

#define ll long long

int main() {
    int a;
    cin >> a;
    cout << a + 1;
    return 0;
}
```

![AST output (include AST omitted)](https://cdn1.savepice.ru/uploads/2020/11/11/2a5706af13e3301a5b42b971c97d25fe-full.png)