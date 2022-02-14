# crap :: arithmeticOperatorsForType :: Modulus2
Defined in "crap/functional.d/arithmeticoperatorsfortype.h".\
Defined in "crap/functional".
***
```c++
template <class Type>
struct arithmeticOperatorsForType
{
 /*...*/
 template <Type Value1, Type Value2>
 using Modulus2 = modulusValue<Type, Value1, Value2>;
 /*...*/
};
```
***
Creates `modulusValue` (see [modulusValue](https://github.com/HaxyM/crap/wiki/modulusValue)) acting on type `Type`. Allows for `modulusValue` to act as [binary value operator](https://github.com/HaxyM/crap/wiki/binaryValueOperator).
## Template parameters
* `Value1` - value to be dividend.
* `Value2` - value to be modulo divisor for `Value1`.
***
## Layout
### Member constants
* `value` - holds result of modulo of `Value1` with `Value2`.
### Member types
* `value_type` - type of field `value`. May not be `Type` but should be castable to this type.
### Member functions
* `constexpr operator value_type () const noexcept` - casts whole object to its `value_type` returning `value`.
## Usage example
```c++
#include <crap/functional.d/arithmeticoperatorsfortype.h>

int main()
{
 static_assert(crap :: arithmeticOperatorsForType <unsigned int> :: template Modulus2<42u, 42u>{} == 0u, "42 % 42 should be 0");
 static_assert(crap :: arithmeticOperatorsForType <unsigned int> :: template Modulus2<101, 42u>{} == 17u, "101 % 42 should be 17");
 return 0;
}
```
## See also
* [modulusValue](https://github.com/HaxyM/crap/wiki/modulusValue)
* [arithmeticOperatorsForType](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType)