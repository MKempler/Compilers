# Semantic Analyzer - Project 3

This is the original stage write-up for semantic analysis. The project-level overview and current end-to-end instructions are in [README.md](README.md). The standalone stage is preserved on the `SemanticAnalysis` branch.

## Setup

```bash
cd src
javac *.java
java Compiler ../test/<input_file>
```

## Test files

- `test1.txt`: Variable declarations, scoping rules, and redeclaration tests
- `test2.txt`: Type checking for assignments and boolean comparisons
- `test3.txt`: Uninitialized-variable detection and usage warnings
- `test4.txt`: Complex boolean expressions and conditional testing
- `test5.txt`: Nested control flow with if statements and while loops
- `test6.txt`: Boolean operations
- `test7.txt`: Variable shadowing in nested scopes
- `test8.txt`: String-to-int type mismatch
- `test9.txt`: A while loop whose condition is false for the sample input
- `test10.txt`: Empty blocks and edge cases
- `test11.txt`: Error recovery after a type error

### Test results

The suite contains successful analyses, intentional semantic errors, and warning cases. The driver reports diagnostics and continues through the stages that are valid for each program; it is not an automated assertion-based test runner.

The analyzer does not implement unreachable-code detection. In particular, `test9.txt` is a control-flow sample, not a demonstration of an unreachable-code diagnostic.

## Project 3 Reflection

The semantic-analysis piece was difficult but interesting to build. This project showed me how all of the projects were coming together. The most difficult part was getting all the new files to work together. More than in the other projects, many working pieces had to function together. I also struggled with boolean-expression type checking for a while.

To me this was the hardest project so far. Implementing the AST and semantic analyzer took more time than I expected, and I found scope management to be pretty complex.

## AI usage

### Tool used: Claude | Model: 3.7-Sonnet

#### How I used it for development

- Help figuring out the approach and structure of CST-to-AST conversion
- Guidance on creating the symbol table
- Help with debugging issues
- Suggestions for file organization and best practices
- Ideas for comprehensive test cases

#### My takeaway

- I made sure I understood everything the AI gave me and reread class notes before implementing anything.
- It was helpful for understanding CST-to-AST conversion.
- Giving it my test-file output and having it explain what was not functioning properly, and what could be causing that, was incredibly helpful.

#### What AI still struggles with

- As a project gets bigger and more files depend on each other, it becomes more difficult for AI to understand the broader context, which can lead to increased hallucinations.
- When I asked for help with the semantic analyzer, it sometimes made incorrect assumptions about how other files were set up and gave unhelpful results.
