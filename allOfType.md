# crap :: allOfType
Defined in "algorithm/alloftype.h"
***
`template <template <class> class Operator, class ... Types> struct allOfType;`

***
Forms logical conjunction of result of `Operator` acting on each of `Types`.
## Template parameters
`Operator` - functor transforming each of `Types` into logical (or logicaly interpretable) value. Must give its answer in field named `value`.
`Types...` - set of types to operate on. If this set is empty whole operation is evaluated to true.
***
## Layout
### Member constants
`value` - holds result of operation.
### Member types
`value_type` - type of field `value`.
