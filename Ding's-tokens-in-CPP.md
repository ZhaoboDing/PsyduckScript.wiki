```cpp
#ifndef PSYDUCKSCRIPT_TOKENS_H
#define PSYDUCKSCRIPT_TOKENS_H

#include <string>

enum Token {
    Invalid,   // invalid

    Id,        // identifier
    Eof,       // end of file

    Int,       // integer
    Double,    // double
    String,    // string
    Char,      // character

    Plus,      // +
    Minus,     // -
    Times,     // *
    Divide,    // /
    Mod,       // %

    And,       // &&
    Or,        // ||
    Not,       // !
    BitXor,    // ^
    BitAnd,    // &
    BitOr,     // |
    BitNot,    // !

    EQ,        // ==
    NE,        // !=
    GT,        // >
    LT,        // <
    GE,        // >=
    LE,        // <=

    AGN,       // =
    PlusAGN,   // +=
    MinusAGN,  // -=
    TimesAGN,  // *=
    DivideAGN, // /=
    ModAGN,    // %=

    Comma,     // ,
    LParen,    // (
    RParen,    // )
    LBrace,    // {
    RBrace,    // }
    LBracket,  // [
    RBracket,  // ]

    IF,        // if
    ELSE,      // else
    WHILE,     // while
    FUNC,      // function
    RETURN,    // return
    BREAK,     // break
    CONTINUE,  // continue
    TRUE,      // True
    FALSE,     // False
    NONE       // NoneVal
};

std::string token2string(const Token &tk);

#endif //PSYDUCKSCRIPT_TOKENS_H
```