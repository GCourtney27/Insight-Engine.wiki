# Overview
As a whole, try to make variables as descriptive as possible.

# C++ Syntax
Prefer camel case for naming variables and classes. <br />
Ex) class MyClass : public BaseClass <br />
Ex) int LocalVar; <br />
Add 's_' for static variables. <br />
Ex) std::string s_VariableName; <br />
Add 'p*' for local pointers. <br />
Ex) Direct3D12Context* pContext;
Avoid using 'NULL' for initializing pointer types. <br />
Ex) pPointer = NULL; BAD <br />
    pPointer = nullptr; GOOD <br />

### Class Member Variables <br />
Always add a 'm_*' to new member variables. Use 'm_p*' for pointer variables; add the asterisk (*) to the end of the type. <br />
Ex) float m_SomeValue; <br />
Ex) MyClass* m_pMyPointer; <br />


# Shader Syntax

# File Organization

