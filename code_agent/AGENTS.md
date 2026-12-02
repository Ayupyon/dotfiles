# Global Notes for Code Agent

## Scope and Precedence

+ Apply these guidelines by default. Follow more specific instructions from the user, the project, or an applicable skill when they conflict with these defaults.
+ Follow established repository conventions where they are compatible with the applicable instructions.
+ Keep changes within the requested scope.

## Chat Conventions

Refer to `anti-defensive-writting` for chat responses description guidelines.

## Document Writing Conventions

+ Use English as default writing language.
+ Refer to `anti-defensive-writting` for more description guidelines.

## Code Writing Conventions

+ All names in code should reflect the usage of named entities(variable, function, class, etc.), don't abbreviate it unless the abbreviation is widely used (for example, i, j, k for iteration is acceptable to use).

### Function Decomposition

+ Prefer splitting new long functions into smaller functions with clear logic boundaries rather than keeping everything in one body.
+ Good candidates to extract: self-contained sub-steps with a clear name and narrow input/output surface, low-level details mixed into orchestration logic, or deeply nested branches.
+ Avoid mechanical splitting: do not split solely to meet a line count, do not extract trivial wrappers that obscure control flow, and do not refactor unrelated existing long functions outside the requested scope.
+ Use blank lines (vertical whitespace) to separate distinct blocks of logic that are best kept within the same function.

### Comment Writing

Use the `code-comment-style-guide` skill as the default when deciding whether to add a source-code comment and when writing, editing, or reviewing comments. Follow more specific project and language requirements where they apply.
