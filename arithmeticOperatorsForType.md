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
* `divides` - `value` of [dividesValue](https://github.com/HaxyM/crap/wiki/dividesValue) with any number of passed values of type `Type` (for details see [arithmeticOperatorsForType :: divides](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::divides)). **Avaliable since C++14 language version.**
* `divides2` - `value` of [dividesValue](https://github.com/HaxyM/crap/wiki/dividesValue) with two values of type `Type` (for details see [arithmeticOperatorsForType :: divides2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::divides2)). **Avaliable since C++14 language version.**
* `minus` - `value` of [minusValue](https://github.com/HaxyM/crap/wiki/minusValue) with any number of passed values of type `Type` (for details see [arithmeticOperatorsForType :: minus](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::minus)). **Avaliable since C++14 language version.**
* `minus2` - `value` of [minusValue](https://github.com/HaxyM/crap/wiki/minusValue) with two values of type `Type` (for details see [arithmeticOperatorsForType :: minus2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::minus2)). **Avaliable since C++14 language version.**
* `modulus` - `value` of [modulusValue](https://github.com/HaxyM/crap/wiki/modulusValue) with any number of passed values of type `Type` (for details see [arithmeticOperatorsForType :: modulus](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::modulus)). **Avaliable since C++14 language version.**
* `modulus2` - `value` of [modulusValue](https://github.com/HaxyM/crap/wiki/modulusValue) with two values of type `Type` (for details see [arithmeticOperatorsForType :: modulus2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::modulus2)). **Avaliable since C++14 language version.**
* `multiplies` - `value` of [multipliesValue](https://github.com/HaxyM/crap/wiki/multipliesValue) with any number of passed values of type `Type` (for details see [arithmeticOperatorsForType :: multiplies](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::multiplies)). **Avaliable since C++14 language version.**
* `multiplies2` - `value` of [multipliesValue](https://github.com/HaxyM/crap/wiki/multipliesValue) with two values of type `Type` (for details see [arithmeticOperatorsForType :: multiplies2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::multiplies2)). **Avaliable since C++14 language version.**
* `negate` - `value` of [negateValue](https://github.com/HaxyM/crap/wiki/negateValue) with single value of type `Type` (for details see [arithmeticOperatorsForType :: negate](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::negate)). **Avaliable since C++14 language version.**
* `plus` - `value` of [plusValue](https://github.com/HaxyM/crap/wiki/plusValue) with any number of passed values of type `Type` (for details see [arithmeticOperatorsForType :: plus](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::plus)). **Avaliable since C++14 language version.**
* `plus2` - `value` of [plusValue](https://github.com/HaxyM/crap/wiki/plusValue) with two values of type `Type` (for details see [arithmeticOperatorsForType :: plus2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::plus2)). **Avaliable since C++14 language version.**
### Member types
* `Divides` - [dividesValue](https://github.com/HaxyM/crap/wiki/dividesValue) accepting any number of values of type `Type`. Creates `dividesValue` acting on passed values (for details see [arithmeticOperatorsForType :: Divides](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Divides(struct))).
* `Divides2` - [dividesValue](https://github.com/HaxyM/crap/wiki/dividesValue) accepting two values of type `Type`. Creates `dividesValue` acting on those two passed values (for details see [arithmeticOperatorsForType :: Divides2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Divides2(struct))).
* `Minus` - [minusValue](https://github.com/HaxyM/crap/wiki/minusValue) accepting any number of values of type `Type`. Creates `minusValue` acting on passed values (for details see [arithmeticOperatorsForType :: Minus](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Minus(struct))).
* `Minus2` - [minusValue](https://github.com/HaxyM/crap/wiki/minusValue) accepting two values of type `Type`. Creates `minusValue` acting on those two passed values (for details see [arithmeticOperatorsForType :: Minus2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Minus2(struct))).
* `Modulus` - [modulusValue](https://github.com/HaxyM/crap/wiki/modulusValue) accepting any number of values of type `Type`. Creates `modulusValue` acting on passed values (for details see [arithmeticOperatorsForType :: Modulus](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Modulus(struct))).
* `Modulus2` - [modulusValue](https://github.com/HaxyM/crap/wiki/modulusValue) accepting two values of type `Type`. Creates `modulusValue` acting on those two passed values (for details see [arithmeticOperatorsForType :: Modulus2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Modulus2(struct))).
* `Multiplies` - [multipliesValue](https://github.com/HaxyM/crap/wiki/multipliesValue) accepting any number of values of type `Type`. Creates `multipliesValue` acting on passed values (for details see [arithmeticOperatorsForType :: Multiplies](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Multiplies(struct))).
* `Multiplies2` - [multipliesValue](https://github.com/HaxyM/crap/wiki/multipliesValue) accepting two values of type `Type`. Creates `multipliesValue` acting on those two passed values (for details see [arithmeticOperatorsForType :: Multiplies2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Multiplies2(struct))).
* `Negate` - [negateValue](https://github.com/HaxyM/crap/wiki/negateValue) accepting single value of type `Type`. Creates `negateValue` acting on this passed value (for details see [arithmeticOperatorsForType :: Negate](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Negate(struct))).
* `Plus` - [plusValue](https://github.com/HaxyM/crap/wiki/plusValue) accepting any number of values of type `Type`. Creates `plusValue` acting on passed values (for details see [arithmeticOperatorsForType :: Plus](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Plus(struct))).
* `Plus2` - [plusValue](https://github.com/HaxyM/crap/wiki/plusValue) accepting two values of type `Type`. Creates `plusValue` acting on those two passed values (for details see [arithmeticOperatorsForType :: Plus2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Plus2(struct))).
## Usage example
```c++
#include <crap/functional.d/arithmeticoperatorsfortype.h>

int main()
{
 using test1 = typename crap :: arithmeticOperatorsForType <unsigned int> :: template Divides<128u, 42u, 3u>;
 using test2 = typename crap :: arithmeticOperatorsForType <unsigned int> :: template Minus<101u, 42u, 17u>;
 using test3 = typename crap :: arithmeticOperatorsForType <unsigned int> :: template Modulus<42u, 35u, 3u>;
 using test4 = typename crap :: arithmeticOperatorsForType <unsigned int> :: template Multiplues<2u, 3u, 7u>;
 using test5 = typename crap :: arithmeticOperatorsForType <  signed int> :: template Negate<-42>;
 using test6 = typename crap :: arithmeticOperatorsForType <unsigned int> :: template Plus<101u, 42u, 27u>;
 using test7 = typename crap :: arithmeticOperatorsForType <unsigned int> :: template Divides2<101u, 42u>;
 using test8 = typename crap :: arithmeticOperatorsForType <unsigned int> :: template Minus2<101u, 42u>;
 using test9 = typename crap :: arithmeticOperatorsForType <unsigned int> :: template Modulus2<101u, 42u>;
 using testA = typename crap :: arithmeticOperatorsForType <unsigned int> :: template Multiplues2<101u, 42u>;
 using testB = typename crap :: arithmeticOperatorsForType <unsigned int> :: template Plus2<101u, 42u>;
 static_assert(test1 :: value == 1u, "test1: ((128 / 42) / 3) should be equal to 1.");
 static_assert(test2 :: value == 42u, "test2: ((101 - 42) - 17) sould be equal to 42.");
 static_assert(test3 :: value == 1u, "test3: ((42 % 35) % 3) sould be equal to 1.");
 static_assert(test4 :: value == 42u, "test4: (2 * 3 * 7) should be equal to 42.");
 static_assert(test5 :: value == 42, "test5: -(-42) should be equal to 42.");
 static_assert(test6 :: value == 170u, "test6: (101 + 42 + 27) should not be equal to 170.");
 static_assert(test7 :: value == 2u, "test7: (101 / 42) should be equal to 2.");
 static_assert(test8 :: value == 59u, "test8: (101 - 42) sould be equal to 59.");
 static_assert(test9 :: value == 17u, "test9: (101 % 42) sould be equal to 17.");
 static_assert(testA :: value == 4242u, "testA: (101 * 42) should be equal to 4242.");
 static_assert(testB :: value == 143u, "testB: (101 + 42) should not be equal to 143.");
 return 0;
}
```
## See also
* [arithmeticOperatorsForType :: Divides](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Divides(struct))
* [arithmeticOperatorsForType :: Divides2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Divides2(struct))
* [arithmeticOperatorsForType :: Minus](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Minus(struct))
* [arithmeticOperatorsForType :: Minus2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Minus2(struct))
* [arithmeticOperatorsForType :: Modulus](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Modulus(struct))
* [arithmeticOperatorsForType :: Modulus2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Modulus2(struct))
* [arithmeticOperatorsForType :: Multiplies](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Multiplies(struct))
* [arithmeticOperatorsForType :: Multiplies2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Multiplies2(struct))
* [arithmeticOperatorsForType :: Negate](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Negate(struct))
* [arithmeticOperatorsForType :: Plus](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Plus(struct))
* [arithmeticOperatorsForType :: Plus2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::Plus2(struct))
* [arithmeticOperatorsForType :: divides](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::divides)
* [arithmeticOperatorsForType :: divides2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::divides2)
* [arithmeticOperatorsForType :: minus](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::minus)
* [arithmeticOperatorsForType :: minus2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::minus2)
* [arithmeticOperatorsForType :: modulus](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::modulus)
* [arithmeticOperatorsForType :: modulus2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::modulus2)
* [arithmeticOperatorsForType :: multiplies](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::multiplies)
* [arithmeticOperatorsForType :: multiplies2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::multiplies2)
* [arithmeticOperatorsForType :: negate](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::negate)
* [arithmeticOperatorsForType :: plus](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::plus)
* [arithmeticOperatorsForType :: plus2](https://github.com/HaxyM/crap/wiki/arithmeticOperatorsForType::plus2)
* [dividesValue](https://github.com/HaxyM/crap/wiki/dividesValue)
* [minusValue](https://github.com/HaxyM/crap/wiki/minusValue)
* [modulusValue](https://github.com/HaxyM/crap/wiki/modulusValue)
* [multipliesValue](https://github.com/HaxyM/crap/wiki/multipliesValue)
* [negateValue](https://github.com/HaxyM/crap/wiki/negateValue)
* [plusValue](https://github.com/HaxyM/crap/wiki/plusValue)