# crap :: arithmeticForType
Defined in "crap/functional.d/arithmeticoperatorsfortype.h".\
Defined in "crap/functional".
***
```c++
template <class Type>
struct arithmeticOperatorsForType;
```
***
Creates `dividesValue` (see [dividesValue](https://github.com/HaxyM/crap/wiki/dividesValue)), `minusValue` (see [minusValue](https://github.com/HaxyM/crap/wiki/minusValue)), `modulusValue` (see [modulusValue](https://github.com/HaxyM/crap/wiki/modulusValue)), `multipliesValue` (see [multipliesValue](https://github.com/HaxyM/crap/wiki/multipliesValue)), `negateValue` (see [negateValue](https://github.com/HaxyM/crap/wiki/negateValue)) and `plusValue` (see [plusValue](https://github.com/HaxyM/crap/wiki/plusValue)) acting on type `Type`. Allows for `negateValue` as [unary value operator](https://github.com/HaxyM/crap/wiki/unaryValueOperator) and `dividesValue`, `minusValue`, `modulusValue`, `multipliesValue`, `plusValue` to act as both [value operator](https://github.com/HaxyM/crap/wiki/valueOperator) and [binary value operator](https://github.com/HaxyM/crap/wiki/binaryValueOperator).
## Template parameters
* `Type` - type of values to operate on.
***
## Layout
### Member constants
* `divides` - `value` of [dividesValue](https://github.com/HaxyM/crap/wiki/dividesValue) with any number of passed values of type `Type` (for details see [arithmeticOperatorsForType :: divides](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::divides)). **Avaliable since C++14 language version.**.
* `divides2` - `value` of [dividesValue](https://github.com/HaxyM/crap/wiki/dividesValue) with two values of type `Type` (for details see [arithmeticOperatorsForType :: divides2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::divides2)). **Avaliable since C++14 language version.**.
* `minus` - `value` of [minusValue](https://github.com/HaxyM/crap/wiki/minusValue) with any number of passed values of type `Type` (for details see [arithmeticOperatorsForType :: minus](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::minus)). **Avaliable since C++14 language version.**.
* `minus2` - `value` of [minusValue](https://github.com/HaxyM/crap/wiki/minusValue) with two values of type `Type` (for details see [arithmeticOperatorsForType :: minus2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::minus2)). **Avaliable since C++14 language version.**.
* `modulus` - `value` of [modulusValue](https://github.com/HaxyM/crap/wiki/modulusValue) with any number of passed values of type `Type` (for details see [arithmeticOperatorsForType :: modulus](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::modulus)). **Avaliable since C++14 language version.**.
* `modulus2` - `value` of [modulusValue](https://github.com/HaxyM/crap/wiki/modulusValue) with two values of type `Type` (for details see [arithmeticOperatorsForType :: modulus2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::modulus2)). **Avaliable since C++14 language version.**.
### Member types
* `Divides` - [dividesValue](https://github.com/HaxyM/crap/wiki/dividesValue) accepting any number of values of type `Type`. Creates `dividesValue` acting on passed values (for details see [arithmeticOperatorsForType :: Divides](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Divides(struct))).
* `Divides2` - [dividesValue](https://github.com/HaxyM/crap/wiki/dividesValue) accepting two values of type `Type`. Creates `dividesValue` acting on those two passed values (for details see [arithmeticOperatorsForType :: Divides2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Divides2(struct))).
* `Minus` - [minusValue](https://github.com/HaxyM/crap/wiki/minusValue) accepting any number of values of type `Type`. Creates `minusValue` acting on passed values (for details see [arithmeticOperatorsForType :: Minus](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Minus(struct))).
* `Minus2` - [minusValue](https://github.com/HaxyM/crap/wiki/minusValue) accepting two values of type `Type`. Creates `minusValue` acting on those two passed values (for details see [arithmeticOperatorsForType :: Minus2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Minus2(struct))).
* `Modulus` - [modulusValue](https://github.com/HaxyM/crap/wiki/modulusValue) accepting any number of values of type `Type`. Creates `modulusValue` acting on passed values (for details see [arithmeticOperatorsForType :: Modulus](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Modulus(struct))).
* `Modulus` - [modulusValue](https://github.com/HaxyM/crap/wiki/modulusValue) accepting two values of type `Type`. Creates `modulusValue` acting on those two passed values (for details see [arithmeticOperatorsForType :: Modulus2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Modulus2(struct))).
* `Multiplies` - [multipliesValue](https://github.com/HaxyM/crap/wiki/multipliesValue) accepting any number of values of type `Type`. Creates `multipliesValue` acting on passed values (for details see [arithmeticOperatorsForType :: Multiplies](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Multiplies(struct))).
* `Multiplies2` - [multipliesValue](https://github.com/HaxyM/crap/wiki/multipliesValue) accepting two values of type `Type`. Creates `multipliesValue` acting on those two passed values (for details see [arithmeticOperatorsForType :: Multiplies2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Multiplies2(struct))).
* `Negate` - [negateValue](https://github.com/HaxyM/crap/wiki/negateValue) accepting single value of type `Type`. Creates `negateValue` acting on this passed value (for details see [arithmeticOperatorsForType :: Negate](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Negate(struct))).
* `Plus` - [plusValue](https://github.com/HaxyM/crap/wiki/plusValue) accepting any number of values of type `Type`. Creates `plusValue` acting on passed values (for details see [arithmeticOperatorsForType :: Plus](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Plus(struct))).
* `Plus2` - [plusValue](https://github.com/HaxyM/crap/wiki/plusValue) accepting two values of type `Type`. Creates `plusValue` acting on those two passed values (for details see [arithmeticOperatorsForType :: Plus2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Plus2(struct))).
## Usage example
```c++
#include <crap/functional.d/comparatorsfortype.h>

int main()
{
 using test1 = typename crap :: comparatorsForType <unsigned int> :: template EqualTo<42u, 42u>;
 using test2 = typename crap :: comparatorsForType <unsigned int> :: template Greater<101u, 42u>;
 using test3 = typename crap :: comparatorsForType <unsigned int> :: template GreaterEqual<42u, 42u>;
 using test4 = typename crap :: comparatorsForType <unsigned int> :: template Less<42u, 101u>;
 using test5 = typename crap :: comparatorsForType <unsigned int> :: template LessEqual<42u, 42u>;
 using test6 = typename crap :: comparatorsForType <unsigned int> :: template NotEqualTo<101u, 42u>;

 static_assert(test1 :: value, "test1: 42 should be equal to 42.");
 static_assert(test2 :: value, "test2: 101 sould be greater than 42.");
 static_assert(test3 :: value, "test3: 42 sould be greater than or equal to 42.");
 static_assert(test4 :: value, "test4: 42 should be less than 101.");
 static_assert(test5 :: value, "test5: 42 should be less than or equal to 42.");
 static_assert(test6 :: value, "test6: 101 should not be equal to 42.");
 return 0;
}
```
## See also
* [comparatorsForType :: EqualTo](https://github.com/HaxyM/crap/wiki/comparatorsForType::EqualTo(struct))
* [comparatorsForType :: Grater](https://github.com/HaxyM/crap/wiki/comparatorsForType::Grater(struct))
* [comparatorsForType :: GraterEqual](https://github.com/HaxyM/crap/wiki/comparatorsForType::GraterEqual(struct))
* [comparatorsForType :: Less](https://github.com/HaxyM/crap/wiki/comparatorsForType::Less(struct))
* [comparatorsForType :: LessEqual](https://github.com/HaxyM/crap/wiki/comparatorsForType::LessEqual(struct))
* [comparatorsForType :: NotEqualTo](https://github.com/HaxyM/crap/wiki/comparatorsForType::NotEqualTo(struct))
* [comparatorsForType :: equalTo](https://github.com/HaxyM/crap/wiki/comparatorsForType::equalTo)
* [comparatorsForType :: grater](https://github.com/HaxyM/crap/wiki/comparatorsForType::grater)
* [comparatorsForType :: graterEqual](https://github.com/HaxyM/crap/wiki/comparatorsForType::graterEqual)
* [comparatorsForType :: less](https://github.com/HaxyM/crap/wiki/comparatorsForType::less)
* [comparatorsForType :: lessEqual](https://github.com/HaxyM/crap/wiki/comparatorsForType::lessEqual)
* [comparatorsForType :: notEqualTo](https://github.com/HaxyM/crap/wiki/comparatorsForType::notEqualTo)
* [equalToValue](https://github.com/HaxyM/crap/wiki/equalToValue)
* [greaterValue](https://github.com/HaxyM/crap/wiki/greaterValue)
* [greaterEqualValue](https://github.com/HaxyM/crap/wiki/greaterEqualValue)
* [lessValue](https://github.com/HaxyM/crap/wiki/lessValue)
* [lessEqualValue](https://github.com/HaxyM/crap/wiki/lessEqualValue)
* [notEqualToValue](https://github.com/HaxyM/crap/wiki/notEqualToValue)