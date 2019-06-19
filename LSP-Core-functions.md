The language server is intended to support the following LSP API functions which heavily involve solidity's AST.

The following list is roughly in the order they will be implemented 

* [declaration](https://microsoft.github.io/language-server-protocol/specification#textDocument_declaration): resolve the declaration location of a symbol at a given text document position.
* [typeDefinition](https://microsoft.github.io/language-server-protocol/specification#textDocument_typeDefinition): resolve the type definition location of a symbol at a given text document position.
* [signatureHelp](https://microsoft.github.io/language-server-protocol/specification#textDocument_signatureHelp): request signature information at a given cursor position.
* [references](https://microsoft.github.io/language-server-protocol/specification#textDocument_references): resolve project-wide references for the symbol denoted by the given text document position.

The next set seems to build on the above:

* [implementation](https://microsoft.github.io/language-server-protocol/specification#textDocument_implementation): resolve the implementation location of a symbol at a given text document position.

* [definition](https://microsoft.github.io/language-server-protocol/specification#textDocument_definition): the definition location of a symbol at a given text document position.
* [hover](https://microsoft.github.io/language-server-protocol/specification#textDocument_hover): request hover information at a given text document position.
* [completion](https://microsoft.github.io/language-server-protocol/specification#textDocument_completion):  compute completion items at a given cursor position.

Other things not requiring solidity's AST may be done after a significant portion of the above is done. I (rocky) however am not contemplating working on this. Volunteers for anythont above and other things are welcome.

