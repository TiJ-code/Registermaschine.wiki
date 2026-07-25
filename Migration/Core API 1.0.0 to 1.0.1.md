With the release of [Core v1.0.1](https://github.com/TiJ-code/Registermaschine/releases/tag/release-v1.0.1) a small minor breaking change was introduced within the API.

Implementations of `ILexer` and `IParser` need to accommodate another `TokenType` called `ADDRESS`.
`TokenType.ADDRESS` was introduced to differentiate between actual labels and real hard addresses.
