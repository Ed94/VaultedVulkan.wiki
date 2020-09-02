Todo: Needs to be filled out... (The options possible


`Long namespace: #define VT_Option__Use_Long_Namespace`

`Inlining:`
`VT_Option__Use_Inline_Hinting`
`VT_Option__Use_Forced_Inlining`

`STL Exceptions (Note: right now the library does not STL exceptions but may in the future...):`
`VT_Option__Use_STL_Exceptions`

`Defining your own containers:`

`#define VT_Option__Use_Custom_Containers`

`using Deque        = YourContainerHere`
`using DynamicArray = YourCOntainerHere`

`Vault 4 Use:`

`In a cpp file, include VaultedThermals.hpp with the following way:`

`#define VT_V4_Setup_Implementation`
`#include "VaultedThermals.hpp`

`This will drop into your project the necessary implementation for the instantiated`