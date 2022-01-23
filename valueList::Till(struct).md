# crap :: valueList <Type, Values...> :: Till
Defined in "crap/utility.d/valuelist.h".\
Defined in "crap/utility".
***
```c++
template <class Type, Type ... Values> struct valueList
{
 /*...*/
 template <std :: size_t N> struct Till;
 /*...*/
};
```
***
Member type of `valueList` (see [valueList](https://github.com/HaxyM/crap/wiki/valueList)). Creates subset of collection since begining till `N`-th element (**not including** `N`-th element - that gives first `N` elements). Giving `N` equal to 0 represents empty subset. Giving `N` equal to `size` (see [valueList::size](https://github.com/HaxyM/crap/wiki/valueList::size)) represents while set. If `N` is larger than `size` (see [valueList::size](https://github.com/HaxyM/crap/wiki/valueList::size)) compiler error `Index out of range.` will appear.
## Template parameters
* `N` - position of first element not present in subset. Equivalent to numer of first elements creating subset. Marks end of subset.
## Layout
### Member types
* `type` - source (see [value source](https://github.com/HaxyM/crap/wiki/valueSource)) for subset being created (for details see [valueList::Till::type](https://github.com/HaxyM/crap/wiki/valueList::Till(struct)::type)).
## Usage example
```c++
#include <crap/utility.d/valuelist.h>
#include <crap/utility.d/printer.h>

#include <crap/algorithm.d/issortedfortype.h>

#include <iostream>

int main()
{
 using wholeCollection = crap :: valueList<unsigned int, 0u, 1u, 2u, 42u, 4u, 5u, 6u, 7u>;
 using test1 = typename wholeCollection :: template Till <5u> :: template type<>;
 using test2 = typename wholeCollection :: template Till <5u> :: template type<crap :: isSortedForType <unsigned int> :: template type>;
 crap :: printer :: print(std :: cout, ", ", test1{});
 std :: cout << "\n" << std :: boolalpha << test2 :: value << std :: endl;
 return 0;
}
```
### Possilbe output
> 0, 1, 2, 42, 4, 
>
> false
## See also
* [valueList](https://github.com/HaxyM/crap/wiki/valueList)
* [isSortedForType](https://github.com/HaxyM/crap/wiki/isSortedForType)
* [valueList::till](https://github.com/HaxyM/crap/wiki/valueList::till)
* [valueList::Till::type](https://github.com/HaxyM/crap/wiki/valueList::Till(struct)::type)
* [valueList::size](https://github.com/HaxyM/crap/wiki/valueList::size)