## Scanner.h
This header contains the declaration for the input scanner.  This is a class designed to split the input into basic [tokens](Token).
The scanner will spearate identify text (string literals and identifiers), numbers, operators and other punctuation.  Whitespace is usually ignored.

### Internals
The way the scanner works has been changed to allow lookahead to the next token without consuming it.  This means the scanner will be capable of digesting `LL(k)` languages.  The queue of upcoming tokens is held in an `std::deque` rather than an `std::queue` as deques allow access to members other than just the first, allowing peeking.

### Recogniser methods
A set of 'recognisers' deal with getting different types of token from the input.
 - `skipWhite()` - skips any number of characters of whitespace - `[\s]*`
 - `getName()` - gets a keyword such as `if, else` etc or a function or variable identifier - `[a-zA-Z][a-zA-Z0-9]*`
 - `getNum()` - gets a number in the following format - `[0-9]+(.[0-9]+)?`
 - `getString()` - gets a string literal in the source - `"[^"]*"`
 - `getOp()` - gets an operator.  This can be a muti or single character operator - `[<operator>]+`
 
### getNextToken()
This is the meat of the scanner.  It will get the next cahracter and decide which recogniser method to call in order to get the rest of the token.  Getting individual characters is done by `nextChar()` which consumes the character, and `peekChar()` which does not.  `nextChar()` and `peekChar()` will return EOL tokens when the end of a line/input is reached.  `getNextToken()` changes the position of the next character to be read by calling `nextChar()`.  This method is private and called in turn by...

### consume() and lookAhead()
These two methods read tokens into the queue, ready to be returned.  `consume()` will make sure there is a token in the queue, then pop and return it.  `lookAhead()` takes an argument `distance`.  This tells the method how many tokens to read ahead. The tokens are read into the queue, then the last token to be read in is returned.