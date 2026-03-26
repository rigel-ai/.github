# Rigel

A strongly-typed, immutable-by-default, Scheme-derived programming language with first-class
constraint-based generics — designed for AI-assisted coding.

## Repositories

| Repo | Description |
|------|-------------|
| [rigel](https://github.com/rigel-ai/rigel) | Compiler and interpreter |
| [rigel-spec](https://github.com/rigel-ai/rigel-spec) | Language specification, tutorial, and examples |

## Design Thesis

Rigel is built around five observations about AI-assisted coding:

1. Refactoring is much easier
2. Frameworks matter far less
3. Languages matter less
4. Code should be optimized for writing by AI and reading by humans
5. Rigor, structure, and tooling are far more important than syntactic sugar

S-expression syntax means the source *is* the AST. No ambiguous grammar, no operator precedence —
trivially parseable by both humans and LLMs.

## License

All Rigel repositories are [MIT licensed](https://github.com/rigel-ai/rigel/blob/main/LICENSE).
