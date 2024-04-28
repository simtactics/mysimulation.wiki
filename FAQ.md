Welcome to the zTSO Frequently Asked Questions (FAQ) page!

## Why not just refactor FreeSO's code base?

Refactoring FreeSO's code base has been attempted multiple times. However, the complexity of the codebase, coupled with the lack of API documentation and maintenance instructions for both the server and client, poses significant challenges. Additionally, some server operators are unfamiliar with the MPL 2.0 license and have not released their modifications, further complicating the process.

## Why NioTSO?

Despite being abandoned, NioTSO's codebase has been thoroughly tested during its active phase and is known for its solidity. Everything renders and functions as expected. Porting it to Zig is considered feasible due to the developer's past familiarity with the codebase.

## Why not use Rust?

While Rust is a mature and stable language, its memory management system can be challenging to work with. Borrowing checking without garbage collection can lead to headaches, despite the simplicity of unwrapping. While Rust is a good language, its rough edges in memory management make it less preferable for this project.

## What makes Zig special?

Zig's direct access to C, integrated into the language itself, sets it apart. This feature allows for seamless integration with existing C libraries, translating into native functions at compile time. Unlike Rust, Zig can access C without sacrificing safety.

## If you're not a game developer, why are you trying?

The desire to become a game developer, coupled with a deep passion for The Sims Online, serves as the primary motivation. Nothing drives the developer more than the aspiration to recreate and innovate within the realm of The Sims Online.