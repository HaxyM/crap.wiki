# crap :: comparatorsForType
Defined in "crap/functional.d/comparatorsfortype.h".\
Defined in "crap/functional".
***
```c++
template <class Type>
struct comparatorsForType;
```
***
Creates `equalToValue` (see [equalToValue](https://github.com/HaxyM/crap/wiki/equatToValue)), `greaterEqualValue` (see [greaterEqualValue](https://github.com/HaxyM/crap/wiki/greaterEqualValue)), `greaterValue` (see [greaterValue](https://github.com/HaxyM/crap/wiki/greaterValue)), `lessEqualValue` (see [lessEqualValue](https://github.com/HaxyM/crap/wiki/lessEqualValue)) and `lessValue` (see [lessValue](https://github.com/HaxyM/crap/wiki/lessValue)) and `notEqualToValue` (see [notEqualToValue](https://github.com/HaxyM/crap/wiki/notEqualToValue)) acting on type `Type`. Allows for `equalToValue`, `greaterEqualValue`, `greaterValue`, `lessEqualValue`, `lessValue` and `notEqualToValue` to act as [binary value operator](https://github.com/HaxyM/crap/wiki/binaryValueOperator).
## Template parameters
* `Type` - type of values to operate on.
***
## Layout
### Member types
* `EqualTo` - [equalToValue](https://github.com/HaxyM/crap/wiki/equalToValue) accepting two values of type `Type`. Creates `equalToValue` comparing passed values (for details see [comparatorsForType :: EqualTo](https://github.com/HaxyM/crap/wiki/comparatorsForType::EqualTo(struct))).
* `Grater` - [greaterValue](https://github.com/HaxyM/crap/wiki/greaterValue) accepting two values of type `Type`. Creates `greaterValue` comparing passed values (for details see [comparatorsForType :: Greater](https://github.com/HaxyM/crap/wiki/comparatorsForType::Greater(struct))).
* `GraterEqual` - [greaterEqualValue](https://github.com/HaxyM/crap/wiki/greaterEqualValue) accepting two values of type `Type`. Creates `greaterEqualValue` comparing passed values (for details see [comparatorsForType :: GreaterEqual](https://github.com/HaxyM/crap/wiki/comparatorsForType::GreaterEqual(struct))).
* `Less` - [lessValue](https://github.com/HaxyM/crap/wiki/lessValue) accepting two values of type `Type`. Creates `lessValue` comparing passed values (for details see [comparatorsForType :: Less](https://github.com/HaxyM/crap/wiki/comparatorsForType::Less(struct))).
* `LessEqual` - [lessEqualValue](https://github.com/HaxyM/crap/wiki/lessEqualValue) accepting two values of type `Type`. Creates `lessEqualValue` comparing passed values (for details see [comparatorsForType :: LessEqual](https://github.com/HaxyM/crap/wiki/comparatorsForType::LessEqual(struct))).
* `NotEqualTo` - [notEqualToValue](https://github.com/HaxyM/crap/wiki/notEqualToValue) accepting two values of type `Type`. Creates `notEqualToValue` comparing passed values (for details see [comparatorsForType :: NotEqualTo](https://github.com/HaxyM/crap/wiki/comparatorsForType::NotEqualTo(struct))).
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