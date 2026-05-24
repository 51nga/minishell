# Shell Implementation

A custom POSIX-compliant shell built in C, demonstrating low-level system programming, process management, and command-line interface design.

## 📋 Overview

This project implements a functional shell interpreter that mimics the behavior of Unix/Linux shells (bash, zsh). It handles command parsing, execution, built-in commands, pipes, redirections, and environment variable management.

## ✨ Features

### Core Functionality
- ✅ Command execution (external programs and built-in commands)
- ✅ Pipe support (`|`) - connect multiple commands
- ✅ Input/Output redirection (`>`, `<`, `>>`)
- ✅ Command parsing and tokenization
- ✅ Environment variable expansion (`$VAR`)
- ✅ Signal handling (Ctrl+C, Ctrl+D)
- ✅ History management

### Built-in Commands
- `echo` - Print text
- `cd` - Change directory
- `pwd` - Print working directory
- `export` - Set environment variables
- `unset` - Remove variables
- `env` - Display environment
- `exit` - Exit the shell
- `history` - Show command history

## 🛠️ Technologies & Skills

- **Language:** C
- **System Calls:** fork(), exec(), dup2(), pipe(), wait()
- **Concepts:** Process management, file descriptors, signal handling, parsing

## 📁 Project Structure

```
minishell/
├── README.md
├── Makefile
├── src/
│   ├── main.c           # Entry point
│   ├── parser.c         # Command parsing logic
│   ├── executor.c       # Command execution
│   ├── builtins.c       # Built-in command implementations
│   └── utils.c          # Helper functions
├── includes/
│   └── minishell.h      # Header definitions
└── obj/                 # Compiled object files
```

## 🚀 Getting Started

### Prerequisites
- GCC or Clang compiler
- Linux/Unix environment (macOS, Linux, WSL)
- Make

### Build
```bash
make
```

### Run
```bash
./minishell
```

### Example Usage
```bash
$ ./minishell
minishell> ls -la
minishell> pwd
minishell> echo "Hello, World!"
minishell> cd /tmp && pwd
minishell> cat file.txt | grep "pattern"
minishell> export MY_VAR="value"
minishell> echo $MY_VAR
minishell> exit
```

## 🔧 Compilation Flags

The Makefile includes optimization and debugging flags:
```bash
-Wall      # All warnings
-Wextra    # Extra warnings
-g         # Debug symbols
-O2        # Optimization
```

## 📚 Learning Outcomes

This project demonstrates proficiency in:
- Low-level C programming
- POSIX system calls and APIs
- Process and file descriptor management
- Signal handling and asynchronous programming
- Memory management and resource cleanup
- Parser and tokenizer design

## 🔍 Key Implementation Details

### Process Management
- Uses `fork()` to create child processes
- Implements `exec()` family for command execution
- Manages process states with `wait()`

### I/O Redirection
- Manipulates file descriptors using `dup2()`
- Supports input (`<`) and output (`>`, `>>`) redirection

### Pipes
- Implements FIFO pipes for inter-process communication
- Chains multiple commands seamlessly

## 📝 Notes

- This is an educational project demonstrating shell internals
- Not intended for production use
- Designed to be compatible with POSIX standards

## 🎓 Course/Project Context

This project was developed as part of systems programming coursework, focusing on:
- Operating systems fundamentals
- Process management
- System-level programming in C

## 📄 License

This project is provided as-is for educational purposes.

## 👤 Author

**ZurdiGonzi**  
GitHub: [@ZurdiGonzi](https://github.com/ZurdiGonzi)

---

**Feel free to explore, learn, and provide feedback!** 🎯
