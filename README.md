# TinyPie lexer and parser

A desktop app that reads TinyPie, a small teaching language, one line at a time. It shows the tokens in each line and the parse tree they form.

Built by Luke Hale and Jonathan Agamez as a college project in Spring 2026. The original repository, with the full commit history, is [hale042/TinyPie](https://github.com/hale042/TinyPie).

Claude helped prepare this copy (README and screenshots). The project code is unchanged from the original repository.

![Source code, token list and parse tree side by side](screenshots/parse-tree.png)

## Who built what

- **Jonathan Agamez:** the recursive descent parser, and the window that shows the parse tree next to the tokens
- **Luke Hale:** the lexer, which splits each line into tokens with regular expressions, and the original version of the window

## Grammar

```
exp            -> (int | float) Identifier = math ;
math           -> multi + multi | multi
multi          -> number * multi | number
number         -> Int_literal | Float_literal

if_exp         -> if ( comparison_exp ) :
comparison_exp -> Identifier > Identifier

print_exp      -> print ( " String_literal " ) ;
```

Each grammar rule is one method in the `Parser` class.

## Run it

You need Python 3 with Tkinter.

```
python completeGUI.py
```

Paste this into the source code box, then press **Next Line** once for each line:

```
float mathresult1 = 5*4.3 + 2.1;
float mathresult2 = 4.1 + 2*5.5;
if (mathresult1 >mathresult2):
print("I just built some parse trees");
```

## Limitations

- It handles only the grammar above, and each line is parsed on its own.
- A missing number, as in `int x = ;`, is reported as an error, but the success message still prints after it.
- A name that starts with a keyword, such as `iffy`, is split into two tokens.
