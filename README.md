# get_next_line

> A function that reads a file (or any file descriptor) line by line, one call at a time — a 1337 (42 Network) project about buffers and static memory.

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![1337](https://img.shields.io/badge/1337-42%20Network-000000?style=flat-square)

## Overview

`get_next_line` returns the next line from a file descriptor on each call, including the terminating `\n`, and `NULL` when there's nothing left to read. The real challenge is that `read()` returns arbitrary chunks of `BUFFER_SIZE` bytes, not lines — so the function must **buffer leftover data between calls using a `static` variable**, stitch chunks together, and hand back exactly one line at a time without losing or duplicating anything.

## Features

- Reads **one line per call**, with the trailing newline, until EOF.
- Works for any `BUFFER_SIZE` (set at compile time) — from 1 byte to large buffers.
- Handles files, standard input, and other file descriptors.
- **Bonus:** manages **multiple file descriptors simultaneously**, keeping a separate buffer per fd so interleaved reads don't mix up.

## Build & use

`BUFFER_SIZE` is passed as a compile flag:
```c
#include "get_next_line.h"
#include <fcntl.h>
#include <stdio.h>

int main(void)
{
    int   fd = open("file.txt", O_RDONLY);
    char *line;

    while ((line = get_next_line(fd)) != NULL)
    {
        printf("%s", line);
        free(line);
    }
    close(fd);
    return (0);
}
```
```bash
# mandatory
cc -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c -o gnl

# bonus (multiple fds)
cc -D BUFFER_SIZE=42 get_next_line_bonus.c get_next_line_utils_bonus.c main.c -o gnl_bonus
```

## What I learned

- Using **`static` variables** to persist state between function calls.
- **Buffered reading** — turning raw `read()` chunks into clean lines.
- Careful memory handling (no leaks) across repeated calls.
- Designing for an arbitrary, compile-time `BUFFER_SIZE` and multiple fds.

## Tech

`C` · `read()` · `static memory` · `Make`-free (compile flags)

---

**Author:** Mouhcine Anter
[LinkedIn](https://www.linkedin.com/in/mouhcine-anter-bb9b712b6/) · [GitHub](https://github.com/mouhcine-anter)

<sub>Built as part of the 1337 (42 Network) curriculum.</sub>
