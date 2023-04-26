This guide lays out the conventions for writing code in C# for our Unity projects.

# Type Definitions
All type declarations are in `PascalCase`

```c#
public class MyClassName
{
}
```

# Variables

## Member Variables
- All member variables of a class should be private.
- Private member variables of a class are prepended with `m_`.
- variables use `camelcase` formatting

```c#
public class MyClassName
{
  private int m_someMemberVariable;
}
```

### Unity Editable Member Variables
If you'd like your private member variable to be modifiable in the unity editor, mark the variable with `[SerializeField]`

```c#
public class CharacterMovement : MuffinFactoryBehaviour
{
  // the fastest we can move horizontally
  [SerializeField]
  private float m_velocityMaxHorizontal;
}
```

> Bonus: The unity editor understands the `m_` convention and automatically drops it to display a human readable name when displaying the variable.
> So `m_velocityMaxHorizontal` gets displayed as `Velocity Max Horizontal`

![Capture](https://user-images.githubusercontent.com/71674588/234448480-918e4ebf-0b5e-48ff-8e42-42d62ea4b310.JPG)

### Allowing Access to Member Variables
If you need to grant access to member variables, declare a public accessor directly below the variable.

```c#
public class SomeClass
{
  private bool m_someBool;
  public bool SomeBool { get => m_someBool; set => m_someBool = value; }
}
```

The above example allows `m_someBool` to be both readable and writable.

Example Usage:

```c#
object = new SomeClass;

// writable
object.SomeBool = true;

// readable
log(object.SomeBool);
```

If you would like to restrict access, just omit the methods you don't want to allow.

```c#
public class SomeClass
{
  private bool m_someBool;
  public bool SomeBool { get => m_someBool; } // m_someBool is now read-only
}
```

Example Usage:

```c#
object = new SomeClass;

// illegal - syntax error
object.SomeBool = true;

// readable
log(object.SomeBool);
```

## Local Variables
- Local variables use `camelCase` formatting
- Local variables have no prefix

```c#
public void SomeFunction
{
  float thisIsALocalVariable = 5.0f;
}
```

## Static Variables
- Static variables are prepended with `s_`

```c#
public static int s_thisIsAStaticVariable;
```

---

# Functions

- Function declarations use `PascalCase` formatting
- All function parameters use `camelCase` formatting

```c#
public void ThisIsAFunction(int thisIsAFunctionParameter)
{
}
```

## Static Functions
- Static functions are prepended with `S_`

```c#
public static bool S_ThisIsAStaticFunction()
{
}
```

## Generic Functions
- Generic types use`snake_case` formatting
- Exception: if the type is a simple built-in type like a `float` or an `int`, just use `T` as the type

```c#
public generic_return_type GenericAddFunction<generic_return_type, T>(T first, T second)
{
  first + second;
  return generic_return_type();
}
```

---

# General Syntax Conventions

## One-line Conditionals

- All if/for should use scope brackets, even if they are a single line

```c#
if(someVariable < 100)
{
  return;
}
```

## `using` Directives
The `using` directive is useful for qualifying a namespace to avoid typing, but it comes with the caveat of making it more likely to clash with another namespace's classes.

Thus, it is generally recommended to use them sparingly, and it is preferred to write fully qualified names more often.

Examples:

Not Preferred:
```c#
using CCE.UI;

var button = new Button;
```

Preferred:
```c#
var button = new CCE.UI.Button;
```

---
# Cheat Sheet
TLDR; here's a combined example as a quick reference to the above explanations

```c#
// Minimize the use of "using" if possible.
// Instead consider declaring inline.
// "System.GetType()" instead of "using System; GetType();"
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.InputSystem;


// all type definitions are "Pascal" case formatted
public class PlayerController : MonoBehaviour
{
    // all member variables are private
    // all member variables are "camelcase" formated
    // all member variables are prepended with m_
    // attributes like "SerializeField" are declared above the member variable
    [SerializeField]
    private int m_someInteger;
    
    // if public access is needed, declare a public "accessor" directly below the varible
    private bool m_thisIsABool;
    public bool ThisIsABool { get => m_thisIsABool; set => m_thisIsABool = value; }

    // all member function declarations are "PascalCase"
    // all function parameters are "camelCase"
    public void ThisIsAFunction(int thisIsAFunctionParam)
    {
        // all in scoped variables are "camelCase"
        float thisIsAScopeVarible = 69.0f;
        
        // all if/for/switch statements contain scope brackets {} even if only one line
        if(thisIsAScopeVarible < 100.0f)
        {
            return;
        }
    }
    
    // all static variables are prepended with "s_"
    public int s_thisIsAStaticVarible;
    
    // static functions are prepended with "S_"
    public static bool S_ThisIsAStaticFunction()
    {
    }
    
    // Generic types are "snake_case" or just "T" if a common type like int or float
    public generic_return_type GenericAddFunction<generic_return_type, T>(T first, T second)
    {
        first + second;
        return generic_return_type();
    }
}
```





