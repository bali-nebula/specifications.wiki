<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### _\* \* \* NOTICE \* \* \*_
_This project is still under development and is for reference purposes only. If
you are interested in this project or have suggestions on how to improve it feel
free to contact us at [craterdog@gmail.com](mailto:craterdog@gmail.com)._

### Account Management
The account management use cases allow a trusted person to manage their Bali
Nebula™ account containing monetary tokens purchased from a digital banker.
These tokens are used to pay for processing time in the Bali Nebula™ but also
may be used to purchase products and services from other trusted people in a
fraud-proof manner.
 * [Open Account](docs/images/OpenAccount.jpg)
 * [Purchase Tokens](docs/images/PurchaseTokens.jpg)
 * [Sell Tokens](docs/images/SellTokens.jpg)
 * [Update Account](docs/images/UpdateAccount.jpg)
 * [Transfer Tokens](docs/images/TransferTokens.jpg)
 * [Close Account](docs/images/CloseAccount.jpg)

### Document Management
The document management use cases allow a trusted person to maintain notarized
documents using the document repository located in the Bali Nebula™.  Documents
are versioned and may be in a draft or committed state.  Once committed that
version of the document cannot be modified or deleted.
 * [Create Draft](docs/images/CreateDraft.jpg)
 * [Save Draft](docs/images/SaveDraft.jpg)
 * [Discard Draft](docs/images/DiscardDraft.jpg)
 * [Commit Document](docs/images/CommitDocument.jpg)
 * [Retrieve Document](docs/images/RetrieveDocument.jpg)
 * [Checkout Document](docs/images/CheckoutDocument.jpg)

### Message Management
The message management use cases allow a trusted person or other process managed
by the Bali Nebula™ to post messages to other people or processes, and to
publish events of interest to any potentially interested party.  When a message
is removed from a message bag, a lease time for that message is set.  If the
message has not been accepted or rejected before the lease expires, the message
is placed back onto the bag for processing by another process.
 * [Publish Event](docs/images/PublishEvent.jpg)
 * [Post Message](docs/images/PostMessage.jpg)
 * [Retrieve Message](docs/images/RetrieveMessage.jpg)
 * [Accept Message](docs/images/AcceptMessage.jpg)
 * [Reject Message](docs/images/RejectMessage.jpg)
 * [Expire Lease](docs/images/ExpireLease.jpg)

### Process Management
The process management use cases cover how the Bali Nebula™ reacts when a new
event or message is placed into a bag.  For an event, all interested parties are
notified by a separate message being sent to each party.  For a message, if the
target of the message is a notarized document then the method of dealing with
the message is defined in the type document for the target document.
 * [Process Event](docs/images/ProcessEvent.jpg)
 * [Process Message](docs/images/ProcessMessage.jpg)
