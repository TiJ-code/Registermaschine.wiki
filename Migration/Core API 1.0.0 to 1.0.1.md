# API Breaking Changes in Core v1.0.1

With the release of [Core v1.0.1](https://github.com/TiJ-code/Registermaschine/releases/tag/release-v1.0.1), a small but breaking change has been introduced to the API.

Implementations of `ILexer` and `IParser` must now support an additional `TokenType` called `ADDRESS`.

The new `TokenType.ADDRESS` token was introduced to distinguish between symbolic labels and explicit memory addresses. Previously, both concepts were represented
using the same token type, which could lead to ambiguity during lexing and parsing.

If you maintain a custom implementation to `ILexer` or `IParser`, ensure that handling for `TokenType.ADDRESS` is added to remain compatible with Core v1.0.1 and later versions.

