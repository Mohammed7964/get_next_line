<div align="center">

# 📄 get_next_line

**Read a file one line at a time, from any file descriptor, with any buffer size.**

![Language](https://img.shields.io/badge/language-C-blue?style=flat-square&logo=c)
![School](https://img.shields.io/badge/school-1337%20%7C%2042-black?style=flat-square)
![Norm](https://img.shields.io/badge/norminette-passing-success?style=flat-square)
![Bonus](https://img.shields.io/badge/bonus-included-brightgreen?style=flat-square)

</div>

---

## 📖 About

`get_next_line` is a function that returns the next line from a file descriptor each time it is called. It works on files, standard input, and anything else `read()` can read from.

```c
char *get_next_line(int fd);
```

- Returns the line it read, **including** the `\n` (the last line of a file may have no `\n`)
- Returns `NULL` when there is nothing left to read, or when an error happens
- The caller must `free()` each returned line

The project covers:
- **Static variables**, which keep their value between function calls
- Reading with `read()` through a buffer of a fixed size (`BUFFER_SIZE`)
- Careful memory management with no leaks

---

## 🧩 How it works

`read()` returns a fixed number of bytes, which rarely ends exactly at the end of a line. The function keeps the extra bytes in a static variable called `text` and uses them on the next call.

```
              ┌────────────────────────────────────────────┐
 call ──────► │ 1. creat_text       read BUFFER_SIZE bytes │
              │                     at a time and join them│
              │                     to `text` until it     │
              │                     contains '\n' or EOF   │
              │ 2. get_current_line copy everything up to  │
              │                     and including '\n'     │
              │ 3. next_list        keep only what is left │
              │                     after '\n' in `text`   │
              └────────────────────────────────────────────┘
                                    │
                                    ▼
                            returns the line
```

---

## ⭐ Bonus

| | Mandatory | Bonus |
|---|---|---|
| Files | `get_next_line.c` · `get_next_line_utils.c` · `get_next_line.h` | `*_bonus.c` · `get_next_line_bonus.h` |
| Static variable | One `static char *text` | One per file descriptor: `static char *text[10240]` |
| Several fds at once | ❌ | ✅ Read from several files in turn without losing your place in any of them |

---

## ⚙️ Build and usage

There is no Makefile. You compile the files together with your own `main`. Set `BUFFER_SIZE` with `-D` (the default is `10`).

```c
#include "get_next_line.h"
#include <fcntl.h>
#include <stdio.h>

int main(void)
{
    int     fd;
    char    *line;

    fd = open("file.txt", O_RDONLY);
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
git clone https://github.com/Mohammed7964/get_next_line.git
cd get_next_line

# Mandatory
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 main.c get_next_line.c get_next_line_utils.c

# Bonus (several file descriptors)
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 main.c get_next_line_bonus.c get_next_line_utils_bonus.c
```

Both versions were tested with `BUFFER_SIZE` set to `1`, `42` and `9999`.

---

<div align="center">

Made by **mel-badd** at **1337 Khouribga** 🇲🇦

</div>
