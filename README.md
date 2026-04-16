*This project has been created as part of the 42 curriculum by jcrochet.*

<div align="center">

<h1>🖨️ FT_PRINTF</h1>

**Reimplementing printf — variadic functions in C**

[![42 School](https://img.shields.io/badge/42-School-000000?style=flat-square&logo=42)](https://42.fr)
[![Language](https://img.shields.io/badge/Language-C-blue?style=flat-square&logo=c)](https://en.wikipedia.org/wiki/C_(programming_language))
[![Norm](https://img.shields.io/badge/Norm-v3-brightgreen?style=flat-square)](https://github.com/42School/norminette)

</div>

---

## 📖 Description

**ft_printf** is a 42 School project that reimplements the standard `printf` function from scratch. The goal is to understand variadic functions — functions that accept a variable number of arguments — and to build a robust, reusable formatter that will be used in all subsequent 42 projects.

The implementation handles all mandatory conversion specifiers and returns the total number of characters written, matching the behavior of the original `printf`.

---

## ✍️ Prototype

```c
int ft_printf(const char *format, ...);
```

Returns the total number of characters written to stdout — identical behavior to the libc `printf`.

---

## 🔣 Supported conversions

| Specifier | Description |
|---|---|
| `%c` | Prints a single character |
| `%s` | Prints a string (`(null)` if pointer is NULL) |
| `%p` | Prints a pointer address in hex with `0x` prefix (`(nil)` if NULL) |
| `%d` | Prints a signed decimal integer |
| `%i` | Prints a signed integer (identical to `%d`) |
| `%u` | Prints an unsigned decimal integer |
| `%x` | Prints an unsigned integer in lowercase hexadecimal |
| `%X` | Prints an unsigned integer in uppercase hexadecimal |
| `%%` | Prints a literal `%` character |

---

## ⚙️ How it works

`ft_printf` scans the format string character by character. When it encounters a `%`, it reads the next character and dispatches to the matching conversion function via `ft_convert`. Every output function returns the number of bytes it wrote, which are accumulated into the final return value.

```
"%d items cost %s\n"
     │              └──► ft_putstr()
     └──► ft_putnbr()

ft_printf returns: sum of all characters written
```

All numeric conversions are implemented **recursively** — dividing by the base to reach the most significant digit first, writing each digit on the way back up the call stack, with no intermediate buffer needed.

---

## 🗂️ Files

| File | Description |
|---|---|
| `ft_printf.c` | Entry point — format string parser and `ft_convert` dispatcher |
| `ft_utils.c` | `ft_putchar`, `ft_putstr`, `ft_putnbr`, `ft_putunsignnbr`, `ft_puthex_lower` |
| `ft_utils_2.c` | `ft_puthex_upper`, `ft_putptr` |
| `ft_printf.h` | Header — includes and function prototypes |
| `Makefile` | Builds `libftprintf.a` |

---

## 🔧 Instructions

```bash
# Clone the repository
git clone https://github.com/<your-username>/ft_printf.git
cd ft_printf

# Compile into a static library
make

# Clean object files
make clean

# Full clean (removes libftprintf.a)
make fclean

# Rebuild from scratch
make re
```

Link the library to your project:

```bash
cc your_file.c -L. -lftprintf -o your_program
```

---

## 🧮 Technical Highlights

**Recursive digit printing** — instead of converting numbers to strings first, each numeric function recurses on `n / base` then writes `n % base` on the way back up. This prints digits in the correct order without any intermediate allocation.

**`ft_putptr` prefix handling** — the `0x` prefix is written exactly once by passing a flag through recursive calls (`int i`), avoiding a wrapper function while keeping the recursion clean.

**NULL safety** — `ft_putstr` prints `(null)` for NULL string pointers and `ft_putptr` prints `(nil)` for NULL pointer values, matching standard `printf` behavior on Linux.

---

## 📚 Resources

- [`printf` man page](https://man7.org/linux/man-pages/man3/printf.3.html)
- [Variadic functions in C — cppreference](https://en.cppreference.com/w/c/variadic)
- [`stdarg.h` — va_list, va_start, va_arg, va_end](https://en.cppreference.com/w/c/variadic/va_arg)

**AI usage:** AI was used exclusively for README writing and formatting. All source code was written manually without AI assistance, in compliance with the 42 AI policy for foundational projects.

---

<div align="center">

Made with ☕ at [42 Paris](https://42.fr) — **jcrochet**

</div>
