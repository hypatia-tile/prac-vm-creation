# 5. C development

Everything here runs in the VM.

## Install the tools

```console
dev@vm$ sudo apt install build-essential gdb valgrind clangd clang-format manpages-dev git
dev@vm$ gcc --version
```

| Package | Gives you |
|---|---|
| `build-essential` | `gcc`, `make` and the C library headers |
| `gdb` | a debugger |
| `valgrind` | a checker for memory mistakes and leaks |
| `clangd`, `clang-format` | editor support (completion, errors) and code formatting |
| `manpages-dev` | manuals for C functions: try `man 3 printf` |

## Build a program

```console
dev@vm$ mkdir ~/hello
dev@vm$ cd ~/hello
```

Create `main.c` (`nano` and `vim` are already there):

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int *numbers = malloc(3 * sizeof *numbers);
    if (numbers == NULL)
        return EXIT_FAILURE;

    for (int i = 0; i < 3; i++)
        numbers[i] = i * i;

    printf("last = %d\n", numbers[2]);
    free(numbers);
    return EXIT_SUCCESS;
}
```

And `Makefile`. The indented lines must start with a **Tab**, not spaces:

```make
CC = gcc
CFLAGS = -std=c17 -Wall -Wextra -g

hello: main.c
	$(CC) $(CFLAGS) -o $@ $<

.PHONY: clean
clean:
	rm -f hello
```

```console
dev@vm$ make
dev@vm$ ./hello
last = 4
```

`-Wall -Wextra` turns on useful warnings, and `-g` adds what the debugger needs.

## Look inside with the debugger

```console
dev@vm$ gdb ./hello
(gdb) break 13
(gdb) run
(gdb) print numbers[2]
(gdb) next
(gdb) quit
```

`print` shows `$1 = 4`, just before the program prints it.

## Catch a memory bug

In `main.c`, change `numbers[2]` to `numbers[3]`, which reads past the end of
the array. An ordinary build may well run without complaint. Build it with
checks instead:

```console
dev@vm$ gcc -g -fsanitize=address,undefined main.c -o bad
dev@vm$ ./bad
```

It stops with `heap-buffer-overflow` and names line 13. Change the line back,
then check the fixed program for leaks:

```console
dev@vm$ make
dev@vm$ valgrind --leak-check=full ./hello
```

It should end with `ERROR SUMMARY: 0 errors`.

Next: [Make it your own](06-make-it-your-own.md)
