# crap :: arithmeticOperatorsForType :: negate
Defined in "crap/functional.d/arithmeticoperatorsfortype.h".\
Defined in "crap/functional".
***
```c++
template <class Type>
struct arithmeticOperatorsForType
{
 /*...*/
 template <Type Value>
 constexpr const static auto negate = negateValue <Type, Value> :: value;
 /*...*/
};
```
***
Member constant of `arithmeticOperatorsForType`. Stores value of `negateValue` (see [negateValue](https://github.com/HaxyM/crap/wiki/negateValue)) acting on type `Type`. **Requires C++14 or higher language version.**
## Template parameters
* `Value1` - value to be negated.
## Usage example
```c++
#include <crap/functional.d/arithmeticoperatorsfortype.h>

int main()
{
 static_assert(crap :: arithmeticOperatorsForType <signed int> :: template negate<-42> == 42, "Minus -42 should be 42");
 return 0;
}
```
## See also
* [negateValue](https://github.com/HaxyM/crap/wiki/negateValue)
* [arithmeticOperatorsForType](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType)