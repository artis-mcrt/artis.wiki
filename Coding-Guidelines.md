These guidelines are intended to prevent bugs and increase the readability of the code to other users (and your future self).
# Minimize variable scope
A variable is accessible to some part of the code (the scope) that depends on where it is declared. Minimizing a variable's scope means reducing the number of lines of code that can alter its value, which makes it easier for the programmer (and the compiler) to correctly reason about what the variable contains as the program runs. This is especially important when working on a multithreaded code. Globally-scoped variables (declared inside a header file) are accessible from anywhere in the program, and should be avoided where possible. Variables declared in a source file (outside of any functions) will have file scope, while variables declared inside a C++ block between { and } will exist only within their enclosing block.

For example, the following code:
```cpp
for (int upperion = 0; upperion < nions; upperion++)
{
  printout("upperion = %d", upperion);
}

int lowerion = 3;
printout("lowerion = %d", upperion);  // syntax error: ion is out of scope here
```
could be improved by reducing the scope of upperion:
```cpp
int ion;

for (upperion = 0; upperion < nions; upperion++)
{
  printout("upperion = %d", upperion);
}

int lowerion = 3;
printout("lowerion = %d", upperion);  // logical error but valid syntax
```

Not only do we eliminate an extra line of code, but the logical error on the last line (using upperion instead of lowerion) is now a syntax error that the compiler will detect and then abort the compilation. With fewer variables available to any line of code, the chance of accidentally using an incorrect one that affects a running simulation is reduced.

# Use assertions
Assertions will crash the code at runtime if a certain conditions is not true, which is far better than the simulation continuing to run while silently producing nonsense output. Typically useful conditions are things like an ion/element/cell index being beween zero and the maximum valid index, and physical quantities having a finite value and not being negative. In ARTIS, we define two types of assertions, assert_always() and assert_testmodeonly(). assert_always() should be used for non-performance critical code, such as startup routines, and once-per timestep operations. assert_testmodeonly() can be used anywhere in the code (such as packet propagation) without slowing down real simulations, as they are only checked when the testmode is enabled (such as GitHub actions automated tests).

