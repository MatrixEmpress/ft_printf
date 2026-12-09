*This project has been created as part of the 42 curriculum by nmoujahi.*

# ft_printf

## Description

The ft_printf project consists of recreating the standard C printf()
function.

The objective is to understand variadic functions in C and learn how
to handle a variable number of arguments using va_list, va_start,
va_arg and va_end.

The library supports the following conversions:

- %c: Print a character.
- %s: Print a string.
- %p: Print a pointer in hexadecimal.
- %d: Print a decimal number.
- %i: Print an integer.
- %u: Print an unsigned decimal number.
- %x: Print a lowercase hexadecimal number.
- %X: Print an uppercase hexadecimal number.
- %%: Print a percent sign.

## Instructions

Compile the library:

    make

Remove object files:

    make clean

Remove all generated files:

    make fclean

Recompile everything:

    make re

The compilation generates libftprintf.a.

To use the library:

    cc -Wall -Wextra -Werror   main.c libftprintf.a -o test

Include the header:

    #include "ft_printf.h"

## Algorithm and Data Structure

The implementation uses a sequential parsing algorithm.

The format string is read character by character.

When a normal character is encountered, it is printed directly.

When the '%' character is encountered, the next character is
checked to identify the requested conversion.

A variadic argument list (va_list) is used to retrieve the
corresponding argument.

Recursive functions are used to print decimal and hexadecimal
numbers digit by digit.

No additional data structure or dynamic memory allocation is needed.

## Resources

- printf documentation: 
https://documentation.help/C-Cpp-Reference/printf.html
- C variadic functions: 
https://en.cppreference.com/c/variadic
- GNU C Library documentation: 
https://sourceware.org/glibc/manual/latest/html_mono/libc.html

## AI usage:

AI was used as a learning assistant to understand variadic functions.


## Author

**Login:** [nmoujahi]

**School:** 1337 — 42 Network

**Project:** ft_printf