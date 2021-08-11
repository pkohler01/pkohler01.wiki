## About
Yet Another Markup Language(YAML) accepts the entire Unicode character set except for [control characters](https://en.wikipedia.org/wiki/Control_character). YAML may be encoded in UTF-8, UTF-16, or UTF-32.

## Syntax
* Whitespace indentation is used for denoting structure. **Note**: tab characters cannot be be used for this indentation.
* Comments begin with '#' and can start anywhere on a line and continue until the end of the line.
    * Comments must be separated from other tokens by whitespace
    * If #'s appear inside of a string, then they are considered number sign literals. 
* List members are denoted by a leading hyphen "-" with one member per line
    * A list can also be specified by enclosing text in spare brackets ([...]) with each entry comma separated
* An associative array entry is represented using colon space in the form key: value with one entry per line
    * YAML requires the colon be followed by a space so that scalar values such as http://www.wikipedia.org can generally be represented without needing to be enclosed in quotes.
        * A question mark can be used in front of a key, in the form "?key: value" to allow the key to contain leading dashes, square brackets, etc., without quotes.
        * An associative array can also be specified by text enclosed in curly braces ({...}), with keys separated from values by colon and the entries separated by commas (spaces are not required to retain compatibility with JSON).
* Strings (one type of scalar in YAML) are ordinarily unquoted, but may be enclosed in double-quotes ("), or single-quotes (').
    * Within double-quotes, special characters may be represented with C-style escape sequences starting with a backslash (\). According to the documentation the only octal escape supported is \0.
    * Within single quotes the only supported escape sequence is a doubled single quote ('') denoting the single quote itself as in 'don''t'.
* Block scalars are delimited with indentation with optional modifiers to preserve (|) or fold (>) newlines.
* Multiple documents within a single stream are separated by three hyphens (---)
    * Three periods (...) optionally end a document within a stream.
* Repeated nodes are initially denoted by an ampersand (&) and thereafter referenced with an asterisk (*).
* Nodes may be labeled with a type or tag using a double exclamation mark (!!) followed by a string, which can be expanded into a URI.
* YAML documents in a stream may be preceded by 'directives' composed of a percent sign (%) followed by a name and space-delimited parameters. Two directives are defined in YAML 1.1:
    * The %YAML directive is used for identifying the version of YAML in a given document.
    * The %TAG directive is used as a shortcut for URI prefixes. These shortcuts may then be used in node type tags.
* Two additional sigil characters are reserved in YAML for possible future specification: the at sign (@) and backtick (`).

## References
* [YAML on Wikipedia](https://en.wikipedia.org/wiki/YAML#Syntax)
* [YAML Comments](https://yaml.org/spec/1.2/spec.html#id2780069)
* [Codefresh YAML](https://codefresh.io/docs/docs/codefresh-yaml/what-is-the-codefresh-yaml/)