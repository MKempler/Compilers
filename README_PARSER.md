# Parser - Project 2

This is the original stage write-up for the parser. The project-level overview and current end-to-end instructions are in [README.md](README.md).

## Setup

```bash
cd src
javac *.java
java Compiler ../test/<input_file>
```

## Test files

- `test1.txt`: Compact input exercising keyword recognition and parser diagnostics
- `test2.txt`: Operators, identifiers, and numbers outside a valid program structure
- `test3.txt`: Error case with an unterminated string
- `test4.txt`: Complex input with nested expressions, control structures, and intentional errors
- `test5.txt`: Multiple small programs testing print, variables, and if statements
- `test6.txt`: Multiple programs with comments, invalid identifiers, and an unterminated comment
- `test7.txt`: Empty blocks
- `test8.txt`: Nested blocks with if/while statements

### Test results

The suite contains both successful programs and intentional failure cases. The driver reports lexer and parser diagnostics for the invalid inputs; it is not an automated assertion-based test runner.

## Project 2 Reflection

Building the parser was really interesting. It was cool building on top of the lexer from Project 1. The recursive-descent approach worked well because each grammar rule mapped to a method in the parser. My incremental approach worked well: I started with a basic program structure, then added the parser methods one by one.

The most difficult part was handling boolean expressions with operators, but breaking them down into smaller pieces made it better.

I found this project easier than Project 1. Once I had the core of the `CSTNode` file and the helper functions in the parser, adding each grammar rule was mostly incremental and intuitive.

## AI usage

### Tool used: Claude | Model: 3.7-Sonnet

#### How I used it for development

- Guidance on implementing recursive-descent parsing techniques
- Help with understanding how to build and structure the CST
- Guidance on best practices for code structure and layout
- Assistance with debugging parsing issues, especially with nested expressions
- Ideas for test cases to validate each grammar rule

#### My takeaway

- I made sure I completely understood anything the AI gave me before putting it in my code, and made it my own.
- I struggled with the `CSTNode` file, but Claude helped me understand how to build it.
- It was most useful for debugging issues and providing ideas for testing.

#### What AI still struggles with

- It often suggests overly complex solutions when simpler, more efficient choices exist.
- When I gave it examples from the class grammar, it would sometimes ignore them and suggest more general ideas.
- It also made incorrect assumptions about how the lexer handled things.
