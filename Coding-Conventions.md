# Overview
As a whole, try to make variables as descriptive as possible. <br />
Avoid extensive if statement use. <br />
Avoid polling as much as possible. Prefer event callbacks. <br />

# C++
### Syntax
Prefer pascal case for naming variables and classes. <br />
Ex) class MyClass : public BaseClass <br />
Ex) int LocalVar; <br />
Add 's_' for static variables. <br />
Ex) std::string s_VariableName; <br />
Add 'p*' for local pointers. <br />
Ex) Direct3D12Context* pContext; <br />
Avoid using 'NULL' for initializing pointer types. <br />
Ex) pPointer = NULL; BAD <br />
    pPointer = nullptr; GOOD <br />
### Blocks and Scopes
Loops, conditionals, and namespaces should have their beginning curly brace on the same line as the statements.
Ex) if (a > b) { <-- Brace on the same line <br />
Ex) for (;;) { <-- Brace on the same line <br />
Ex) namespace Insight { <-- Brace on the same line  <br />
Methods and class scopes are an exception. Place the beginning curly brace on the next line. <br />

## Source Files
Like all other files (See "File Organization" section) C++ source files should follow the same pascal with underscore between words convention.  <br />
Ex) Some_Source_File.h <br />
Ex) Some_Source_File.cpp <br />
Classes with '.h' and '.cpp' files should have the same name as their files without underscores.  <br />
Ex) Class: class MyNewClass {}; <br />
File: My_New_Class.h  <br />
File: My_New_Class.cpp <br />

### Class Member Variables <br />
Always add a 'm_*' to new member variables. Use 'm_p*' for pointer variables; add the asterisk to the end of the type. <br />
Ex) float m_SomeValue; <br />
Ex) MyClass* m_pMyPointer; <br />


# Shader Syntax

# File Organization
Prefer pascal case for naming new files. Files with multiple words in their name should be broken up with '_' for each new word. <br />
Ex) My_New_Folder <br />
