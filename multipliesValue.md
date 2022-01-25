# crap :: multipliesValue
Defined in "crap/functional.d/multipliesvalue.h".\
Defined in "crap/functional".
***
```c++
template <class Type, Type ... Values> struct multipliesValue;
```
***
Returns product of `Values...`. Order of computations is unspecified.
## Template parameters
* `Type` - type of values to operate on.
* `Values...` - set of values to operate on.
***
## Layout
### Member constants
* `value` - holds result of operation. If `Values...` is single element, `value` holds that element. If `Values...` is empty, `value` holds value of `identity` (see [identity](https://github.com/HaxyM/crap/wiki/identity)) for `Type`.
### Member types
* `value_type` - type of field `value`. May not be `Type` but should be castable to this type.
### Member functions
* `constexpr operator value_type () const noexcept` - casts whole object to its `value_type` returning `value`.
## Usage example
```c++
#include <crap/functional.d/multpliesvalue.h>

int main()
{
 static_assert(crap :: multipliesValue<unsigned int>{} == 1u, "identity should be 1");
 static_assert(crap :: multipliesValue<unsigned int, 42u>{} == 42u, "42 should be 42");
 static_assert(crap :: multipliesValue<unsigned int, 6u, 7u>{} == 42u, "6 * 7 should be 42");
 static_assert(crap :: multipliesValue<unsigned int, 42u, 1u>{} == 42u, "42 * 1 should be 42");
 static_assert(crap :: multipliesValue<unsigned int, 42u, 101u>{} == (42u * 101u),
 "42 * 101 should be 4242");
 static_assert(crap :: multipliesValue<unsigned int, 7u, 6u, 3u>{} == (7u * 6u * 3u),
 "7 * 6 * 3 should be 126");
 static_assert(crap :: multipliesValue<unsigned int, 6u, 1u, 1u, 1u, 1u, 1u, 1u, 7u>{} == 42u,
 "anything times 1 remains seme so rest should be 42");
 static_assert(crap :: multipliesValue<unsigned int, 85u, 2u, 7u, 3u, 0u>{} == 0u,
 "anything times 0 is 0 so rest should be 0");
 return 0;
}
```
## See also
* [dividesValue](https://github.com/HaxyM/crap/wiki/dividesValue)
* [minusValue](https://github.com/HaxyM/crap/wiki/minusValue)
* [modulusValue](https://github.com/HaxyM/crap/wiki/modulusValue)
* [negateValue](https://github.com/HaxyM/crap/wiki/negateValue)
* [plusValue](https://github.com/HaxyM/crap/wiki/plusValue)
* [arithmeticOperatorsForType](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType)
* [arithmeticOperatorsForType :: Multiplies](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Multiplies(struct))
* [arithmeticOperatorsForType :: Multiplies2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Multiplies2(struct))
* [arithmeticOperatorsForType :: mutiplies](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::multiplies)
* [arithmeticOperatorsForType :: multiplies2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::multiplies2)