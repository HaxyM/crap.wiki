# crap :: valuList <Type, Values...> :: template Till \<N> :: type
Defined in "crap/utility.d/valuelist.h".\
Defined in "crap/utility".
***
```c++
template <class Type, Type ... Values> template <std :: size_t N>
struct valueList <Type, Values...> :: Till
{
 /*...*/
 template <template <Type...> class Container = valueListForType <Type> :: template type>
 using type = Container</*Elements form 0 till N*/>;
 /*..*/
};
```
***
Member type of `valueList :: Till`. [Value source](https://github.com/HaxyM/crap/wiki/valueSource) for subcollection created by `valueList :: Till` (see [valueList :: Till](https://github.com/HaxyM/crap/wiki/valueList::Till(struct))). Passes into `Collection` subcollection of `Values...` since beggining till `N`-th element (**not including** `N`-th element - that is first `N` elements).
## Template parameters
* `Container` - [value container](https://github.com/HaxyM/crap/wiki/valueContainer) for created subcollection. In none passed, default if `valueList` for type `Type` (see [valueListForType](https://github.com/HaxyM/crap/wiki/valueListForType)).
## Usage example
```c++
#include <crap/utility.d/valuelist.h>
#include <crap/utility.d/printer.h>

#include <crap/algorithm.d/issortedfortype.h>

#include <iostream>

int main()
{
 using wholeCollection = crap :: valueList<unsigned int, 0u, 2u, 2u, 42u, 4u, 5u, 6u, 7u>;
 using test1 = typename wholeCollection :: template Till <5u> :: template type<>;
 using test2 = typename wholeCollection :: template Till <5u> :: template type<crap :: isSortedForType <unsigned int> :: template type>;
 crap :: printer :: print(std :: cout, ", ", test1{});
 std :: cout << "\n" << std :: boolalpha << test2 :: value << std :: endl;
 return 0;
}
```
### Possible output
> 0, 1, 2, 42, 4, 
>
> false
## See also
* [valueList](https://github.com/HaxyM/crap/wiki/valueList)
* [valueListForType](https://github.com/HaxyM/crap/wiki/valueListForType)
* [isSortedForType](https://github.com/HaxyM/crap/wiki/isSortedForType)
* [valueList :: till](https://github.com/HaxyM/crap/wiki/valueList::till)
* [valueList :: Till](https://github.com/HaxyM/crap/wiki/valueList::Till(struct))