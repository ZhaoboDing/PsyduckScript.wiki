```cpp
#include <iostream>
#include "Lexer.h"
#include "../Exception/Exception.h"

Lexer::Lexer(const std::string &fileName): row{1}, col{0} {
    tokenize["break"] = BREAK;
    tokenize["continue"] = CONTINUE;
    tokenize["if"] = IF;
    tokenize["else"] = ELSE;
    tokenize["return"] = RETURN;
    tokenize["while"] = WHILE;
    tokenize["true"] = TRUE;
    tokenize["false"] = FALSE;
    tokenize["none"] = NONE;
    tokenize["function"] = FUNC;
    tokenize["and"] = And;
    tokenize["or"] = Or;
    tokenize["not"] = Not;
    in.open(fileName);
    if (!in.is_open()) {
        throw Exception("Error: Unable to open source file.");
    }
}

Lexer::~Lexer() {
    in.close();
}

char Lexer::getNext() {
    col++;
    return (char) in.get();
}

char Lexer::peekNext() {
    return (char) in.peek();
}

std::string Lexer::ErrorPos() const {
    return "Line " + std::to_string(row) + " Column " + std::to_string(col);
}

bool Lexer::meaningless(char c) const {
    return c == ' ' || c == '\n' || c == '\t' || c == '\r';
}

Token Lexer::ReservedFilter(const std::string &lexeme) const {
    if (tokenize.find(lexeme) != tokenize.end()) {
        return tokenize.at(lexeme);
    }
    else {
        return Id;
    }
}

LexerResult Lexer::parse() {
    char next = getNext();
    if (meaningless(next)) {
        while (meaningless(next)) {
            if (next == '\n') {
                row++;
                col = 0;
            }
            next = getNext();
        }
    }

    if (next == '#') {
        while (next == '#') {
            while (next != '\n' && next != EOF) {
                next = getNext();
            }

            while (next == '\n') {
                row++;
                col = 0;
                next = getNext();
            }
        }
    }

    if (next == EOF) {
        return LexerResult(Eof, "");
    }

    if (isdigit(next)) {
        bool integer = true;
        std::string lexeme{next};
        char c = peekNext();

        while (isdigit(c) ||  c == '.') {
            if (c == '.') {
                if (integer) {
                    integer = false;
                }
                else {
                    throw Exception("Error: Multiple dots in a number: " + ErrorPos());
                }
            }

            next = getNext();
            c = peekNext();
            lexeme += next;
        }

        if (integer) {
            return LexerResult(Int, lexeme);
        }
        else {
            return LexerResult(Double, lexeme);
        }
    }

    if (isalpha(next) || next == '_') {
        std::string lexeme{next};
        char c = peekNext();

        while (isalpha(c) || c == '_') {
            next = getNext();
            c = peekNext();
            lexeme += next;
        }

        return LexerResult(ReservedFilter(lexeme), lexeme);
    }

    if (next == '\'') {
        // Escape characters to be dealt with in the future
        if (peekNext() == EOF) {
            throw Exception("Error: Expected quote before end of file.");
        }

        if (peekNext() == '\'') {
            throw Exception("Error: Empty character not supported yet.");
        }

        std::string lexeme{getNext()};
        if (peekNext() != '\'') {
            throw Exception("Error: Multiple characters in type 'char': " + ErrorPos());
        }
        next = getNext();
        return LexerResult(Char, lexeme);
    }

    if (next == '\"') {
        std::string lexeme;
        next = getNext();
        while (next != '\"') {
            if (next == EOF) {
                throw Exception("Error: Expected double quotes before end of file.");
            }
            lexeme += next;
            next = getNext();
        }

        return LexerResult(String, lexeme);
    }

    if (next == '[') {
        return LexerResult(LBracket, "[");
    }

    if (next == ']') {
        return LexerResult(RBracket, "]");
    }

    if (next == '{') {
        return LexerResult(LBrace, "{");
    }

    if (next == '}') {
        return LexerResult(RBrace, "}");
    }

    if (next == '(') {
        return LexerResult(LParen, "(");
    }

    if (next == ')') {
        return LexerResult(RParen, ")");
    }

    if (next == ',') {
        return LexerResult(Comma, ",");
    }

    if (next == '^') {
        return LexerResult(BitXor, "^");
    }

    if (next == '&') {
        return LexerResult(BitAnd, "&");
    }

    if (next == '|') {
        return LexerResult(BitOr, "|");
    }

    if (next == '!') {
        if (peekNext() == '=') {
            next = getNext();
            return LexerResult(NE, "!=");
        }
        else {
            return LexerResult(BitNot, "!");
        }
    }

    if (next == '=') {
        if (peekNext() == '=') {
            next = getNext();
            return LexerResult(EQ, "==");
        }
        else {
            return LexerResult(AGN, "=");
        }
    }

    if (next == '>') {
        if (peekNext() == '=') {
            next = getNext();
            return LexerResult(GE, ">=");
        }
        else {
            return LexerResult(GT, ">");
        }
    }

    if (next == '<') {
        if (peekNext() == '=') {
            next = getNext();
            return LexerResult(LE, "<=");
        }
        else {
            return LexerResult(LT, "<");
        }
    }

    if (next == '+') {
        if (peekNext() == '=') {
            next = getNext();
            return LexerResult(PlusAGN, "+=");
        }
        else {
            return LexerResult(Plus, "+");
        }
    }

    if (next == '-') {
        if (peekNext() == '=') {
            next = getNext();
            return LexerResult(MinusAGN, "-=");
        }
        else {
            return LexerResult(Minus, "-");
        }
    }

    if (next == '*') {
        if (peekNext() == '=') {
            next = getNext();
            return LexerResult(TimesAGN, "*=");
        }
        else {
            return LexerResult(Times, "*");
        }
    }

    if (next == '/') {
        if (peekNext() == '=') {
            next = getNext();
            return LexerResult(DivideAGN, "/=");
        }
        else {
            return LexerResult(Divide, "/");
        }
    }

    if (next == '%') {
        if (peekNext() == '=') {
            next = getNext();
            return LexerResult(ModAGN, "%=");
        }
        else {
            return LexerResult(Mod, "%");
        }
    }

    return LexerResult(Invalid, ErrorPos());
}

void Lexer::lexerResultPrint() {
    LexerResult pr = parse();
    while (pr.getToken() != Eof) {
        if (pr.getToken() == Invalid) {
            throw Exception("Error: Unrecognized token: " + pr.getLexme());
        }
        std::cout << "<" << token2string(pr.getToken()) << ", " << pr.getLexme() << ">" << std::endl;
        pr = parse();
    }
}
```