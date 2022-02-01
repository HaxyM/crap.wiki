# crap :: arithmeticOperatorsForType :: Minus2
Defined in "crap/functional.d/arithmeticoperatorsfortype.h".\
Defined in "crap/functional".
***
```c++
template <class Type>
struct arithmeticOperatorsForType
{
 /*...*/
 template <Type Value1, Type Value2>
 using Minus2 = minusValue<Type, Value1, Value2>;
 /*...*/
};
```
***
Creates `minusValue` (see [minusValue](https://github.com/HaxyM/crap/wiki/minusValue)) acting on type `Type`. Allows for `minusValue` to act as [binary value operator](https://github.com/HaxyM/crap/wiki/binaryValueOperator).
## Template parameters
* `Value1` - value to be minuend.
* `Value2` - value to be subtracted from `Value1`.
***
## Layout
### Member constants
* `value` - holds result of subtraction of `Value1` with `Value2`.
### Member types
* `value_type` - type of field `value`. May not be `Type` but should be castable to this type.
### Member functions
* `constexpr operator value_type () const noexcept` - casts whole object to its `value_type` returning `value`.
## Usage example
```c++
#include <crap/functional.d/arithmeticoperatorsfortype.h>

int main()
{
 static_assert(crap :: arithmeticOperatorsForType <unsigned int> :: template Minus2<42u, 42u>{} == 0u, "42 - 42 should be 0");
 static_assert(crap :: arithmeticOperatorsForType <unsigned int> :: template Minus2<42u, 35u>{} == 7u, "42 - 35 should be 7");
 return 0;
}
```
## See also
* [minusValue](https://github.com/HaxyM/crap/wiki/minusValue)
* [arithmeticOperatorsForType](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType)