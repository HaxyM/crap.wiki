# crap :: printer :: print
Defined if "utility/printer.h"

***
```c++
template <class Type, Type ... Values> static std :: ostream&
print(std :: ostream& stream, const std :: string& separator, valueList<Type, Values...> values);
```
***
Prints to passed `stream` values stored in passed `values` placing after each `separator`.
