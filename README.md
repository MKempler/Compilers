# Compilers

A Java compiler for a small teaching language, built in four stages from lexical analysis to a 6502a-style machine-code image.

**This checkout:** `Lexer` is the phase 1 snapshot. It contains the lexer and its driver, not the later stages. The full compiler lives on the [CodeGeneration branch](https://github.com/MKempler/Compilers/tree/CodeGeneration). The pipeline and end-to-end output below were verified there; see [Run this Lexer branch](#run-this-lexer-branch) for the command that runs only this checkout.

## Source language

Programs are made of nested blocks, declarations, assignments, printing, conditionals, and loops. Statements do not end with semicolons. A `$` marks the end of a program, and several programs can be placed in one input file.

### Grammar summary

The complete parser on `CodeGeneration` implements the following grammar, with `statement*` meaning zero or more statements:

```text
program            ::= block "$"
block              ::= "{" statement* "}"
statement          ::= block | declaration | assignment | print | if | while
declaration        ::= ("int" | "string" | "boolean") identifier
assignment         ::= identifier "=" expression
print              ::= "print" "(" expression ")"
if                 ::= "if" boolean-condition block
while              ::= "while" boolean-condition block
boolean-condition  ::= boolean-literal
                     | "(" expression ("==" | "!=") expression ")"
expression         ::= identifier | integer-expression | string-literal
                     | boolean-literal | boolean-condition
integer-expression ::= number [ "+" expression ]
boolean-literal    ::= "true" | "false"
```

Lexical rules are deliberately restrictive:

- Identifiers are single lowercase letters. Keywords are `print`, `while`, `if`, `int`, `string`, `boolean`, `true`, and `false`.
- Numbers are decimal digit sequences. Strings contain lowercase letters and spaces only; uppercase letters and digits in strings are errors.
- `/* ... */` comments are skipped. An unterminated comment produces a warning.
- Tokens carry their lexeme and line/column position. The lexer also recognizes `{`, `}`, `(`, `)`, `=`, `==`, `!=`, `+`, quotes, and `$`.

Example:

```text
{
  int x
  x = 42
  print(x)
}$
```

## Pipeline

```text
source file
    |
    v
Lexer
    | tokens: type, lexeme, line, column
    v
Parser
    | concrete syntax tree (CST)
    v
ASTBuilder
    | abstract syntax tree (AST)
    v
SemanticAnalyzer
    | scoped symbol table, semantic errors and warnings
    v
CodeGenerator
    | 256-byte 6502a-style hexadecimal memory image
    v
standard output
```

1. **Lexer.** Reads characters and emits tokens. Invalid characters, malformed numbers, and unterminated strings are reported as lexer errors. Unterminated comments and a missing final `$` produce warnings. A lexer error prevents parsing for that program.
2. **Parser.** Uses recursive descent, with methods corresponding to grammar productions. It prints a CST when parsing succeeds. Syntax errors identify the offending token and line; a parser error prevents AST construction.
3. **Semantic analysis.** `ASTBuilder` removes punctuation and other concrete syntax detail, then `SemanticAnalyzer` checks declarations, nested scopes, assignments, conditions, and expression types. It reports undeclared variables, same-scope redeclarations, and type mismatches as errors. Unused variables and possible use before initialization are warnings. Warnings do not prevent code generation; semantic errors do.
4. **Code generation.** Walks the AST and emits 6502-style instructions plus the custom `FF` system-call instruction. User variables start at address `0xC0`; temporary locations are used for expression evaluation. String literals are deduplicated and placed after the instruction bytes. Branch placeholders are resolved in a second pass. The driver prints a 256-byte image in rows of eight bytes.

The full driver processes each `$`-terminated program independently and prints final counts for lexer, parser, and semantic diagnostics. The Lexer-only driver stops after tokenization and prints its own counts.

## End-to-end example

This is `test/test1.txt` on the `CodeGeneration` branch. The following output was captured from an actual run with OpenJDK 21.0.2. The driver is verbose; method-level trace lines are omitted below, while the token stream, trees, symbol table, and memory image are retained.

Input:

```text
{
  int x
  x = 42
  print(x)
}$
```

### Lexer output

```text
INFO  Lexer - Lexing program 1...
DEBUG Lexer - OPEN_BLOCK [ { ] found at (1:1)
DEBUG Lexer - I_TYPE [ int ] found at (2:3)
DEBUG Lexer - ID [ x ] found at (2:7)
DEBUG Lexer - ID [ x ] found at (3:3)
DEBUG Lexer - ASSIGN_OP [ = ] found at (3:5)
DEBUG Lexer - NUMBER [ 42 ] found at (3:7)
DEBUG Lexer - PRINT [ print ] found at (4:3)
DEBUG Lexer - LPAREN [ ( ] found at (4:8)
DEBUG Lexer - ID [ x ] found at (4:9)
DEBUG Lexer - RPAREN [ ) ] found at (4:10)
DEBUG Lexer - CLOSE_BLOCK [ } ] found at (5:1)
DEBUG Lexer - EOP [ $ ] found at (5:2)
INFO  Lexer - The Lexer finished with 0 errors and 0 warnings
```

### Parser output and CST

```text
PARSER: Parse completed successfully
CST for program 1...
<Program>
-<Block>
--[{]
--<Statement List>
---<Statement>
----<Variable Declaration>
-----[int]
-----<Identifier>
------[x]
---<Statement>
----<Assignment Statement>
-----<Identifier>
------[x]
-----[=]
-----<Expression>
------<Integer Expression>
-------[42]
---<Statement>
----<Print Statement>
-----[print]
-----[(]
-----<Expression>
------<Identifier>
-------[x]
-----[)]
--[}]
-[$]
```

### AST and semantic analysis

```text
AST for program 1...
< BLOCK >
--< Variable_Declaration >
----[ int ]
----[ x ]
--< Assignment_Statement >
----[ x ]
----< Expression >
------[ 42 ]
--< Print_Statement >
----[ x ]
SEMANTIC: Analysis completed successfully

Symbol Table
------------------------
Name	Type	Scope	Line
------------------------
x	int	1	2
------------------------
```

### Generated 6502a hexadecimal image

```text
6502a Machine Code - 256-byte Memory Image:
--------------------------------
A9 2A 8D C0 00 AD C0 00
8D DD 00 AC DD 00 A2 01
FF 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
--------------------------------
Total generated bytes: 18
Total memory size: 256 bytes
```

The run ended with these counts:

```text
Total Programs: 1
Total Lexer Errors: 0
Total Lexer Warnings: 0
Total Parser Errors: 0
Total Semantic Errors: 0
Total Semantic Warnings: 0
Total Errors: 0
Total Warnings: 0
```

### Diagnostics from the CodeGeneration sample suite

The following are also captured output from `CodeGeneration`, not mock examples. `test12.txt` has a syntax error:

```text
PARSER: ERROR: Expected opening parenthesis '(' got [ID] with value 'a' on line 2
PARSER: ERROR: Expected assignment operator (=) got [CLOSE_BLOCK] with value '}' on line 3
PARSER: Parse failed with 2 error(s)
CST for program 1: Skipped due to PARSER error(s).
```

`test13.txt` parses but uses an undeclared variable:

```text
SEMANTIC ERROR at line 2, column 9: Variable 'x' used before declaration
SEMANTIC: Analysis completed with 1 errors and 0 warnings
Code generation for program 1: Skipped due to SEMANTIC error(s).
```

`test14.txt` has a warning but still generates code:

```text
SEMANTIC WARNING at line 3, column 7: Variable 'y' is declared but never used
Total Semantic Errors: 0
Total Semantic Warnings: 1
Total Errors: 0
Total Warnings: 1
```

`test11.txt` stops at the lexer:

```text
DEBUG Lexer - ERROR [ Error: Unexpected character 'T' - Uppercase letters are invlaid and evil  ] found at (2:10)
DEBUG Lexer - ERROR [ Error: Unclosed string starting at (2:9) - missing closing quote ] found at (2:9)
PARSER: Skipped due to LEXER error(s)
```

## Build and run

The project uses only the Java JDK. I verified these commands with OpenJDK 21.0.2 from the `CodeGeneration` branch:

```bash
cd src
javac *.java
java Compiler ../test/test1.txt
```

To run every sample input on `CodeGeneration`:

```bash
for test_file in ../test/*.txt; do
  java Compiler "$test_file"
done
```

There are 19 sample files on `CodeGeneration`. All 19 driver runs completed. Fourteen files reached code generation. The intentional failure cases are `test11.txt` (lexer), `test12.txt` (parser), and `test13.txt`, `test16.txt`, and `test17.txt` (semantic analysis). Warnings were observed in `test10.txt`, `test14.txt`, and `test15.txt`.

The samples are input programs, not an automated assertion-based test suite. The driver normally exits with status 0 even when it reports source errors, so the printed diagnostics and final counts are the result to inspect. No emulator is included; the generated images were inspected as hexadecimal output, not executed.

### Run this Lexer branch

From this checkout, the same basic commands run only lexical analysis:

```bash
cd src
javac *.java
java Compiler ../test/test1.txt
```

This branch has 12 lexer sample files. It does not print a CST, AST, symbol table, or machine-code image. For those outputs, use [CodeGeneration](https://github.com/MKempler/Compilers/tree/CodeGeneration).

## Branch layout

Each branch is a coursework snapshot. Later branches add stages and also contain changes to earlier-stage code.

| Branch | Contents |
| --- | --- |
| [Lexer](https://github.com/MKempler/Compilers/tree/Lexer) | Phase 1: character input to tokens, with 12 lexer sample files. This is the current checkout. |
| [Parser](https://github.com/MKempler/Compilers/tree/Parser) | Phase 2: recursive-descent parsing and CST output, with 8 sample files. |
| [SemanticAnalysis](https://github.com/MKempler/Compilers/tree/SemanticAnalysis) | Phase 3: CST to AST conversion, scoped symbols, type checks, and warnings, with 11 sample files. |
| [CodeGeneration](https://github.com/MKempler/Compilers/tree/CodeGeneration) | The complete four-stage pipeline and 19 sample files, including 6502a-style image generation. |

Use `CodeGeneration` for an end-to-end run. The other branches are useful for reading or grading an individual stage, but their drivers stop at that stage.

## Project layout

This Lexer checkout contains:

```text
src/
  Compiler.java  lexer driver and multi-program processing
  Lexer.java     tokenization
  Token.java     token types and source positions
test/
  test1.txt ... test12.txt
```

The complete `CodeGeneration` branch adds `Parser.java`, `CSTNode.java`, `ASTBuilder.java`, `ASTNode.java`, `SemanticAnalyzer.java`, `Symbol.java`, `SymbolTable.java`, and `CodeGenerator.java`, and expands the sample set to 19 files. Its root also retains `README_PARSER.md` and `README_SEMANTICANALYSIS.md`, which contain the original coursework setup notes, test descriptions, reflections, and disclosures.

## Known limitations

- **This Lexer snapshot has older diagnostic behavior.** In its `test5.txt` and `test8.txt`, a standalone `!` and a number followed by a letter are emitted as `EOF` tokens containing error text, and the final counts report zero errors. The lexer on `CodeGeneration` reports these cases as `ERROR` tokens. Use the later branch for full-pipeline checks.
- **Comparison conversion is incomplete on CodeGeneration.** In `test8.txt`, `print((1+2!=3))` parses with zero errors, but the printed AST contains only `[ ( ]` under the expression and the generated 12-byte image begins `A9 00`. The comparison is not represented correctly. For `if` and `while` conditions, the AST builder also drops the `==` or `!=` operator, so `!=` is not reliably distinguished from `==` during code generation.
- **Long branch backpatching needs correction on CodeGeneration.** In the actual `test18.txt` run, the final backward branch is emitted as `D0 00`, which targets the following instruction rather than the loop start. The presence of a long-branch code path does not mean that all generated control flow is correct.
- **Semantic analysis is not unreachable-code analysis.** The sample formerly described as an unreachable-code test, `test9.txt` on the semantic stage, completes with zero semantic errors and warnings. The analyzer checks scopes, selected types, and initialization/use warnings; it does not prove reachability or runtime correctness.
- **Parser positions are partial.** Tokens retain line and column, but parser error messages print the line only. Semantic diagnostics print both line and column when that information is present in the AST.
- **The target and test scope are limited.** The output uses a custom `FF` system call and is intended for a 6502a-style teaching target. There is no emulator, binary writer, command-line verbosity switch, or automated regression harness in the repository.

Written as coursework for a compilers course. The branch-specific documents preserve the original project reflections and notes.
