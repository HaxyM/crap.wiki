# crap :: valueList <Type, Values...> :: Since
Defined in "crap/utility.d/valuelist.h".\
Defined in "crap/utility".
***
```c++
template <class Type, Type ... Values> struct valueList
{
 /*...*/
 template <std :: size_t N> struct Since;
 /*...*/
};
```
***
Member type of `valueList` (see [valueList](https://github.com/HaxyM/crap/wiki/valueList)). Creates subcollection of elements since `N`-th element till end (**including** `N`-th element). Giving `N` equal to `size` (see [valueList :: size](https://github.com/HaxyM/crap/wiki/valueList::size)) represents empty collection. Giving `N` equal to 0 passes whole collection. If `N` is larger than `size` (see [valueList :: size](https://github.com/HaxyM/crap/wiki/valueList::size)) compiler error `Index out of range.` will appear.
## Template parameters
* `N` - position of first element present in subcollection. Marks begining of subcollection.
## Layout
### Member types
* `type` - source (see [value source](https://github.com/HaxyM/crap/wiki/valueSource)) for subcollection being created (for details see [valueList :: Since :: type](https://github.com/HaxyM/crap/wiki/valueList::Since(struct)::type)).
## Usage example
```c++
#include <crap/utility.d/valuelist.h>
#include <crap/utility.d/printer.h>

#include <crap/algorithm.d/issortedfortype.h>

#include <iostream>

int main()
{
 using wholeCollection = crap :: valueList<unsigned int, 0u, 1u, 2u, 42u, 4u, 5u, 6u, 7u>;
 using test1 = typename wholeCollection :: template Since <3u> :: template type<>;
 using test2 = typename wholeCollection :: template Since <3u> :: template type<crap :: isSortedForType <unsigned int> :: template type>;
 crap :: printer :: print(std :: cout, ", ", test1{});
 std :: cout << "\n" << std :: boolalpha << test2 :: value << std :: endl;
 return 0;
}
```
### Possilbe output
> 42, 4, 5, 6, 7
>
> false
## See also
* [valueList](https://github.com/HaxyM/crap/wiki/valueList)
* [isSortedForType](https://github.com/HaxyM/crap/wiki/isSortedForType)
* [valueList :: since](https://github.com/HaxyM/crap/wiki/valueList::since)
* [valueList :: Since :: type](https://github.com/HaxyM/crap/wiki/valueList::Since(struct)::type)
* [valueList :: size](https://github.com/HaxyM/crap/wiki/valueList::size)