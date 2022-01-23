# crap :: valuList <Type, Values...> :: At
Defined in "crap/utility.d/valuelist.h".\
Defined in "crap/utility".
***
```c++
template <class Type, Type ... Values> struct valueList
{
 /*...*/
 template <std :: size_t N> struct At;
 /*...*/
};
```
***
Member type of `valueList`. Gives access to element from collection present at possition `N`. Passing `N` larger than or equal to `size` (see [valueList :: size](https://github.com/HaxyM/crap/wiki/valueList::size)) will cause compilation error `Index out of range.`.
## Template parameters
* `N` - possition of element to access. If `N` is larger than or equal to `size` (see [valueList :: size](https://github.com/HaxyM/crap/wiki/valueList::size)) compilation error `Index out of range.` will appear.
***
## Layout
### Memeber constants
* `value` - value stored at passed possition (see `N` in [Template parameters](https://github.com/HaxyM/crap/wiki/valueList::At(struct)#template-parameters) section).
## Usage example
```c++
#include <crap/utility.d/valuelist.h>

#include <iostream>

int main()
{
 using test = crap :: valueList<unsigned int, 0u, 1u, 2u, 42u, 4u, 5u, 6u, 7u>;
 using test2 = typename test :: template At<3u>;
 std :: cout << test2 :: value << std :: endl;
 return 0;
}
```
### Possible output
> 42
## See also
* [valueList](https://github.com/HaxyM/crap/wiki/valueList)
* [valueList :: at](https://github.com/HaxyM/crap/wiki/valueList::at)
* [valueList :: size](https://github.com/HaxyM/crap/wiki/valueList::size)