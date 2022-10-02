<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### _\* \* \* NOTICE \* \* \*_
_This project is still under development and is for reference purposes only. If
you are interested in this project or have suggestions on how to improve it feel
free to contact us at [craterdog@gmail.com](mailto:craterdog@gmail.com)._

### Welcome
The _Bali Nebula™_ project defines a high level, secure, scalable cloud-based
operating system, that is [currently](https://github.com/craterdog-bali/aws-bali-nebula/wiki)
located in the [Amazon Web Services](https://aws.amazon.com/) (AWS) cloud. The
Bali Nebula™ operating system significantly uplevels the concepts found in a
typical operating system:

| A Typical Operating System   | The Bali Nebula™          |
|:----------------------------:|:-------------------------:|
| CPU registers                | local variables           |
| interrupt handlers           | global event notification |
| inter-process communication  | global messaging          |
| memory management            | document management       |
| file system                  | document repository       |
| filename                     | global namespace          |
| inode                        | document citation         |
| access control               | digital notary            |
| terminal windows             | browser interface         |

As shown in the table above, the Bali Nebula™ is _document_ based rather than
file based. Each document is digitally notarized to prove ownership and
eliminate the possiblility of fraud. The documents are defined using
[Bali Document Notation™](Language-Specification) (BDN) which provides a rich
set of entity types that can be used to document information and processes.
These "smart" documents can then be compiled, stored and executed in the Bali
Nebula™. Documents are referenced using trusted document citations which are
stored in a global namespace.

The Bali Nebula™ uses instances of the Bali Virtual Machine™ (BVM) to execute
the procedures defined in a compiled document. The instruction set for the BVM
deals with things in the right hand column above, not the left. Bali Document
Notation™ (BDN) was designed to be compiled to run directly on the BVM.

### An Example Document
To whet your appetite, here is a short example document that demonstrates the
use of some of the more common component types available in BDN:
```
[
    $transactionId: #LYZ6PJ9GBABSF18MQMBSJDV7KAPV4MS7
    $timestamp: <2017-12-30T17:38:35.726>(
        $city: $Madrid
        $country: $Spain
    )
    $consumer: [
        $accountId: #SFNYCS6WTNCAVQ43DDS9HQJQX2A1XAPZ
        $email: <mailto:jane.smith@gmail.com>
    ]
    $merchant: [
        $accountId: #GYR0D0N7D7RGLAMM50TA7YYP9TRCYFF0
        $name: "Cool Deals R Us"
    ]
    $items: [
        [
            $name: "Hover Board"
            $version: v2.65
            $quantity: 1
            $price: 142.15($currency: $USD)
        ]
        [
            $name: "Hover Battery Packs"
            $version: v15.3.7
            $quantity: 2
            $price: 16.75($currency: $USD)
        ]
    ]
    $tax: 10.77($currency: $EUR)
    $total: 184.62($currency: $EUR)
]($type: /acme/accounting/Transaction/v3.4)
```

The document was defined using [Bali Document Notation™](Language-Specification)
(BDN) and is fairly self explanatory. It captures the transaction information
associated with a payment from a consumer to a merchant. The example has been
simplified a bit but gives you the gist of the rich component types available
from this project.

### The Dependency Pyramid
The Bali Nebula™ itself consists of the following modules:

![Pyramid](docs/images/Pyramid.jpg)

The dependencies between modules in the pyramid are from top-to-bottom and from
right-to-left. We will work through them in the reverse direction.

### Bali Document Notation
The foundation of the pyramid is BDN itself. It defines the element, string and
collection types that are used to construct all documents. It also provides
round-trip parsing and formatting capabilities to allow documents to be turned
into components and components rendered as documents.

![Lifecycle](docs/images/Lifecycle.jpg)

No information is lost during these round-trip translations.

#### Elements
Each type of element is atomic and immutable. Elements are used as building
blocks for composite components. The element types are as follows:
 * Angle - mathematical angles in the range [0..2π) radians
 * Boolean - the traditional boolean values of `true` and `false`
 * Duration - a duration of time independent of date or location
 * Moment - a moment in time relative to Greenwich, England
 * Number - a mathematical number mapped to the complex Riemann sphere
 * Pattern - a regular expression pattern used for matching text strings
 * Percentage - a normal percentage value
 * Probability - a mathematical probability in the range [0..1]
 * Resource - a web resource (URI)
 * Symbol - the identifying name for a variable, method, function, etc.
 * Tag - a potentially galactically unique random identifier

#### Strings
Each type of string is also immutable but may be seen as a sequence of some
more basic type of information that can be iterated over like bytes, ordinal
numbers, unicode characters (runes), or names in a name space. The string types
are as follows:
 * Binary - an encoded string of binary bytes
 * Moniker - an identifier referencing a citation in a global namespace
 * Narrative - a multiline quoted text string
 * Quote - a singleline quoted text string
 * Version - a version string made of ordinal version numbers

#### Collections
Each type of collection is a sequence of components of any type. Collections are
the only types that are mutable. The collection types are as follows:
 * Catalog - a sequence of associations between keys and values
 * List - a sortable sequence of items
 * Queue - a sequence of items with first-in-first-out semantics
 * Range - a sequence of items defined by its first and last item
 * Set - an ordered sequence of unique items
 * Stack - a sequence of items with last-in-first-out semantics

### Key Modules
The modules listed on the second tier of the pyramid operate on documents that
contain BDN. The dependencies for these modules go from right-to-left and each
depends on BDN.

#### Bali Digital Notary
The first module on the second tier is the Bali Digital Notary. This module
allows a person or process to digitally notarize a document in a way that cannot
be forged or modified later without detection. The digital notary generates a
cryptographic key pair consisting of a
[private notary key](docs/examples/NotaryKey.bali) and its corresponding
[public notary certificate](docs/examples/NotaryCertificate.bali). The private
notary key is used to generate a notary seal on a
[notarized document](docs/examples/NotarizedDocument.bali). The public notary
certificate which resides in the Bali Nebula™ is available to anyone with a
[document citation](docs/examples/DocumentCitation.bali) to the certificate can
be used to verify the notary seal on the document. If the document gets modified
in any way after it was notarized the notary seal verification will fail.

#### Bali Document Storage
All draft documents and notarized documents reside in a document repository in
the Bali Nebula™. This repository verifies any notary seals prior to storing a
document away. Draft documents may be changed and deleted at will. But once a
draft document has been notarized, that version of the document cannot be
changed or deleted. This ensures that there is an audit trail of everything that
goes on in the Bali Nebula™.

Documents can also be used as messages between processes or to announce that an
event has occurred. These types of documents are placed in shared global message
bags or in a single global event bag with which interested parties can register
their interest in being notified automatically when certain types of events
occur.

Bags are like shared queues but the order of the messages or events removed from
a bag is random and may not be in the same as the order in which they were put
into the bag. This is a requirement of a truly scalable shared collection of
things. To badly paraphrase Einstein:
> "The order in which things occur in a globally distributed system is relative."

#### Bali Type Compiler
BDN allows new component types to be defined including methods and functions
associated with each type. The procedures defining what each method and fuction
does may be compiled using the Bali Type Compiler. The compiler adds to the type
document the assembly instructions for each procedure. The assembly instructions
generated by the compiler are easy-to-read and available in each compiled type
document. The instructions operate on the higher-level concepts listed in the
right hand column of the table at the top of this page.

Here is a quick example of the instructions generated for the
`/bali/types/abstractions/Collection/v1` `$addItems` method:
```
	1.WithStatement:
	PUSH ARGUMENT $items
	SEND $iterator TO COMPONENT
	SAVE VARIABLE $iterator-2
	
	1.1.ConditionClause:
	LOAD VARIABLE $iterator-2
	SEND $hasNext TO COMPONENT
	JUMP TO 1.WithStatementDone ON FALSE
	LOAD VARIABLE $iterator-2
	SEND $next TO COMPONENT
	SAVE VARIABLE $item
	
	1.1.1.EvaluateStatement:
	PUSH ARGUMENT $target
	LOAD VARIABLE $item
	CALL $addItem WITH 2 ARGUMENTS
	SAVE VARIABLE $result-1
	
	1.ConditionRepeat:
	JUMP TO 1.1.ConditionClause
	
	1.WithStatementDone:
	JUMP TO NEXT INSTRUCTION
	
	2.ReturnStatement:
	PUSH ARGUMENT $target
	PULL RESULT
```

As you can see these instructions are no where near as cryptic as the assembly
instructions for all contemporary microprocessors and most virtual machines.

Once the compiler has generated the assembly instructions for a procedure, the
assembler then adds the corresponding bytecodes for each instruction to complete
the [compiled type document](docs/examples/CollectionType.bali).

#### Bali Virtual Machine
A compiled document is notarized and cannot be changed once it has been
compiled. This allows it to be run on an instance of the Bali Virtual Machine™
(BVM) in the Bali Nebula™ without first requiring code validation checks.

The Bali Virtual Machine™ (BVM) itself is a simple high level virtual processor
with only eight instruction types each with four modifiers:
 * `JUMP` - jump to another instruction
 * `PUSH` - push something onto a stack
 * `PULL` - pull something off of a stack
 * `LOAD` - load something from the Bali Nebula™
 * `SAVE` - save something to the Bali Nebula™
 * `DROP` - drop something from the Bali Nebula™
 * `CALL` - call an intrinsic function
 * `SEND` - send a message to something

With these eight instruction types the compiler can implement any procedure
defined using BDN.

### Nebula Service

### Nebula Applications

### In Summary
Bali Document Notation™ is a bit like [JSON](https://www.json.org/) on steroids.
It supports a much richer set of primitive element and collection types (22 types
in all) compared with JSON's five total types. And just as JavaScript extends
JSON to support functions, the Bali Document Notation™ provides a rich set of
procedural constructs that make managing the components in the cloud simple and
secure.

To dive in deeper on the parts of the project that interest you most, click on
links listed in the side bar in the upper right corner [↗️](Home) of this page.
