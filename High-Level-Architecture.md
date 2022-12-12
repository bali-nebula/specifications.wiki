<img src="https://craterdog.com/images/CraterDog.png" width="50%">

### _\* \* \* NOTICE \* \* \*_
_This project is still under development and is for reference purposes only. If
you are interested in this project or have suggestions on how to improve it feel
free to contact us at [craterdog@gmail.com](mailto:craterdog@gmail.com)._

### Dependency Pyramid
With the [use cases](Use-Case-Model) in mind we can define a high level architecture
for the Bali Nebula™ consisting of the following pyramid of tiered dependencies:

![Pyramid](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/Pyramid.jpg)

The dependencies between modules in the pyramid above are from top-to-bottom and
from right-to-left. We will walk through them in the reverse direction of
dependency from bottom-up.

### Component Framework
The foundation tier of the pyramid is a Component Framework defining the
element, string, and collection types that are used to construct all components
that reside in the Bali Nebula™. It also provides round-trip formatting and
parsing capabilities to allow components to be rendered as documents and
documents to be parsed into components. All documents are created using
[_Bali Document Notation™_](Language-Specification) (or "Bali" for short).

![Lifecycle](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/Lifecycle.jpg)

No information is lost during these round-trip translations.

#### Elements
Each type of element is atomic and immutable. Elements are used as building
blocks for composite components. The element types are as follows:
 * **Angle** - mathematical angles in the range [0..2π) radians
 * **Boolean** - the traditional boolean values of `true` and `false`
 * **Duration** - a duration of time independent of date or location
 * **Moment** - a moment in time relative to Greenwich, England
 * **Number** - a mathematical number mapped to the complex Riemann sphere
 * **Pattern** - a regular expression pattern used for matching text strings
 * **Percentage** - a normal percentage value
 * **Probability** - a mathematical probability in the range [0..1]
 * **Resource** - a web resource (URI)
 * **Symbol** - the identifying name for a variable, method, function, etc.
 * **Tag** - a potentially galactically unique random identifier

#### Strings
Each type of string is also immutable but may be seen as a sequence of some
more basic type of information that can be iterated over like bytes, ordinal
numbers, unicode characters (runes), or names in a name space. The string types
are as follows:
 * **Binary** - an encoded string of binary bytes
 * **Moniker** - an identifier referencing a citation in a global namespace
 * **Narrative** - a multiline quoted text string
 * **Quote** - a singleline quoted text string
 * **Version** - a version string made of ordinal version numbers

#### Collections
Each type of collection is a sequence of components of any type. Collections are
the only types that are mutable. The collection types are as follows:
 * **Catalog** - a sequence of associations between keys and values
 * **List** - a sortable sequence of items
 * **Queue** - a sequence of items with first-in-first-out semantics
 * **Range** - a sequence of items defined by its first and last item
 * **Set** - an ordered sequence of unique items
 * **Stack** - a sequence of items with last-in-first-out semantics

### Key Modules
The modules listed on the second tier of the pyramid operate on components
created using the Component Framework and documents defined using Bali Document
Notation™ (Bali). The dependencies for these modules go from right-to-left and
each one depends on the Component Framework.

#### Digital Notary
The first module on the second tier of the pyramid is the Digital Notary.
This module allows a person or process to digitally notarize a document in a way
that cannot be forged or modified later without detection.

The digital notary generates a cryptographic key pair consisting of a
[private notary key](docs/examples/NotaryKey.bali) and its corresponding
[public notary certificate](docs/examples/NotaryCertificate.bali). The private
notary key is used to generate a notary seal on a
[notarized document](docs/examples/NotarizedDocument.bali).

The public notary certificate which resides in the Bali Nebula™ is available to
anyone with a [document citation](docs/examples/DocumentCitation.bali) to the it
and can be used to verify the notary seal on the document. If the document gets
modified in any way after it was notarized the notary seal verification will
fail.

The technical details of all this are completely hidden from anyone defining
Bali documents. The benefits of it are not. No more fraud or identity theft.

#### Document Storage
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

