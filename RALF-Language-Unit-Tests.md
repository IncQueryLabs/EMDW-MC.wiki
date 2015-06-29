#RALF Language Unit Tests

At this point the following two main test case categories are defined:
 * Validator test cases: These unit tests check if the validator component properly detects invalid code segments.
 * Parser test cases: These unit tests check is the parser creates the correct AST, which represents the input code.
Typically both test case categories are aiming at covering all the possible input combinations of the expression or statement under test.

## Validator Test Cases
### Literal Expression Validator Tests
The following primitive literals types are defined in rALF: Integer, String, Real, Boolean. These test cases check if these literals can be properly defined.
These test cases can be found [here](https://github.com/IncQueryLabs/EMDW-MC/blob/master/tests/com.incquerylabs.uml.ralf.tests/src/com/incquerylabs/uml/ralf/tests/expressions/LiteralExpressionValidatorTest.xtend)

Test case name                    | Input code      | Description                                                                    | Expected output|
----------------------------------|-----------------|--------------------------------------------------------------------------------| ---------------|
booleanLiteralExpressionTrue()|true;|Checks if a boolean literal with the value of true can be defined|OK|
booleanLiteralExpressionFalse()|false;|Checks if a boolean literal with the value of false can be defined|OK|
naturalLiteralExpressionDecimal()|123;|Checks if a well-formed decimal integer literal can be defined|OK|
naturalLiteralExpressionBinary()|0b010101010101;| Checks if a well-formed binary integer literal can be defined|OK|
naturalLiteralExpressionHex()|0xAE10;| Checks if a well-formed hexadecimal integer literal can be defined|OK|
naturalLiteralExpressionUnderscore()|123_456;| Checks if a well-formed integer literal with underscore can be defined|OK|
stringLiteralExpression()|"ABC";| Checks if a well-formed String literal can be defined|OK|  
stringLiteralExpressionBreak()|"AB\\C";| Checks if a well-formed String literal with breaked / can be defined|OK| 

### Parentheses, Numeric- and Boolean Unary Expression Validator Tests
The following test cases check if parentheses and unary operators are properly validated.
These test cases can be found [here](https://github.com/IncQueryLabs/EMDW-MC/blob/master/tests/com.incquerylabs.uml.ralf.tests/src/com/incquerylabs/uml/ralf/tests/expressions/AuxiliaryExpressionValidatorTest.xtend)

#### Parentheses
Test case name                    | Input code      | Description                                                                    |Expected output |
----------------------------------|-----------------|--------------------------------------------------------------------------------|----------------|
parenthesisInteger()|(1);|Checks if an integer literal can be written in parentheses|OK|
parenthesisBoolean()|(true);|Checks if a boolean literal can be written in parentheses|OK|
parenthesisString()|("String");|Checks if a string literal can be written in parentheses|OK|
parenthesisReal()|(1.1);| Checks if a real literal can be written in parentheses|OK|
parenthesisAdditive()|(1+2);| Checks if an addition expression can be written in parentheses|OK|
parenthesisMultiplicative()|(1*2);| Checks if a multiplication expression can be written in parentheses|OK|
parenthesisParenthesis()|((1));| Checks if other parentheses can be written in parentheses|OK|
parenthesisShift()|(1>>2);| Checks if a shift expression can be written in parentheses|OK|
parenthesisRelation()|(1<2);| Checks if a relation expression can be written in parentheses|OK|
parenthesisEquality()|(1 == 2);|Checks if an equality expression can be written in parentheses|OK|
parenthesisBooleanUnary()|(!true);|Checks if boolean unary NOT expressions can be written in parentheses|OK|
parenthesisBooleanXor()|(true ^ false);| Checks if bitwise XOR expressions can be written in parentheses|OK|
parenthesisBooleanOr()|(true | false);| Checks if bitwise OR expressions can be written in parentheses|OK|
parenthesisBooleanAnd()|(true & false);| Checks if bitwise AND expressions can be written in parentheses|OK|
parenthesisBooleanConditionalAnd()|(true && false);| Checks if conditional AND expressions can be written in parentheses|OK|
parenthesisBooleanConditionalOr()|(true || false);| Checks if conditional OR expressions can be written in parentheses|OK|
parenthesisAssignment()|Integer x = 1; (x=2);| Checks if other parentheses can be written in parentheses|OK|
parenthesisName()|Integer x = 1; (x);| Checks if variable name expression can be written in parentheses|OK|
parenthesisConditionalTest()|(true ? "test" : "test2");| Checks if a conditional test expression can be written in parentheses|OK|

#### Boolean Unary Not
Test case name                    | Input code      | Description                                                                    |Expected output |
----------------------------------|-----------------|--------------------------------------------------------------------------------|----------------|
unaryBooleanParenthesis()|!(true);|Checks if parentheses containing a boolean literal can be negated|OK|
unaryBooleanName()|Boolean x = true; !x;|Checks if the value of a boolean variable can be negated|OK|
unaryBooleanBooleanNot()|!!true;|Checks if negated boolean literals can be negated|OK|
unaryBooleanBoolean()|!true;| Checks if boolean literals can be negated|OK|
unaryBooleanString()|!"String";| Checks invalid string typed parameter is detected|ERROR|
unaryBooleanParenthesisInvalid()|!("1");| Checks if parentheses containing an invalid typed literal are detected|ERROR|
unaryBooleanNameInvalid()|String x = "1"; !x;| Checks if invalid typed variables are detected|ERROR|

#### Numeric Unary
Test case name                    | Input code      | Description                                                                    |Expected output |
----------------------------------|-----------------|--------------------------------------------------------------------------------|----------------|
unaryBooleanParenthesis()|!(true);|Checks if parentheses containing a boolean literal can be negated|OK|

TODO: Continue 

## Parser Test Cases
The parser will be tested, once the language itself has reached a solid state. At this point test cases, which check the contents of the parsed AST, would be immensely hard to maintain.