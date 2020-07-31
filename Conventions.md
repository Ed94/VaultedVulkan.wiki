Vaulted Thermals uses a strict style convention for C++ that focuses on maximizing comprehensibility of the library implementation without necessarily needing to leave your IDE for the documentation.


The convention focuses on the following:
- Clear and concise naming: Mnemonics are avoided unless the names get outrageously long. 
- Liberal use of contextual identifiers: Library was designed by just reading the name / scope of objects to get full context of their definition.
- To be used in a modern environment: The implementation is not designed to be read on paper. It expects proper syntax highlighting and is designed to be used with code completion/content assist/code hinting.
- Minimal standard language abstraction: The library attempts not to really wrap the standard library. Any used during development will be removed. (Exceptions are within VT_CPP_STL.hpp, they are also transparent/1:1 to the type wrapped)
- Ideal Visual Alignment of information: If related symbolic information within the implementation can be aligned for ease of legibility it will be.


