# Step 2
CMakeLang has a few quirks
## 1. Unquoted identifiers are usually recognized as literal strings 
For example, `MyVar` will be recognized as the string `"MyVar"`, unless brace expansion is used, `${MyVar}`
- note that some commands possibly have auto-dereferecing behaviour (eg. `if`, `while`, etc)

## 2. Quotes are needed for variable safety
- for lists
Behind the scenes CMakeLang arrays are semi-colon separated strings. 
Hence, when your type is a list, and things are left unquoted, then the semi-colon is treated as a string character rather than an array. 
So unquoted variables containing `;` will be split into multiple arguments
- for empty strings 
If the variable evaluates to an empty string, then nothing when called, creating an exception
- for strings with white-space charaters
Like with lists, if there is a white space character, then it will be treated like multiple arguments

## 3. What gets passed into functions could be variable names
Say I run the following:
```cmake
set(items "a" "b")
FuncAppend(items "c")
```
Here `items` is not called. And thus the variable name is the only thing passed through.
Hence within the function definiton
```cmake
function(FuncAppend ListVar Value)
  MacroAppend(${ListVar} "${Value}")
  set(${ListVar} "${${ListVar}}" PARENT_SCOPE)
endfunction()
```
the `set` command unpacks twice. 
The first time is to find the parent's variable name, `items`.
The second time is to get the value of the parent's

## 4. Functions can accept variadic arguments and the function definition does not need to include all parameters
Take the following for example
```cmake
function(FilterFoo OutList)
    ...
endfunction()

function(OutList ${InList})
```
In this case, even though a parameter for InList has not been defined, this is still legal.
`ARGV0`, `ARGV1`, ..., `ARGN` are predefined parameters for functions, where `ARGV0` is the first argument and `ARGN` is a list of arguments.
Hence in the case above, the programmer would use `ARGN`

# Step 0
The command

```bash
cmake -B build
```

did not work and gave me the error

```
CMake Error at CMakeLists.txt:3 (project):

Running


'nmake' '-?'


failed with:


no such file or directory



CMake Error: CMAKE_C_COMPILER not set, after EnableLanguage

CMake Error: CMAKE_CXX_COMPILER not set, after EnableLanguage

-- Configuring incomplete, errors occurred!
```

The reason behind this error is that `cmake` tried to use the default generator, `nmake`, but it wasn't installed on my shell. 
So I used the `G` flag to specify the generator that was installed - in this case `MinGW Makefiles`

```bash
cmake -B build -G "MinGW Makefiles"
```

To avoid this problem in the future, I added the following code to `~/.bashrc`

```bash
export CMAKE_GENERATOR="MinGW Makefiles"
```

Now I can run the following to build files
```bash
cmake -B build
```

Then run the command to create the executable 
```bash
cmake --build build
```
