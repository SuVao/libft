# Libft

A personal implementation of a selection of standard C library functions, developed as a foundational systems-programming project.

## Overview

The project groups reusable C utilities into a static library. Implementations cover:

- **Character checks and conversion:** `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`, `ft_toupper`, `ft_tolower`.
- **Memory operations:** `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`, `ft_calloc`.
- **String operations:** length, search, comparison, duplication, concatenation, trimming, substring extraction, and splitting helpers.
- **Conversion and output:** `ft_atoi`, `ft_itoa`, and file-descriptor output functions.
- **Linked lists:** creation, insertion, traversal, mapping, deletion, and cleanup helpers.

The public declarations are collected in `libft.h`.

## Build

A C compiler and GNU Make are required.

```bash
make
```

The Makefile builds the static archive `libft.a`.

Useful targets:

```bash
make clean   # remove object files
make fclean  # remove object files and the library
make re      # rebuild from scratch
```

## Use in another project

Include the header and link the archive when compiling your application. For example:

```bash
cc -Wall -Wextra -Werror -I/path/to/libft main.c /path/to/libft/libft.a -o app
```

Adjust paths and additional source files to match the consuming project.

## Scope

This is an educational reimplementation. It is not intended to replace the system C library in production, and exact behaviour should be checked against each function's implementation and the target project's requirements.
