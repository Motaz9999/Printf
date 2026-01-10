
# 🖨️ ft_printf - Reimplementing printf

<div align="center">

![42 School Badge](https://img.shields.io/badge/42-ft__printf-blue)
![Language](https://img.shields.io/badge/language-C-orange)
![Grade](https://img.shields.io/badge/grade-100%2F100-brightgreen)

</div>

## 📋 About The Project

**ft_printf** is a project from the 42 school curriculum where you recreate the famous `printf()` function from the C standard library. This project introduces you to **variadic functions** and teaches you how to handle variable numbers of arguments with different types.

Understanding printf is crucial because:
- It's one of the most versatile functions in C
- It teaches format specifiers and type conversions
- It demonstrates the power of variadic arguments
- It's used extensively in debugging and output formatting

## 🎯 Project Purpose

The purpose of ft_printf is to:
- Recreate the behavior of the original `printf()` function
- Handle multiple format specifiers (`%c`, `%s`, `%d`, `%x`, etc.)
- Learn about variadic arguments (`va_list`, `va_start`, `va_arg`, `va_end`)
- Implement a "dispatcher" using function pointers
- Practice parsing and formatting output

## 📝 What I Learned

Through this project, I gained expertise in:

### Core Concepts
- **Variadic Functions**: Functions that accept variable numbers of arguments
- **Format Specifiers**: Understanding how `%d`, `%s`, `%x`, etc. work
- **Type Conversions**: Converting different types to strings
- **Function Pointers**: Creating a dispatcher/router pattern
- **ASCII & Number Systems**: Working with decimal, hexadecimal, binary

### Advanced Techniques
- **Buffer Management**: Optional buffering for efficiency
- **Return Value Handling**: Tracking total characters printed
- **Parsing**: Breaking down format strings
- **Structures**: Organizing flags, width, and precision data
- **Base Conversions**: Converting numbers to different bases

### Practical Skills
- Writing modular, extensible code
- Handling edge cases gracefully
- Creating a reusable utility for future projects
- Understanding the printf "magic" under the hood

## 🛠️ Function Prototype

```c
int ft_printf(const char *format, ...);
```

### Return Value
- Number of characters printed
- -1 on error

## 🎨 Supported Conversions

My ft_printf handles the following format specifiers:

| Specifier | Description | Example |
|-----------|-------------|---------|
| `%c` | Single character | `ft_printf("%c", 'A')` → `A` |
| `%s` | String | `ft_printf("%s", "Hello")` → `Hello` |
| `%p` | Pointer address | `ft_printf("%p", ptr)` → `0x7fff5fbff8a0` |
| `%d` | Signed decimal integer | `ft_printf("%d", -42)` → `-42` |
| `%i` | Signed decimal integer | `ft_printf("%i", 42)` → `42` |
| `%u` | Unsigned decimal integer | `ft_printf("%u", 42)` → `42` |
| `%x` | Hexadecimal lowercase | `ft_printf("%x", 255)` → `ff` |
| `%X` | Hexadecimal uppercase | `ft_printf("%X", 255)` → `FF` |
| `%%` | Percent sign | `ft_printf("%%")` → `%` |

## 🚀 How to Use

### Compilation

Clone the repository and compile:

```bash
git clone https://github.com/Motaz9999/Printf.git
cd Printf
make
```

This creates a `libftprintf.a` library.

### Make Commands

```bash
make        # Compile the library
make clean  # Remove object files
make fclean # Remove object files and library
make re     # Recompile everything
```

### Using in Your Projects

**Method 1: Link the library**
```bash
gcc -Wall -Wextra -Werror your_program.c -L. -lftprintf -o your_program
```

**Method 2: Compile with the library**
```bash
gcc -Wall -Wextra -Werror your_program.c libftprintf.a -o your_program
```

### Example Usage

```c
#include "ft_printf.h"

int main(void)
{
    int count;
    
    // Basic string and character
    ft_printf("Hello, %s!\n", "42");
    
    // Numbers in different formats
    ft_printf("Decimal: %d\n", 42);
    ft_printf("Hex (lower): %x\n", 255);
    ft_printf("Hex (upper): %X\n", 255);
    ft_printf("Unsigned: %u\n", 4294967295U);
    
    // Pointer
    int x = 42;
    ft_printf("Address: %p\n", &x);
    
    // Return value
    count = ft_printf("This string has %d characters\n", 24);
    ft_printf("Printed %d characters\n", count);
    
    // Percent sign
    ft_printf("100%% complete\n");
    
    return (0);
}
```

**Output:**
```
Hello, 42!
Decimal: 42
Hex (lower): ff
Hex (upper): FF
Unsigned: 4294967295
Address: 0x7ffeeb3b8a3c
This string has 24 characters
Printed 33 characters
100% complete
```

## 📁 Project Structure

```
ft_printf/
├── Makefile
├── ft_printf.h           # Header file
├── ft_printf.c           # Main function
├── ft_print_char.c       # Handle %c
├── ft_print_str.c        # Handle %s
├── ft_print_ptr.c        # Handle %p
├── ft_print_nbr.c        # Handle %d, %i
├── ft_print_unsigned.c   # Handle %u
├── ft_print_hex.c        # Handle %x, %X
├── ft_utils.c            # Helper functions
└── README.md
```

## 🔧 Implementation Details

### Variadic Functions

The magic of printf lies in variadic arguments:

```c
#include <stdarg.h>

int ft_printf(const char *format, ...)
{
    va_list args;
    int count;
    
    va_start(args, format);  // Initialize the argument list
    count = parse_format(format, args);
    va_end(args);            // Clean up
    
    return (count);
}
```

### The Dispatcher Pattern

Using function pointers to route to the correct handler:

```c
int handle_conversion(char c, va_list args)
{
    if (c == 'c')
        return (ft_print_char(va_arg(args, int)));
    else if (c == 's')
        return (ft_print_str(va_arg(args, char *)));
    else if (c == 'd' || c == 'i')
        return (ft_print_nbr(va_arg(args, int)));
    // ... more conversions
}
```

### Handling Different Types

**Character:**
```c
int ft_print_char(int c)
{
    write(1, &c, 1);
    return (1);
}
```

**String:**
```c
int ft_print_str(char *s)
{
    int i;
    
    if (!s)
        s = "(null)";
    i = 0;
    while (s[i])
        write(1, &s[i++], 1);
    return (i);
}
```

**Hexadecimal:**
```c
int ft_print_hex(unsigned int n, int uppercase)
{
    char *base;
    int count;
    
    if (uppercase)
        base = "0123456789ABCDEF";
    else
        base = "0123456789abcdef";
    
    count = 0;
    if (n >= 16)
        count += ft_print_hex(n / 16, uppercase);
    write(1, &base[n % 16], 1);
    return (count + 1);
}
```

## 🧪 Testing

### Manual Testing

```c
#include "ft_printf.h"
#include <stdio.h>

int main(void)
{
    int ft_ret, std_ret;
    
    // Compare with standard printf
    ft_ret = ft_printf("ft : %d %s %x\n", 42, "test", 255);
    std_ret = printf("std: %d %s %x\n", 42, "test", 255);
    
    ft_printf("ft_printf returned: %d\n", ft_ret);
    printf("printf returned: %d\n", std_ret);
    
    return (0);
}
```

### Test Cases

```c
// Edge cases to test
ft_printf("%s", NULL);           // Should print "(null)"
ft_printf("%d", INT_MIN);        // -2147483648
ft_printf("%d", INT_MAX);        // 2147483647
ft_printf("%u", UINT_MAX);       // 4294967295
ft_printf("%x", 0);              // 0
ft_printf("%p", NULL);           // 0x0 or (nil)
ft_printf("%%");                 // %
ft_printf("");                   // Empty string
```

### Recommended Testers

- [Tripouille/printfTester](https://github.com/Tripouille/printfTester)
- [paulo-santana/ft_printf_tester](https://github.com/paulo-santana/ft_printf_tester)

## 💡 Key Insights

### Understanding va_arg

```c
va_list args;
va_start(args, format);

int i = va_arg(args, int);        // Get next int
char *s = va_arg(args, char *);   // Get next string
double d = va_arg(args, double);  // Get next double

va_end(args);
```

### Return Value Management

Track every character printed:
```c
int total = 0;
total += ft_print_char('A');     // +1
total += ft_print_str("Hello");  // +5
total += ft_print_nbr(42);       // +2
return (total);                  // 8
```

### The Percent Sign Edge Case

```c
if (*format == '%')
{
    if (*(format + 1) == '%')
    {
        write(1, "%", 1);
        return (1);
    }
    // Handle other conversions
}
```

## ⚠️ Common Pitfalls

1. **Forgetting va_end()**: Always clean up variadic arguments
2. **Type Mismatches**: Using wrong type with va_arg causes undefined behavior
3. **NULL Strings**: Remember to handle `%s` with NULL pointer
4. **Return Value**: Must return total characters printed, not written
5. **Integer Overflow**: INT_MIN absolute value causes overflow

## 🎓 What Makes This Project Valuable

- **Foundation for Future Projects**: You'll use ft_printf in many upcoming projects
- **Understanding C Internals**: Deep dive into how printf works
- **Variadic Arguments**: Critical concept for advanced C programming
- **Code Organization**: Practice writing clean, modular code
- **Problem Solving**: Many edge cases to handle correctly

## 👤 Author

**Motaz**
- GitHub: [@Motaz9999](https://github.com/Motaz9999)
- Intra: @moodeh

---

<div align="center">

**⭐ Sorting is easy. Sorting efficiently is an art.**

Made at 42 School

</div>