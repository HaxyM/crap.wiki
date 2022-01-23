# crap :: valuList <Type, Values...> :: template Since \<N> :: type
Defined in "crap/utility.d/valuelist.h".\
Defined in "crap/utility".
***
```c++
template <class Type, Type ... Values> template <std :: size_t N>
struct valueList <Type, Values...> :: Since
{
 /*...*/
 template <template <Type...> class Container = valueListForType <Type> :: template type>
 using type = Container</*Elements form N till size*/>;
 /*..*/
};
```
***
Member type of `valueList :: Since`. [Value source](https://github.com/HaxyM/crap/wiki/valueSource) for subcollection created by `valueList :: Since` (see [valueList :: Since](https://github.com/HaxyM/crap/wiki/valueList::Since(struct))). Passes into `Collection` subcollection of `Values...` since `N`-th element till end (**including** `N`-th element).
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
 using test1 = typename wholeCollection :: template Since <3u> :: template type<>;
 using test2 = typename wholeCollection :: template Since <3u> :: template type<crap :: isSortedForType <unsigned int> :: template type>;
 crap :: printer :: print(std :: cout, ", ", test1{});
 std :: cout << "\n" << std :: boolalpha << test2 :: value << std :: endl;
 return 0;
}
```
### Possible output
> 42, 4, 5, 6, 7, 
>
> false
## See also
* [valueList](https://github.com/HaxyM/crap/wiki/valueList)
* [valueListForType](https://github.com/HaxyM/crap/wiki/valueListForType)
* [isSortedForType](https://github.com/HaxyM/crap/wiki/isSortedForType)
* [valueList :: since](https://github.com/HaxyM/crap/wiki/valueList::since)
* [valueList :: Since](https://github.com/HaxyM/crap/wiki/valueList::Since(struct))