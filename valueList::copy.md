# crap :: valueList <Type, Values...> :: copy
Defined in "crap/utility.d/valueList.h".\
Defined in "crap/utility".
***
```c++
template <class Type, Type ... Values> struct valueList
{
 /*...*/
 template <template <Type...> class Container = valueListForType <Type> :: template type>
 using copy = Container<Values...>;
 /*...*/
};
```
***
[Value source](https://github.com/HaxyM/crap/wiki/valueSource) filling passed `Container` with all elements of collection preserving their order. If no container is passed, default one is `valueList` for type `Type` (see [valueListForType](https://github.com/HaxyM/crap/wiki/valueListForType)).
## Template parameters
* `Container` - [value container](https://github.com/HaxyM/crap/wiki/valueContainer) for collection elements to be passed. Default one is `valueList` for type `Type` (see [valueListForType](https://github.com/HaxyM/crap/wiki/valueListForType)).
## Usage example
```c++
#include <crap/utility.d/valuelist.h>

#include <crap/algorithm.d/issortedfortype.h>

#include <iostream>

int main()
{
 using collection1 = crap :: valueList<unsigned int, 0u, 1u, 2u, 3u, 4u, 5u, 6u, 7u>;
 using collection2 = crap :: valueList<unsigned int, 0u, 1u, 2u, 42u, 4u, 5u, 6u, 7u>;
 using test1 = typename collection1 :: template copy<crap :: isSortedForType <unsigned int> :: template type>;
 using test2 = typename collection2 :: template copy<crap :: isSortedForType <unsigned int> :: template type>;
 std :: cout << "Is sorted 1: " << std :: boolalpha << test1 :: value << std :: endl;
 std :: cout << "Is sorter 2: " << std :: boolalpha << test2 :: value << std :: endl;
 return 0;
}
```
### Possible output
> Is sorter 1: true
>
> Is sorter 2: false
## See also
* [valueList](https://github.com/HaxyM/crap/wiki/valueList)
* [valueListForType](https://github.com/HaxyM/crap/wiki/valueListForType)
* [isSortedForType](https://github.com/HaxyM/crap/wiki/isSortedForType)
* [valueList :: till](https://github.com/HaxyM/crap/wiki/valueList::till)
* [valueList :: since](https://github.com/HaxyM/crap/wiki/valueList::since)
* [valueList :: Till](https://github.com/HaxyM/crap/wiki/valueList::Till(struct))
* [valueList :: Since](https://github.com/HaxyM/crap/wiki/valueList::Since(struct))