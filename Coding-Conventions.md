# Overview
As a whole, try to make variables as descriptive as possible.

# C++ Syntax
Prefer camel case for naming variables and classes
Ex) class MyClass : public BaseClass
Ex) int LocalVar;
Add 's_' for static variables
Ex) std::string s_VariableName;
Add 'p*' for local pointers
Ex) Direct3D12Context* pContext;
Avoid using 'NULL' for initializing pointer types
Ex) pPointer = NULL; BAD
    pPointer = nullptr; GOOD

### Class Member Variables <br />
Always add a 'm_*' to new member variables. Use 'm_p*' for pointer variables; add the asterisk (*) to the end of the type.
Ex) float m_SomeValue;
Ex) MyClass* m_pMyPointer;


# Shader Syntax

#File Organization

