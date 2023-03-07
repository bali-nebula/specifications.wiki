<img src="https://craterdog.com/images/CraterDog.png" width="50%">

## _\* \* \* NOTICE \* \* \*_
_This project is still under development and is for reference purposes only. If
you are interested in this project or have suggestions on how to improve it feel
free to contact us at [craterdog@gmail.com](mailto:craterdog@gmail.com)._

## Overview
_Bali Document Notation™_ (aka "Bali") is a formal programming language that
provides a rich set of entity types with which to document information and
processes. Documents of this type can be compiled, stored and executed in
the [Bali Nebula™](Home) on the [Bali Virtual Machine™](Machine-Specification)
(aka "the BVM").

### Contents
This language specification is organized by entity type. Each section provides
a formal definition of the syntax rules for each entity type (or regular
expressions for each token type) as well as an informal description along with
some simple examples.
 * [Annotations](#Annotations)
 * [Components](#Components)
 * [Elements](#Elements)
 * [Strings](#Strings)
 * [Ranges](#Ranges)
 * [Collections](#Collections)
 * [Procedures](#Procedures)
 * [Expressions](#Expressions)
 * [Etc.](#Etc)

### Conventions
We assume the following to be true:
 * Carriage returns (`"\r"`s) are a waste of space (sorry Microsoft®, but it's
 true).
 * Tabs (`"\t"`s) are confusing and have nonstandard widths which complicates
 formatting (sorry Google™, but it's also true).

Neither are allowed as "whitespace" characters in Bali Document Notation™ (Bali).
In fact, the only allowed whitespace characters are the space (`" "`) and
end-of-line (`"\n"`s) characters. It's simple and consistent.

There are only a few notational conventions to be aware of when reading this
document.

All rule definitions and token regular expressions for the language grammar will
be shown using _Bali Wirth Syntax Notation™_ (aka "BWSN") a
[WSN](https://en.wikipedia.org/wiki/Wirth_syntax_notation#WSN_defined_in_itself)-like
notation in quoted blocks with a vertical line to the left of it. For example,
here is the definition of the notation using itself, in homage to
[Douglas Hofstadter](https://en.wikipedia.org/wiki/G%C3%B6del%2C_Escher%2C_Bach):
>     
>     !>
>         A formal definition of Bali Wirth Syntax Notation™ (BWSN) using Bali Wirth
>         Syntax Notation™ itself. The token names are identified by all CAPTITAL
>         characters and the rule names are identified by lowerCamelCase characters.
>         The starting rule is "$syntax".
>     <!
>     
>     $syntax: <production | COMMENT> EOF  ! EOF is the end-of-file marker.
>     
>     $COMMENT: "!>" EOL  {COMMENT | ~"<!"} EOL {SPACE} "<!"  ! Allows recursion.
>     
>     $EOL: "\n"
>     
>     $SPACE: " "  ! All spaces are ignored.
>     
>     $production: SYMBOL ":" rule [NOTE] <EOL>
>     
>     $SYMBOL: "$" IDENTIFIER
>     
>     $IDENTIFIER: LETTER {LETTER | DIGIT}
>     
>     $NOTE: "! " {~EOL}
>     
>     $rule: <factor> {"|" [[NOTE] EOL] <factor>}
>     
>     $factor:
>         CATAGORY               |
>         IDENTIFIER             |
>         literal [".." literal] |
>         "~" factor             |  ! Indicates NOT the factor.
>         "(" rule ")"           |  ! Indicates that the rule is evaluated first.
>         "[' rule "]"           |  ! Indicates zero or one repetitions of the rule.
>         "{" rule "}"           |  ! Indicates zero or more repetitions of the rule.
>         "<' rule ">"              ! Indicates one or more repetitions of the rule.
>     
>     $CATAGORY: "LETTER" | "DIGIT"  ! The Unicode code points catagories L and N.
>     
>     $literal: "'" <~"'"> "'" | '"' <~'"'> '"'

The rule names are in `lowerCamelCase` and the token names are in `UPPERCASE`.
As with Bali a rule or token name being defined has a "$" prepended to it, and
when it is used in a definition it does not have the leading "$". One side
benefit to this approach is that no terminating "." is needed at the end of a
production definition.

All example code is either shown as inline code like `true`, or as a block of
code like this:
```
[
    $firstName: "Hercule"
    $lastName: "Poirot"
    $born: <1861-02-25>
    $died: <1946-08-12>  ! Spoiler Alert: It wasn't murder.
]($type: /history/detectives/Headstones)
```

## Annotations
The above examples introduce the concept of annotations. All annotations are
represented as tokens that begin with a "!" character, reminiscent of the ⚠
symbol to grab your attention.
>     
>     $annotation: NOTE | COMMENT

Annotations are like comments in other programming languages except that they
are **not** ignored. All annotations are accessible at run-time and are
preserved during parsing and formatting round-trip processing of documents.

### Note
A note is a type of annotation that is represented by a token. A note begins
with an exclamation mark and ends at the end of the same line.
>     
>     $NOTE: "! " {~EOL}

A space is required between the exclamation mark and the first character of the
actual note. This enhances readablility and promotes consistency.

Here is another example of a note:
```
~12.345  ! This angle will be normalized to the range [~0..~τ).
```
[Why tau?](https://tauday.com/tau-manifesto)

### Comment
A comment is a more complex type of annotation that is also represented by a
token. Comments are delimited by exclamation marks and span multiple lines.
>     
>     $COMMENT: "!>" EOL {COMMENT | ~"<!"} EOL {SPACE} "<!"  ! Allows recursion.

Comments may be nested allowing a block of code already containing comments to
be commented out for testing purposes.

The comment token type is the first of three token types that span multiple
lines (the others being [binaries](#Binary) and [narratives](#Narrative)). To
make this clear we include in the delimiters angle brackets that point in the
direction of the multi-line comment. This makes it easy to distinguish between a
single line note and a multi-line comment.

Here are a couple examples of comments:
```
!>
    This is a very simple comment.
<!

!>
    Here is a more complex comment that spans
    multiple lines.
<!

!>
    This block of code is commented out for testing purposes:
    if size < maximum do {
        !>
            Use the flooglehicky algorithm to adjust
            the size as needed.
        <!
        with each $value in list do {
            ! Insert the flooglehicky code here...
        }
    }
<!
```
The last example shows a nested comment.

## Components
Bali is a component-based language. Primitive component types and collections of
components are used to build up larger components. Components can then be
formatted as documents in a canonical way using Bali.

![Lifecycle](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/Lifecycle.jpg)

Documents containing Bali can be parsed back into their corresponding components
with no loss of information in a round-trip lifecycle.

### Document
The UTF-8 encoded source code for a document is the Bali Document Notation™ for
any component followed by an end-of-file (EOF) marker.
>     
>     $source: component EOF

The end-of-file (EOF) marker is not actually a character. It simply means that
there are no additional characters after the component definition.

### Component
Each component must have a main entity that defines the state of the component.
It may also have a context that is used to parameterize the state as well as an
optional note if the component is followed by an EOL marker.
>     
>     $component: entity [context] [NOTE]

Here are several simple examples of components with and without contexts and
notes:
```
"Derk Norton"

12.95($currency: $USD)  ! Automatic withdrawal.

<1970-01-01T00:00:00.000>($country: $England, $city: $Greenwich)

[1..∞)  ! The ordinal numbers.
```

### Context
The context of a component provides a sequence of parameters that constrain the
entity in some way. In other languages this is referred to as a parameterized
type or simply as supporting "generics".
>     
>     $context: "(" parameters ")"
>     
>     $parameters:
>         parameter {"," parameter} |
>         EOL <parameter EOL>  ! At least one parameter is required.
>     
>     $parameter: name ":" value
>     
>     $name: SYMBOL
>     
>     $value: component

Parameters can be listed inline (separated by commas) or on separate lines. In
either case, at least one parameter is required when a context is specified.
Each parameter is made up of an association between the name of the parameter,
which is a symbol entity, and the value of the parameter which is itself a
component.

Here are some example contexts:
```
($units: $Meters)

($type: /bali/types/collections/Set/v1($ValueType: /bali/types/elements/Symbol/v1))

(
    $type: /starbucks/types/Transaction/v2.3
    $tag: #HSPJ9GJ347D6D294YS0R6TQW33GDCSRS
    $version: v1
    $permissions: /bali/permissions/public/v1
    $previous: none
)
```

### Entity
The main entity for a component must be one of four kinds of types:
>     
>     $entity: element | string | range | collection | procedure

Each kind has a general set of characteristics:
 * [Elements](#Elements) are atomic and immutable.
 * [Strings](#Strings) are also immutable but may be seen as a sequence of some
 more basic type of information that can be iterated over like bytes, ordinal
 numbers, unicode characters (aka "runes"), or the names in a name space.
 * [Ranges](#Ranges) are bounded ranges of ordered primitive values. Ranges are
 mutable.
 * [Collections](#Collections) are sequences of other components and therefore
 not atomic. They too can be iterated over but unlike strings **are** mutable.
 * [Procedures](#Procedures) represent sequences of statements that can be
 executed by the Bali Virtual Machine™ (aka "the BVM"). Procedures are not
 generally viewed as being mutable but there is no hard restriction on this.

Here are some simple examples of each kind of entity type:
```
true  ! This is an element.

42  ! This too is an element.

"This is a quote."  ! This is a string.

[1, 2, 3]  ! This is a collection.

[
    $one: 1
    $two: 2
    $three: 3
]  ! This too is a collection.

{
    let $counter := 1
    !>
    COMMENTED OUT FOR TESTING...
    with each $value in list do {
        let $value += counter
        let $counter += 1
    }
    <!
    return list
}  ! This is a procedure.
```

## Elements
An elements is a type of entity that is truly _atomic_ and _immutable_.
>     
>     $element:
>         ANGLE | BOOLEAN | DURATION | MOMENT | NUMBER | PATTERN |
>         PERCENTAGE | PROBABILITY | RESOURCE | SYMBOL | TAG

Each element type is defined as a type of token.

### Angle
An angle element is a token representing a mathematical angle measured in
radians.
>     
>     $ANGLE: "~" (ZERO | MAGNITUDE)

Each angle begins with a "~" character followed by the value zero, a constant,
or a scalar value. If the value of the angle is outside the range `[0..τ)` of
real numbers it will automatically be **normalized** to be in that range.

The constant τ is equal to 2π. If this constant looks foreign (Greek) to you
refer to the [Tau Manifesto](https://tauday.com/tau-manifesto) for a fun and
thought provoking read.

If you are unfamiliar with the range notation (i.e. `[0..τ)`) see the section
on [ranges](#Range) for a descriptions of what they are and what the round and
square brackets shown in the normalization range mean.

Here are several examples of angles:
```
~π  ! This is equivalent to ~pi

~0.707106781186548

~0

~τ  ! This is equivalent to ~tau
```

The last two examples have the same value of zero due to the normalization
process.

### Boolean
A boolean element is a token that represents the standard boolean values `true`
and `false`.
>     
>     $BOOLEAN: "false" | "true"

### Duration
A duration element is a token that represents a positive or negative duration
of time. It is independent of location and of any particular date in time.
>     
>     $DURATION: "~" [SIGN] "P" (WEEKS | [YEARS] [MONTHS] [DAYS] ["T" [HOURS] [MINUTES] [SECONDS]])
>     
>     $WEEKS: TIMESPAN "W"
>     
>     $YEARS: TIMESPAN "Y"
>     
>     $MONTHS: TIMESPAN "M"
>     
>     $DAYS: TIMESPAN "D"
>     
>     $HOURS: TIMESPAN "H"
>     
>     $MINUTES: TIMESPAN "M"
>     
>     $SECONDS: TIMESPAN "S"
>     
>     $TIMESPAN: ZERO | ORDINAL [FRACTION]

Each durations begin with a "~" character followed by an optional sign and then
a timespan of weeks, or a combination of timespans of years, months, days,
hours, minutes, and seconds.

Here are several examples of durations:
```
~P0W  ! No time duration at all.

~P13.0446428W

~-P4Y

~P30.4375D

~PT7H15M

~P1Y2M3DT4H5M6S
```

### Moment
A moment element on the other hand is a token that represents a particular
moment in time with respect to Greenwich, England (i.e. UTC). It can be
parameterized to refer to a different location by appending the appropriate
context.
>     
>     $MOMENT: "<" [SIGN] YEAR ["-" MONTH ["-" DAY ["T" HOUR [":" MINUTE [":" SECOND [FRACTION]]]]]] ">"
>     
>     $YEAR: ZERO | ORDINAL
>     
>     $MONTH: "0" "1".."9" | "1" "0".."2"
>     
>     $DAY: "0".."2" "1".."9" | "3" "0".."1"
>     
>     $HOUR: "0".."1" "0".."9" | "2" "0".."3"
>     
>     $MINUTE: "0".."5" "0".."9"
>     
>     $SECOND: "0".."5" "0".."9" | "6" "0".."1"

Each moment in time is delimited by angle brackets. A moment must have a year
followed by optional month, day, hour, minute, second and fraction of a second.
A moment can be negative to denote a moment before the common era (BCE).

Here are a few examples of moments:
```
<1776>

<2009-04-01>

<-1-02-03T04:05:06.789>
```

### Number
A number element is a token that represents a complex number mapped to the
[Riemann sphere](https://en.wikipedia.org/wiki/Riemann_sphere)
which has a single _zero_ value at the south pole and a single _infinite_ value
at the north pole. The values `1`, `i`, `-1`, and `-i` are arranged evenly
counter-clockwise (looking downward) around the equator of the sphere. All
other numbers map somewhere onto the surface of the sphere.
>     
>     $NUMBER: REAL | IMAGINARY | COMPLEX
>     
>     $REAL: ZERO | FLOAT | INFINITY | UNDEFINED
>     
>     $IMAGINARY: [SIGN] [MAGNITUDE] "i"
>     
>     $COMPLEX: "(" (RECTANGULAR | POLAR) ")"
>     
>     $RECTANGULAR: FLOAT ", " FLOAT "i"
>     
>     $POLAR: MAGNITUDE "e^" ANGLE "i"

A number that has no _real_ part or has no _imaginary_ part is represented as
a pure imaginary number or a pure real number respectively. Zero and infinity
each have their own representation. The representation of a full complex number
is delimited by round brackets and may be in either rectangular form or polar
form.

A complex number in rectangular form consists of a real floating point value
and an imaginary floating point value. A complex number in polar form consists
of an unsigned real magnitude and an imaginary angle in the range `[~0..~τ)`.

Using the Riemann sphere makes our number system just about as mathematically
complete as is known to be possible. The mapping removes many of the
idiosyncrasies associated with the "normal" complex plane. This simplifies most
of the mathematical operations involving zero and infinity:
```
z + 0 = 0
z + ∞ = ∞

z - ∞ = ∞  ! z ≠ ∞
∞ - z = ∞  ! z ≠ ∞

z * 0 = 0  ! z ≠ ∞
z * ∞ = ∞  ! z ≠ 0

0 / z = 0  ! z ≠ 0
z / 0 = ∞  ! z ≠ 0

z / ∞ = 0  ! z ≠ ∞
∞ / z = ∞  ! z ≠ ∞

z ^ 0 = 1  ! By definition.
0 ^ z = 0  ! z ≠ 0

1 ^ z = 1
z ^ 1 = z

z ^ ∞ = ∞  ! z ≠ 0
∞ ^ z = ∞  ! z ≠ 0
```

And only leaves the following operations as `undefined`:
```
 ∞ - ∞ = undefined
 0 * ∞ = undefined
 0 / 0 = undefined
 ∞ / ∞ = undefined
 i ^ z = undefined  ! z ≠ 1
-1 ^ z = undefined  ! z ≠ 1
-i ^ z = undefined  ! z ≠ 1
```

The resulting number system is easier to use for most applications. For
numerical analysis the ANSI plus and minus zero values are often used as a
crutch that leads to misleading convergence information for oscillating
functions. In the case of numerical analysis it is probably better to track
the course of the function as it converges than to look at the final value.

Here are a bunch of examples of numbers:
```
undefined

0

1

6.62607015E-34  ! The Planck constant.

e

π

i

πi

-i

-τi

∞

infinity

(1, -1i)

(-3, 4i)        ! An example of rectangular form.

(1.23E45e^~πi)  ! An example of polar form.
```

One final note, even though the values `-∞` and `+∞` have no meaning on the
Riemann Sphere they do have meaning on the real number line. For example, the
numbers in the range `(-∞..+∞)` include all real numbers (see the section on
[ranges](#Range) for a better understanding of this concept).

### Pattern
A pattern element is a token that represents a
[regular expression](https://github.com/google/re2/wiki/Syntax) that can be used
to match the text string patterns in other elements.
>     
>     $PATTERN: NONE | REGEX | ANY
>     
>     $NONE: "none"
>     
>     $REGEX: '"' <RUNE> '"?'
>     
>     $ANY: "any"

Each pattern is either a keyword (`none` or `any`) or a quote element followed
by a question mark. But the text string in the quotes must be a valid regular
expression.

Here are a few examples of patterns:
```
none          ! Matches no text string.

"b[aeiou]t"?  ! Matches "bat", "bet", "bit", "bot", and "but".

any           ! Matches any text string.

<-1-02-03T04:05:06.789>
```

### Percentage
A percentage element is a token that represents the normal meaning of a
percentage using the standard notation.
>     
>     $PERCENTAGE: REAL "%"

Each percentage is a real value followed by the percent sign. The actual value
of the percent is that real number divided by 100.

Here are a few examples of percentages:
```
-5%

0%

23.5%

100%

123.4%
```

### Probability
A probability element is a token that represents the standard mathematical
meaning of a probability in the range `[0..1]` of real numbers (see the
section on [ranges](#Range) if this notation is new to you).
>     
>     $PROBABILITY: FRACTION | ONE
>     
>     $ONE: "1."

Each probability is either a decimal fraction (including `.0`) or a one followed
by a decimal point (i.e. `1.`). This special notation for probabilities allows
them to be differentiated from real numbers like `0`, `0.5`, and `1`).

A few example probabilities this distinction more clear:
```
.0    ! Will never occur.

.001  ! Is unlikely to occur.

.5    ! Has an even chance of occurring.

1.    ! Will always occur.
```

### Resource
A resource element is a token that represents a _universal resource identifier_
or [URI](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier) and is used
to refer to and access anything on the web.
>     
>     $RESOURCE: "<" SCHEME ":" ["//" AUTHORITY] "/" PATH ["?" QUERY] ["#" FRAGMENT] ">"
>     
>     $SCHEME: ("a".."z" | "A".."Z") {"a".."z" | "A".."Z" | "0".."9" | "+" | "-" | "."}
>     
>     $AUTHORITY: <~("/" | EOL)>
>     
>     $PATH: {~("?" | "#" | ">" | EOL)}
>     
>     $QUERY: {~("#" | ">" | EOL)}
>     
>     $FRAGMENT: {~(">" | EOL)}

The different parts of a resource have the standard syntax and meaning. The only
thing special about the Bali Document Notation™ (Bali) for a URI is that each
resource is enclosed in angle brackets.

Here are a few examples of resources:
```
<https://google.com>

<https://github.com/bali-nebula/specifications/wiki/Language-Specification#Elements>

<mailto:craterdog@gmail.com>
```

### Symbol
A symbol element is a token that represents the name of a local component value
as compared with a [moniker](#Moniker) string which represents the name of a
global component residing in the Bali Nebula™. The component may be a variable,
attribute, parameter or procedure.
>     
>     $SYMBOL: "$" IDENTIFIER

The _name_ of the component is the symbol for that component. Each symbols is
prefixed with the a "$" character. The value of the component itself is just
the identifier part of the symbol without the "$" prefix.

A symbol is specified when a component value is being assigned to it, either
in a `let` clause or in an explicit attribute or parameter declaration. The
identifier for the symbol is used when accessing the component value associated
with it.

Most programming languages don't make the distinction between name of a
component and the value of the component, but by doing so, Bali allows symbols
to be assigned as the value of other symbols which is very powerful for certain
applications.

Here are a few examples of symbols:
```
$index

$x

$List

$getValue
```

### Tag
A tag element is a token that represents a random identifier that is guaranteed
to be unique within a sample space that is much smaller than the square root of
the total number of possible tags of the same size. This eliminates the need for
a central service for generating unique identifiers.
>     
>     $TAG: "#" <BASE32>
>     
>     $BASE32: "0".."9" | "A".."D" | "F".."H" | "J".."N" | "P".."T" | "V".."Z"

The characters used for the base 32 encoding eliminate the vowels "E", "I", "O"
and "U" to avoid confusion with zero and one and to help avoid random
(potentially offensive) words occurring.

## Strings
A string is a type of entity that is made up of a sequence of more basic values
but is treated as a single entity. Each string is immutable but its basic values
may be iterated over.
>     
>     $string: BINARY | BYTECODE | MONIKER | NARRATIVE | QUOTE | VERSION

As with elements, each string type is defined as a type of token.

### Binary
A binary string is a token that represents a sequence of bytes that have been
encoded using base 64 encoding.
>     
>     $BINARY: "'>" EOL {{SPACE} <BASE64> EOL} {SPACE} "<'"
>     
>     $BASE64: "A".."Z" | "a".."z" | "0".."9" | "+" | "/"

The binary string type is the second of three types that span multiple lines
(the others being [comments](#Comment) and [narratives](#Narrative)). As with
the other multi-line types we include as part of the delimiters angle brackets
that point in the direction of the multi-line binary string. This makes it easy
to distinguish between single line bytecode and a multi-line binary string.

Here are several examples of binary strings:
```
'>
<'  ! An empty binary string (like the contents of an empty file).

'>
    NyiXwRMG7OzG8P8y21A6lTFKWU6sFel5vCaYw1kslyq0gLkJTMHu5iNaFRwZ
<'

'>
    EEzlwvUOVeuvUfs/IbPxLTZQqSFuy50r/XLCHdtnkB/fdwTzcwd3ManlLh+G
    WnQ4dN6fednRMep1pKYUVsEXaTz63jIwM62ID0hCukrP3CRiHZwYIgKnQ00w
    Rrk30KChDM1NILvA675+T6yR7P3xg/d8v/Rd35WPe4fZ5ACLzf6J7+ZTGDws
    SZX92PsBv+4fiMG4dLUMxjnNVvN9LElT9nVy7BAB9i5PiBOr2hFuV8+FTTBy
    oE89y7SjSM7BLw7m6DEfYJf5sapuz05pythmmqcqbbU9eDWkEfLbaS5MxYdN
    JocIaQNamhzDhmriK0WEWNdUdzRC992R2ZkTYAQ8vg
<'  ! This is a multi-line binary string with 60 characters (45 bytes) per line.
```

### Bytecode
A bytecode string is a token that represents a sequence of BVM instructions
that have been encoded using base 16 (hexadecimal) encoding.
>     
>     $BYTECODE: "'" {INSTRUCTION {SPACE INSTRUCTION}} "'"
>     
>     $INSTRUCTION: BASE16 BASE16 BASE16 BASE16
>     
>     $BASE16: "0".."9" | "a".."f"

Each bytecode string is delimited by single quotes.

Here a couple examples of bytecode strings:
```
''  ! An empty bytecode string.

'a1b2 c3d4 e5f6'
```

### Moniker
A moniker string is a token that represents a sequence of names in the global
name space for components residing in the Bali Nebula™.
>     
>     $MONIKER: <"/" NAME>
>     
>     $NAME: LETTER {[SEPARATOR] (LETTER | DIGIT)}
>     
>     $SEPARATOR: "-" | "+" | "."

Each moniker is a string of names each beginning with a "/" character. Each
name must begin with a letter and may be followed by additional letters and
digits separated by optional separators.

Here are a few examples of moniker strings:
```
/bali

/bali/types/strings/Moniker/v1

/acme/products/end-of-life/WizBang1000/v1.2
```

### Narrative
A narrative string is a token that represents a sequence of unicode characters
(runes) spanning multiple lines. It is useful for capturing a text narrative
without having to escape special characters like quotes and end-of-line
(i.e. EOL) markers.
>     
>     $NARRATIVE: '">' EOL {NARRATIVE | ~'<"'} EOL {SPACE} '<"'

The narrative string type is the third of three types that span multiple lines
(the others being [comments](#Comment) and [binaries](#Binary)). As with
the other multi-line types we include as part of the delimiters angle brackets
that point in the direction of the multi-line narrative string. This makes it
easy to distinguish between a single line quote and a multi-line narrative
string. Also, as with comments, narratives strings are recursive and may embed
other narratives strings.

Here is a simple example of a narrative strings:
```
">
    Dear {guestName},
    Welcome to the Bali Nebula™ where we say "Bali is out of this World!".

    Your guide,
    The craterdog
<"
```

As shown in the example above a narrative string may contain code blocks between
curly brackets that allow the narrative to be used as a template to be filled in
at run-time by the Bali Virtual Machine™ (BVM).

### Quote
A quote string is a token that represents a sequence of unicode characters
(runes) within a pair of double quotes. They are used for capturing information
about things that don't take up more than one line.
>     
>     $QUOTE: '"' {RUNE} '"'

Here are a few examples of quote strings:
```
""  ! This is an empty quote.

"To be, or not to be, that is the question..."

"This quote contains an escaped \"."
```

### Version
A version string is a token that represents a sequence of ordinal numbers that
specify the different version levels for a version number.
>     
>     $VERSION: "v" ORDINAL {"." ORDINAL}

Since an ordinal number cannot be zero, none of the version levels can be zero.
What is the "zeroth" version of something anyway? It causes endless confusion
so we don't support such a thing.

Here are a few examples of version strings:
```
v1

v1.2

v3.16.5
```

## Ranges
A range is a type of collection that specifies a sequence of primitive values by
identifying the first and last values (i.e. the endpoints) in the range.
>     
>     $range: ( "[" | "(" ) [primitive] ".." [primitive] ( ")" | "]" )
>    
>     primitive: element | string

Each range is delimited by brackets. The type of bracket on each end of the
range determines whether or not that endpoint is included in the range.
 * `(a..b)` - Neither endpoint is included.
 * `[a..b)` - Only the left endpoint is included.
 * `(a..b]` - Only the right endpoint is included.
 * `[a..b]` - Both endpoints are included.

Primitive endpoint values are ordered and the first value must come before the
last value when listed in order.

### Interval
An interval is a range whose primitive values are discrete and can be mapped to
a subset of the integers. An interval may be iterated over since the
corresponding integers in the range can be iterated over.

Here are a few examples of intervals:
```
[1..100]    ! All ordinal numbers in the range 1 to 100.

["a".."z"]  ! All ASCII lowercase letters.

[1..+∞]     ! All ordinals.

[-∞..+∞]    ! All integers.
```

Notice that when an infinity is involved, the type of bracket determines whether
the interval is over integers or real numbers.

### Spectrum
A spectrum is a range whose primitive values are continuous and can be mapped
to arbitrarily long strings. Since the set of all strings is not discrete a
spectrum cannot be iterated over.

Here are a few examples of spectra:
```
["A".."Fe")      ! The words in a dictionary beginning with "A" and ending before "Fe".

[$red..$violet]  ! The colors of the rainbow (a literal spectrum!).

(v1.2..v1.6]     ! A range of valid version numbers.
```

### Continuum
A continuum is a range whose primitive values are continuous and can be mapped
to a subset of the real numbers. Like a spectrum, a continuum is not discrete
and cannot be iterated over.

Here are a few examples of continua:
```
[~0..~τ)    ! All legal angles where τ has the value 2π.

(0..)       ! All positive real numbers.

(..)        ! All real numbers.
```

## Collections
A collection is a type of entity that is made up of a sequence of values each of
which is a component. This recursive nature of components is what gives Bali its
descriptive power.
>     
>     $collection: series | mapping

Each collection is mutable and its values may be iterated over.

### Series
An series is a type of collection that maintains a sequence of components.
>     
>     $series: "[" components "]"
>     
>     $components:
>         component {"," component} |
>         EOL <component EOL> |
>         ! No components.

Each series is delimited by square brackets and its component can either be
listed inline (separated by commas) or with each component on a separate line.
If the values are on separate lines each component may include a trailing note.

Here are a few examples of series:
```
[$foo, $bar, $baz]  ! An inline series.

[
    $red
    $orange
    $yellow
    $green
    $blue
    $indigo  ! The forgotten color.
    $violet
]  ! A multi-line series.

[ ]  ! An empty series.
```

The examples demonstrate trailing notes on both a component and at the end of
the series.

### Mapping
A mapping is a type of collection that maintains a sequence of associations
between keys and component values.
>     
>     $mapping: "[" associations "]"
>     
>     $associations:
>         association {"," association} |
>         EOL <association EOL> |
>         ":"  ! No associations.
>     
>     $association: key ":" value
>     
>     $key: primitive
>     
>     $primitive: element | string
>     
>     $value: component

An association maintains a binding between a primitive (immutable) key and a
component value. The value part of an association may be changed but the key
part cannot.

Each mapping is delimited by square brackets and its associations can either
be listed inline (separated by commas) or with each on a separate line. If the
associations are on separate lines each may include a trailing note.

Here are a few examples of mappings:
```
[$foo: 1, $bar: 2]  ! This is an inline mapping.

[
    "pi": ~π
    "phi": φ  ! The golden mean.
    "e": e
    "ordinals": [0..)
]  ! This is a multi-line mapping.

[:]  ! This is an empty mapping.
```

Again trailing notes are demonstrated at the end of the mappings and at the
end of an association within a multi-line mapping. Also, an empty mapping is
represented as `[:]` rather than `[ ]` to distinguish it from an empty series.

## Procedures
A procedure is a type of entity that is made up of a sequence of statements that
define an algorithm for performing a task.
>     
>     $procedure: "{" statements "}"
>     
>     $statements:
>         statement {";" statement} |
>         EOL <[statement] EOL> |  ! Allows blank lines.
>         ! No statements.

The statements can be listed inline (separated by semicolons) or each on a
separate line. If the statements are on separate lines they may include a
trailing note.

### Statement
A statement describes an action to be performed by the Bali Virtual Machine™
(BVM), possibly conditionally. Most statements consists of a main clause that
defines the primary action to be performed and an optional exception handling
clause that attempts to handle any exceptions that are thrown while executing
the main clause.
>     
>     $statement: [annotation EOL] mainClause [onClause] [NOTE]

A statement can also be prefaced with an annotation and/or augmented with a
trailing note. If fact, all but the main clause of a statement is optional.

### Main Clause
The types of main clauses provide the **procedural** aspects of Bali.
>     
>     $mainClause:
>         control    |
>         assignment |
>         messaging  |
>         repository
>     
>     $control:
>         ifClause       |  ! "if" condition "do" procedure
>         selectClause   |  ! "select" target <"matching" pattern "do" procedure>
>         whileClause    |  ! "while" condition "do" procedure
>         withClause     |  ! "with" "each" item "in" sequence "do" procedure
>         continueClause |  ! "continue" "loop"
>         breakClause    |  ! "break" "loop"
>         returnClause   |  ! "return" result
>         throwClause       ! "throw" exception
>     
>     $assignment:
>         letClause         ! ["let" recipient (":=" | "?=" | "+=" | "-=" | "*=" | "/=")] expression
>     
>     $messaging:
>         postClause     |  ! "post" message "to" bag
>         retrieveClause |  ! "retrieve" recipient "from" bag
>         acceptClause   |  ! "accept" message
>         rejectClause   |  ! "reject" message
>         publishClause     ! "publish" event
>     
>     $repository:
>         checkoutClause |  ! "checkout" recipient ["at" "level" ordinal] "from" moniker
>         saveClause     |  ! "save" document "as" recipient
>         discardClause  |  ! "discard" document
>         notarizeClause    ! "notarize" document "as" moniker

Notice that control statements contain additional procedures making the
definition of a procedure recursive and providing the rich power expected of a
programming language.

The remainder of this section will focus on the syntax rules for each type of
clause starting with the control clauses and the assigment clauses, followed by the
messaging clauses and the repository clauses.

### If Clause
An _if clause_ tells the BVM to execute the specified procedure if the specified
boolean condition is true.
>     
>     $ifClause: "if" condition "do" procedure
>     
>     $condition: expression
>     
>     $procedure: "{" statements "}"

A simple example of this type of clause is as follows:
```
if size < 0 do {
    return $less
}
```

Notice that there is no `else` clause as in most other languages. The next type
of clause makes an else clause unnecessary.

### Select Clause
A _select clause_ tells the BVM to evaluate the specified target expression and
then execute the procedure associated with the first matching pattern expression
in a sequence of one or more possible pattern expressions.
>     
>     $selectClause: "select" target <"matching" pattern "do" procedure>
>     
>     $target: expression
>     
>     $pattern: expression
>     
>     $procedure: "{" statements "}"

This type of statement corresponds to a typical `switch` statement in other
programming languages.

A simple example of this type of clause is as follows:
```
select color matching $red do {
    ! Do something red.
} matching $green do {
    ! Do something green.
} matching $blue do {
    ! Do something blue.
} matching any do {
    ! Handle anything else...
}
```

In this example the value of the variable `color` is matched against three
possible symbols (`$red`, `$green` and `$blue`). The last matching block will
match `any` pattern and is like a `default` clause in most languages.

A `select` clause can also be used to implement a typical multi-conditional
if-then-else style statement as follows:
```
select true matching size < 0 do {
    let $relationship := "less than"
} matching size = 0 do {
    let $relationship := "equal to"
} matching any do {
    let $relationship := "more than"
}
```

In this case, the `select` clause causes the BVM to execute the procedure
associated with the first pattern expression that evaluates as `true` and ignore
the rest. Again, the last pattern matches anything so it corresponds to the
typical `else` part of an if-then-else statement.

### While Clause
A _while clause_ tells the BVM to repeatedly execute the specified procedure
while the specified boolean condition is true.
>     
>     $whileClause: "while" condition "do" procedure
>     
>     $condition: expression
>     
>     $procedure: "{" statements "}"

A simple example of this type of clause is as follows:
```
while size < capacity do {
    let capacity *= 2  ! Not enough room so double the capacity.
}
```

### With Clause
A _with clause_ tells the BVM to iterate through each value in the sequence
represented by an expression and perform a procedure once for each value.
>     
>     $withClause: "with" "each" item "in" sequence "do" procedure
>     
>     $item: SYMBOL
>     
>     $sequence: expression
>     
>     $procedure: "{" statements "}"

The value of each item from the sequence will be assigned to a symbol for that
item which can be then be referenced from within the procedure.

A simple example of this type of clause is as follows:
```
with each $color in list do {
    if color = $violet do {
        return color
    }
    return none
}
```

Notice in the example that the comparison of two values uses the "=" operator
rather than the "==" operator as in most other programming languages. This seems
more intuitive and easier to read. See the [expressions](#Expressions) section
for more details.

### Continue Clause
A _continue clause_ tells the BVM to go back to the start of the first statement
in the enclosing _with clause_ or _while clause_ procedure. It essentially
starts the next iteration of the enclosing loop.
>     
>     $continueClause: "continue" "loop"

A simple example of this type of clause is as follows:
```
while firstIterator.hasNext() AND secondIterator.hasNext() do {
    let first := firstIterator.getNext()
    let second := secondIterator.getNext()
    if first = second {
        continue loop  ! So far, the values are the same.
    }
    return false  ! Found a difference.
}
return true  ! All values are the same.
```

### Break Clause
A _break clause_ tells the BVM to go to the first statement following the
enclosing _with clause_ or _while clause_ procedure. It essentially exits
out of the enclosing loop.
>     
>     $breakClause: "break" "loop"

A simple example of this type of clause is as follows:
```
with each value in set do {
    if value = candidate {
        let foundIt := true
        break loop  ! No need to keep looking.
    }
}
```

### Return Clause
A _return clause_ tells the BVM to return control back to the calling procedure
with a expression as the result. The calling procedure will be the result of a
method invocation.
>     
>     $returnClause: "return" result
>     
>     $result: expression

A couple simple example of this type of clause are as follows:
```
return none  ! There was no result.

return /bali/types/strings/Binary/v1
```

### Throw Clause
A _throw clause_ tells the BVM to search the exception handler stack for the
current statement and all calling statements for an exception clause that
matches the type of the specified expression. If a matching exception clause is
found the BVM transfers control to the first statement in that exception clause.
>     
>     $throwClause: "throw" exception
>     
>     $exception: expression

An example of this clause type is as follows:
```
throw typeException
```

### Let Clause
A _let clause_ tells the BVM to evaluate an expression and optionally
assign the result to a recipient in various ways.
>     
>     $letClause: ["let" recipient (":=" | "?=" | "+=" | "-=" | "*=" | "/=")] expression

Each assignment operator has different symantics associated with it:
 * `:=` The recipient is **assigned** the value of the expression.
 * `?=` The recipient is assigned the value of the expression if it doesn't already have a value.
 * `+=` The recipient is assigned the value of the recipient **plus** the expression.
 * `-=` The recipient is assigned the value of the recipient **minus** the expression.
 * `*=` The recipient is assigned the value of the recipient **times** the expression.
 * `/=` The recipient is assigned the value of the recipient **divided by** the expression.

The symantics of the characters preceding the equals sign are consistent
throughout Bali, A colon is always used for assignment, and the arithmetic
operators are always used for arithmetic.

The recipient of an assignment can be either the name of a variable or an
indexed attribute within a named composite component. If the latter, the
attribute of the composite component is updated in place by the assignment.
>     
>     $recipient: name | attribute
>     
>     $name: SYMBOL
>     
>     $attribute: variable indices
>     
>     $variable: IDENTIFIER
>     
>     $indices: "[" expression {"," expression} "]"

Here is an example of updating some attributes of a named composite component
using let statements:
```
$heroine: [
    $firstName: "Elizabeth"
    $lastName: "Bennet"
    $address: [
        "Longbourn Estate"
        "Hertfordshire"
        "England"
    ]
]

let heroine[$lastName] := "Darcy"
let heroine[$address, 1] := "Pemberley Estate"
let heroine[$address, 2] := "Derbyshire"
```

Notice that using a sequence of indices it is possible to access any depth of
attribute within a named composite component. Also, when declaring the `$heroine`
variable a **symbol** (with a "$") is used but when accessing its attributes an
**identifier** (no "$") is used.

Since the recipient part of a let clause is optional it is possible to just have
an expression as the let clause. Here are a few examples where the recipient is
not present:
```
list.addValue(value)  ! There is no return value to assign to a recipient.
now()  ! The result of the intrinsic function is the result of the procedure.
guestName  ! The value of this variable is substituted for {guestName} in a string.
```

### Post Clause
A _post clause_ tells the BVM to evaluate an expression and post it as a message
to a shared message bag in the Bali Nebula™ referred to by another expression.
Other processes can then retrieve the message from the same bag.
>     
>     $postClause: "post" message "to" bag
>     
>     $message: expression
>     
>     $bag: expression

An example of this clause type is as follows:
```
post [
    $question: "Why aren't the messages in message bags ordered?"
    $answer: ">
        The messages are received and stored by servers that are distributed
        across the Bali Nebula™ so the order that they are received is
        meaningless, or at least "relative" according to Einstein.
    <"
] to /bali/FAQs
```

### Retrieve Clause
A _retrieve clause_ tells the BVM to evaluate an expression as a shared message
bag in the Bali Nebula™ from which to select a random message to be _leased_ to
the calling process until the lease runs out or the calling process accepts or
rejects the message. If the message is accepted it is removed permanently from
the message bag, otherwise the lease expires and the message is available to
other processes that want to retrieve it. This messaging model is derived from
the [tuple space](https://en.wikipedia.org/wiki/Tuple_space) model.
>     
>     $retrieveClause: "retrieve" recipient "from" bag
>     
>     $recipient: name | attribute
>     
>     $name: SYMBOL
>     
>     $attribute: variable indices
>     
>     $variable: IDENTIFIER
>     
>     $indices: "[" expression {"," expression} "]"
>     
>     $bag: expression

An example of this clause type is as follows:
```
retrieve $message from /acme/orders/new
```

### Accept Clause
An _accept clause_ tells the BVM that the calling process has has successfully
handled a message it retrieved from a shared message bag in the Bali Nebula™.
This causes the message to be removed permanently from the shared bag.
>     
>     $acceptClause: "accept" message
>     
>     $message: expression

An example of this clause type is as follows:
```
accept message
```

### Reject Clause
A _reject clause_ tells the BVM that the calling process was unable to handle a
message it retrieved from a shared message bag in the Bali Nebula™. This causes
the lease on the message to expire and the message to be available to other
processes for retrieval.
>     
>     $rejectClause: "reject" message
>     
>     $message: expression

An example of this clause type is as follows:
```
reject message
```

### Publish Clause
A _publish clause_ tells the BVM to evaluate an expression and publish it as a
global event to the Bali Nebula™. Other processes that are interested in that
type of event will be notified asynchronously of its occurrence.
>     
>     $publishClause: "publish" event
>     
>     $event: expression

An example of this clause type is as follows:
```
publish [
    $type: $update
    $before: /bali/types/elements/Angle/v1
    $after: /bali/types/elements/Angle/v1.1
]
```

### Checkout Clause
A _checkout clause_ tells the BVM to evaluate an expression for a citation to a
signed document in the Bali Nebula™, checkout a new draft version of that
document, assign the draft version of the document to a recipient variable or
attribute. An optional version level can be specified as a separate expression.
>     
>     $checkoutClause: "checkout" recipient ["at" "level" ordinal] "from" moniker
>     
>     $recipient: name | attribute
>     
>     $name: SYMBOL
>     
>     $attribute: variable indices
>     
>     $variable: IDENTIFIER
>     
>     $indices: "[" expression {"," expression} "]"
>     
>     $ordinal: expression
>     
>     $moniker: expression

Some examples of this clause type are as follows:
```
checkout $draft from /acme/products/WizBang1000/v1.2  ! Returns draft v1.3

checkout $draft at level 1 from /acme/products/WizBang1000/v1.2  ! Returns draft v2

checkout $draft at level 3 from /acme/products/WizBang1000/v1.2  ! Returns draft v1.2.1
```

Notice that there is never a value of 0 in a version level.

### Save Clause
A _save clause_ tells the BVM to evaluate an expression and save the resulting
draft document in the Bali Nebula™. It returns a citation to the saved document
which is assigned to the recipient variable or attribute.
>     
>     $saveClause: "save" document "as" recipient
>     
>     $document: expression
>     
>     $recipient: name | attribute
>     
>     $name: SYMBOL
>     
>     $attribute: variable indices
>     
>     $variable: IDENTIFIER
>     
>     $indices: "[" expression {"," expression} "]"

An attribute is a component within a composite component assigned to a variable.

A sequence of indices is used to identify the location of an attribute within
a composite component. Since we are accessing the value of the variable its
identifier is used rather than its name (symbol). The sequence must contain
at least one index.

Index types differ depending on the type of composite component to which the
index is referring:
 * For a string, range or series, the index must be an **ordinal** number in the
 range `[1..size]` for the size of the string, range or series.
 * For a mapping, the index must be a primitive entity type and must match one
 of the keys in the mapping.

A couple of examples of this clause type are as follows:
```
save draft as $citation

save drafts[current] as citations[current]
```

### Discard Clause
A _discard clause_ tells the BVM to evaluate an expression and discard the draft
document from the Bali Nebula™ associated with the resulting citation.
>     
>     $discardClause: "discard" document
>     
>     $document: expression

An example of this clause type is as follows:
```
discard $citation  ! The citation was to a draft document.
```

### Notarize Clause
A _notarize clause_ tells the BVM to evaluate an expression, digitally notarize
the resulting draft document, and save it permanently in the Bali Nebula™ as a
signed document associated with a global moniker expression.
>     
>     $notarizeClause: "notarize" document "as" moniker
>     
>     $document: expression
>     
>     $moniker: expression

An example of this clause type is as follows:
```
notarize report as /cool-things-R-us/reports/2020/Q3/v1.4
```

### On Clause
An _on clause_ is an optional clause following a main clause that tells the
BVM what to attempt to do when failure (exception or system error) occurs during
the execution of the main clause. It provides at least one pattern to compare
the cause of the failure to and an associated procedure to be executed if the
pattern matches.
>     
>     $onClause: "on" failure <"matching" pattern "do" procedure>
>     
>     $failure: SYMBOL
>     
>     $pattern: expression
>     
>     $procedure: "{" statements "}"

An example of this clause type is as follows:
```
on $exception matching rangeException do {
    ! Handle a range exception.
} matching typeException do {
    ! Handle a type exception.
} matching systemException do {
    ! Handle a system exception.
} matching any do {
    ! Handle anything else...
}
```

## Expressions
An expression is a fundamental building block for many of the statements defined
above. Each expression type returns a value at run-time usually after completing
some simple processing to determine the value.
>     
>     $expression:
>         component    |  ! entity [context] [NOTE]
>         intrinsic    |  ! function arguments
>         variable     |  ! IDENTIFIER
>         precedence   |  ! "(" expression ")"
>         dereference  |  ! "@" expression
>         invocation   |  ! target ("." | "<-") method arguments
>         subcomponent |  ! composite indices
>         chaining     |  ! expression "&" expression
>         exponential  |  ! expression "^" expression
>         inversion    |  ! ("-" | "/" | "*") expression
>         arithmetic   |  ! expression ("*" | "/" | "//" | "+" | "-") expression
>         magnitude    |  ! "|" expression "|"
>         comparison   |  ! expression ("<" | "=" | ">" | "≠" | "IS" | "MATCHES") expression
>         complement   |  ! "NOT" expression
>         logical         ! expression ("AND" | "SANS" | "OR" | "XOR") expression

The expression types listed above are in the order of their precedence. All
expression types are **left** associative meaning that an expression like
`x ^ y ^ z` will be interpreted as `(x ^ y) ^ z` rather than `x ^ (y ^ z)`. That being
the case it is better to document the intended precedences explicitly using
parentheses which results in clearer code anyway.

The `component` and `variable` types have been defined earlier in this document.
Components make up nearly everything in Bali and variables refer to components.
The value of the variable is returned when a variable is used in an expression.
The rest of the expression types listed above are defined in full detail in the
next sections.

### Intrinsic Expression
An intrinsic expression calls a named intrinsic function with optional arguments
and returns the result of the call as the value of the expression.
>     
>     $intrinsic: function arguments
>     
>     $function: IDENTIFIER
>     
>     $arguments: "(" [expression {"," expression}] ")"

The name of the intrinsic function is just a token containing the identifier for
the function. The arguments are expressions listed inline and separated by
commas. The number of arguments may be zero but the round brackets in the
function expression are required.

Here are some simple examples of intrinsic expressions:
```
now()

sine(~π / 2)

sum(x, y)

setValue(series, index, value)
```

### Precedence Expression
When the default precedence ordering and associativity of the expression types
listed above is not what is required, an explicit precedence can be stated by
embedding it in round brackets.
>     
>     $precedence: "(" expression ")"

Here are a few examples of explicit precedence expressions:
```
NOT (a AND b)

x * (y + z)

(z ^ n) + 1
```

### Dereference Expression
When the result of an expression references something else, it can be
dereferenced by prepending an "@" to the expression.
>     
>     $dereference: "@" expression

Here are a few examples of dereferencing expressions:
```
@nextSymbol

@<https://google.com>

@/bali/types/elements/Number/v1
```

### Invocation Expression
A method defined within a type can be invoked either synchronously (with a
"." operator) or asynchronously (with a "<-" operator) by sending a message to
the result of an expression that is the target of the message. The message may
include arguments which are passed along with the message.  The component that
receives the message then executes the method with the same name defined in the
component's type definition. The result of the method invocation is returned
as the result of the expression. If the message is sent asynchronously no result
is returned.
>     
>     $invocation: target ("." | "<-") method arguments
>     
>     $target: expression
>     
>     $method: IDENTIFIER
>     
>     $arguments: "(" [expression {"," expression}] ")"

The message itself is just a token containing the identifier for the message.
The syntax for the arguments is the same as is defined above for intrinsic
expressions.

Here are a few examples of message expressions:
```
binary.getSize()

list<-addValue(value)

catalog.setValue(key, value)
```

### Subcomponent Expression
Composite components consisting of collections and strings are made up of values
that are organized in a hierarchy. A specific subcomponent within the hierarchy
can be retrieved by applying implicit or explicit indices to a composite
expression.
>     
>     $subcomponent: composite indices
>     
>     $composite: expression
>     
>     $indices: "[" expression {"," expression} "]"

A sequence of index expressions is used to identify the location of the
subcomponent within the composite component. The sequence of indices must
contain at least one index.  Index types differ depending on the type of
composite component to which the index is referring:
 * For a string, range or series, the index must be an **ordinal** number in the
 range `[1..size]` for the size of the string, range or series.
 * For a mapping, the index must be a primitive entity type and must match one
 of the keys in the mapping.

In either case, the indices can be used to traverse a composite component to
retrieve a specific subcomponent from the composite component.

Here are a few examples of subcomponent expressions:
```
colors[index]

order[$address]

customers[175, $firstName]
```

### Chaining Expression
Sequential components can be chained together to form longer sequences using the
chain operator.
>     
>     $chaining: expression "&" expression

This operator results in a call to the intrinsic function `chain(first, second)`.

Here are a few examples of chaining expressions:
```
firstName & lastName

[1, 2, 3] & [4, 5, 6]

existingCustomers & newCustomers
```

### Exponential Expression
The mathematical operation of raising a base number to an exponential power is
performed using a power operator.
>     
>     $exponential: expression "^" expression

This operator results in a call to the intrinsic function `power(base, exponent)`.

Remember that the syntax for this rule is **left** associative. This is different
than some programming languages that make it **right** associative. Parentheses
should be used to make clear the meaning.

Here are a few examples of exponential expressions:
```
2 ^ (n - 1)

e ^ x

(a + b) ^ c
```

### Inversion Expression
Bali provides three different inversion operators.
>     
>     $inversion: ("-" | "/" | "*") expression

Each operator results in a call to an intrinsic function:
 * `-` (additive) calls `inverse(number)`
 * `/` (multiplicative) calls `reciprocal(number)`
 * `*` (complex) calls `conjugate(number)`

Here are a few examples of inversion expressions:
```
-x

/50%      ! This results in 200%

*(3, 4i)  ! This results in (3, -4i)
```

### Arithmetic Expression
The standard arithmetic operations are supported using arithmetic operators.
>     
>     $arithmetic: expression ("*" | "/" | "//" | "+" | "-") expression

Each operator results in a call to an intrinsic function:
 * `*` calls `product(first, second)`
 * `/` calls `quotient(first, second)`
 * `//` calls `remainder(first, second)`
 * `+` calls `sum(first, second)`
 * `-` calls `difference(first, second)`

Note that because each of these operators have the same precedence, and all
expression types are **left** associative, the expression `a + b * c` is
interpreted as `(a + b) * c` rather than `a + (b * c)` as it would be from a
mathematical point-of-view. Therefore, we must make clear the intended
precedences using **explicit** parentheses which is in general a good practice
anyway.

Here are a few examples of arithmetic expressions:
```
2 * ~π

opposite / adjacent

value // base

(a * b) + (c * d)

1 - x
```

### Magnitude Expression
The mathematical norm of a complex number is often known as its _magnitude_.
>     
>     $magnitude: "|" expression "|"

The magnitude expression results in a call to the intrinsic function
`magnitude(component)`

Here are a few examples of magnitude expressions:
```
|x|

|(3, -4i)|  ! The result is 5.

|(1, ~πi)|   ! The result is 1.
```

### Comparison Expression
There are several ways to compare two expressions using a comparison operator.
>     
>     $comparison: expression ("<" | "=" | ">" | "≠" | "IS" | "MATCHES") expression

Each operator results in one or more calls to an intrinsic function:
 * `<` calls `isLess(first, second)`
 * `=` calls `areEqual(first, second)`
 * `>` calls `isMore(first, second)`
 * `≠` calls `not(areEqual(first, second))`
 * `IS` calls `areSame(first, second)`
 * `MATCHES` calls `doesMatch(component, pattern)`

Here are a few examples of comparison expressions:
```
n < 0

size = 0

angle > ~π

0 ≠ ∞

@thisMoniker IS @thatMoniker  ! The two monikers reference the same component.

string MATCHES pattern
```

### Complement Expression
A logical complement of an expression is supported using the complement operator.
>     
>     $complement: "NOT" expression

This operator results in a call to the intrinsic function `not(component)`.

Here are a few examples of complement expressions:
```
NOT true

NOT aBoolean

NOT aProbability
```

### Logical Expression
The standard logic operations are supported using logical operators.
>     
>     $logical: expression ("AND" | "SANS" | "OR" | "XOR") expression

Each operator results in a call to an intrinsic function:
 * `AND` calls `and(first, second)`
 * `SANS` calls `sans(first, second)`
 * `OR` calls `or(first, second)`
 * `XOR` calls `xor(first, second)`

Note, the `a SANS b` operation is equivalent to `a AND NOT b`. And the `a XOR b`
operation is equivalent to `(a SANS b) OR (b SANS a)`.

## Etc.
This final section documents the rest of the token fragments that are used to
define the rules and tokens defined above. It completes the formal language
specification.

### Delimiter
A delimiter is a token that separates other tokens used during parsing.
>     
>     $DELIMITER: 
>         "~" | "}" | "|" | "{" | "^" | "]" | "[" | "@" | "?=" | ">" | "=" | "≠" | "<-" | "<" |
>         ";" | ":=" | ":" | "/=" | "//" | "/" | ".." | "." | "-=" | "-" | "," | "+=" | "+" |
>         "*=" | "*" | ")" | "(" | "&" | "NOT" | "AND" | "SANS" | "OR" | "XOR" | "IS" | "MATCHES"

### EOL
An end-of-line character is a token that is used for separating multi-line
parameters, associations, components, and statements. It is also used as a token
fragment for notes, narratives and comments.
>     
>     $EOL: "\n"

### Float
A float is a token fragment that is used to represent floating point numbers. It
is a magnitude with an optional prepended sign.
>     
>     $FLOAT: [SIGN] MAGNITUDE

Here are a few examples of this token type:
```
42

-π

φ

5.32E-10

-1.23E45
```

### Fraction
A fraction is a token fragment that is used to construct other numeric tokens.
>     
>     $FRACTION: "." <"0".."9">

Note that a fraction with a value like `.000` is valid since it may be used to
designate the number of significant digits in a floating point number.

### Identifier
An identifier is a token that is used to represent the name of variables,
functions, and messages. It is also used as a token fragment for symbols.
>     
>     $IDENTIFIER: LETTER {LETTER | DIGIT}

Here are a few examples of this token type:
```
base32

世界

sum

getSize

EOL
```

### Imaginary
An imaginary is a token fragment that is used in numeric token types.
>     
>     $IMAGINARY: [SIGN] [MAGNITUDE] "i"

Here are a few examples of this token type:
```
i

-i

1.23E45i
```

### Infinity
An infinite value is a token fragment that is used in numeric token types.
>     
>     $INFINITY: [SIGN] ("infinity" | "∞")

### Keyword
A keyword is a token that is used in the construction of statements and
expressions.
>     
>     $KEYWORD:
>         "accept" | "as" | "at" | "break" | "checkout" | "continue" | "discard" | "do" | "each" | "from" |
>         "if" | "in" | "let" | "level" | "loop" | "matching" | "notarize" | "on" | "post" | "publish" |
>         "reject" | "retrieve" | "return" | "save" | "select" | "throw" | "to" | "while" | "with"

### Magnitude
A magnitude is a token fragment that is used in various numeric token types.
>     
>     $MAGNITUDE: E | PI | PHI | TAU | SCALAR
>     
>     $E: "e"
>     
>     $PI: "pi" | "π"
>     
>     $PHI: "phi" | "φ"
>     
>     $TAU: "tau" | "τ"
>     
>     $SCALAR: (ZERO FRACTION | ORDINAL [FRACTION]) [EXPONENT]
>     
>     $EXPONENT: "E" [SIGN] ORDINAL

### Ordinal
An ordinal is a token fragment that is used to construct other numeric tokens.
It represents a positive integer so zero is not an ordinal.
>     
>     $ORDINAL: "1".."9" {"0".."9"}

### Real
A real is a token fragment that is used in numeric token types.
>     
>     $REAL: ZERO | FLOAT | INFINITY | UNDEFINED

Here are a few examples of this token type:
```
0

1.23E45i

∞

undefined
```

### Rune
A rune is a token fragment that represents any unicode character except an
unescaped double quote or an end-of-line character.
>     
>     $RUNE: ESCAPE | ~('"' | EOL)
>     
>     $ESCAPE: '\' ('\' | 'a' | 'b' | 'f' | 'n' | 'r' | 't' | 'v' | '"' | "'" | UNICODE)
>     
>     $UNICODE:
>         "u" BASE16 BASE16 BASE16 BASE16 |
>         "U" BASE16 BASE16 BASE16 BASE16 BASE16 BASE16 BASE16 BASE16

### Sign
A sign is a token fragment that is either a plus sign or minus sign. It is used
in numeric tokens.
>     
>     $SIGN: "+" | "-"

### Space
A space is a token fragment that is used in the definition of the multi-line
token types ([binary](#Binary), [comment](#Comment) and [narrative](#Narrative)).
>     
>     $SPACE: " "

### Undefined
An undefined value is a token fragment that is used in numeric token types.
>     
>     $UNDEFINED: "undefined"

### Zero
A zero is a token fragment that is used in numeric token types.
>     
>     $ZERO: "0"

