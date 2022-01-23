# crap :: noneOfType
Defined in "crap/algorithm.d/noneoftype.h".\
Defined in "crap/algorithm".
***
`template <template <class> class Operator, class ... Types> struct noneOfType;`

***
Returns if none of `Types...` satisfies `Operator` acting on each of them.
## Template parameters
* `Operator` - functor transforming each of `Types...` element into logical (or logicaly interpretable) value. Must give its answer in field named `value`.
* `Types...` - set of types to operate on. If this set is empty whole operation is evaluated to true. If set is single element then whole operation is evaluated to negation of result of `Operator` acting on that element.
***
## Layout
### Member constants
`value` - holds result of operation. If `Types...` is empty it will be evaluated as `true`. 
### Member types
`value_type` - type of field `value`. May not be `bool` but should be castable to this type.
### Member functions
`constexpr operator value_type () const noexcept` - casts whole object to its `value_type` returning `value`.
## Usage example
```c++
#include <crap/algorithm.d/noneoftype.h>
#include <type_traits>

template <class ... FieldTypes> class MyAwsomeTuple
{
 public:
 static_assert(crap :: noneOfType<std :: is_void, FieldTypes...>{}, "Non of fields may be void.");
 /*Some more code.*/
};
```
## See also
* [allOfType](https://github.com/HaxyM/crap/wiki/allOfType),
* [allOfValue](https://github.com/HaxyM/crap/wiki/allOfValue),
* [anyOfType](https://github.com/HaxyM/crap/wiki/anyOfType),
* [anyOfValue](https://github.com/HaxyM/crap/wiki/anyOfValue),
* [noneOfValue](https://github.com/HaxyM/crap/wiki/noneOfValue).