#### Type Compiler
Bali Document Notation™ (Bali) allows new component types to be defined including
methods and functions associated with each type. The procedures defining what
each method and fuction does may be compiled using the Type Compiler. The
compiler adds to the type document the assembly instructions for each procedure.
The assembly instructions generated by the compiler are easy-to-read and
available in each compiled type document. The instructions operate on the
higher-level concepts listed in the right hand column of the table at the top of
this page.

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

#### Virtual Machine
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
defined using Bali Document Notation™ (Bali).

### Nebula Services
The third tier of the pyramid are the actual Nebula Services running in
the cloud. It depends on all modules in the tiers below it in the pyramid.
The Nebula Services provide three main functions.

#### Account Management
The Nebula Services provide everything needed to enable trusted identities.
People and processes can create accounts with the Bali Nebula™ giving them
access to the documents managed by the Bali Nebula™ as well as processing time
on the Bali Virtual Machine™ instances.

Each account maintains a balance of digital tokens that are used to pay for
access to documents and processing time. This is reminiscent of the old
(ancient?) mainframe time-sharing model for computing. But the pay-per-use
cloud model is very efficient and allows people and companies to get started
with the Bali Nebula™ with very low overhead costs. It also allows the Bali
Nebula™ to be self-funding.

The person or process accessing the Bali Nebula™ authenticates themselves
using the Nebula Services each time they make a web request on it by digitally
notarizing the request (which is a Bali document) using their private notary
key. All documents and message bags managed by the Nebula Services are
protected using _role based access control_ (RBAC). Because the service ensures
trusted identities the access control is very secure.

And finally, every request that is made by an account is stored in a transaction
ledger that captures what was requested and how many digital tokens it cost the
account. This audit trail is permanent and irrefutable.

For more details on the account management aspects of the Nebula Services
see the relevant [use cases](Use-Case-Model#Account-Management).

#### Document Management
The Nebula Services provide a document repository in which all draft and
[notarized documents](docs/examples/NotarizedDocument.bali) are stored.
[Citations](docs/examples/DocumentCitation.bali) to specific versions of
notarized documents are stored in a global namespace and can be used to
reference and retrieve these documents.

Messages and events are special types of notarized documents that are stored and
retrieve from the document repository. Unlike normal notarized documents,
messages and events are not directly accessable and are managed by the Nebula
Services as part of the message processing activities.

For more details on the document management aspects of the Nebula Services
see the relevant [use cases](Use-Case-Model#Document-Management).

#### Message Processing
Clients, using their browsers, and processes running in the Bali Nebula™ can
post messages to and retrieve messages from shared message bags. Messages can
also be sent to a document causing the Nebula Services to execute the
method associated with the message in the type definition for that document.

Clients and processes can also post events to the global event bag and the 
Nebula Services will notify all interested clients and processes that the event
has occurred.

For more details on the message processing aspects of the Nebula Services
see the relevant [use cases](Use-Case-Model#Message-Processing).

### Nebula Applications
The top tier of the pyramid shows a few of the next generation applications that
the Bali Nebula™ was designed to enable. Each addresses current needs in our
society and its systems:
 * **Trusted Identities** - Once we have a way to prove we are who we say we are, we
 no longer need to protect things like our birth date, tax identification
 number, credit card numbers, bank account numbers, etc.
 * **Digital Elections** - When we can prove who someone is and prove that they only
 voted once on a given issue in an election, the results of an election are
 irrefutable.
 * **Cryptocurrencies** - Scalable cryptocurrencies (real ones, not imaginary ones
 like Bitcoin) with unimpeachable transaction logs attached to each account will
 virtually eliminate all fraud (today a trillion dollar business) and simplify
 the preparation and filing of taxes to the point where organizations like the
 IRS are no longer needed.
 * **Digital Banking** - With trusted identities and cryptocurrencies the role of a
 bank is reduced to the handling of loans. And even that gets much simpler when
 unimpeachable transaction logs are available for the people and organizations
 that are seeking a loan.
 * **Secure Messaging** - Adding in point-to-point encryption to the Bali Nebula™
 provides everything needed to implement secure messaging apps like Signal.
 * **Virtual Marketplaces** - Put all these things together and we arrive at a next
 generation virtual marketplace where the pay-per-use model pays the author of
 a popular component type a percentage of the digital tokens that are charged
 each user of the component type, all automatically.

The scope of these possible next generation applications is astonishing. They
will change everything about how we live and think.
