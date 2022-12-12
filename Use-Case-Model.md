<img src="https://craterdog.com/images/CraterDog.png" width="50%">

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
 * [Open Account](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/OpenAccount.jpg)
 * [Purchase Tokens](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/PurchaseTokens.jpg)
 * [Sell Tokens](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/SellTokens.jpg)
 * [Update Account](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/UpdateAccount.jpg)
 * [Transfer Tokens](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/TransferTokens.jpg)
 * [Close Account](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/CloseAccount.jpg)

### Document Management
The document management use cases allow a trusted person to maintain notarized
documents using the document repository located in the Bali Nebula™.  Documents
are versioned and may be in a draft or committed state.  Once committed that
version of the document cannot be modified or deleted.
 * [Create Draft](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/CreateDraft.jpg)
 * [Save Draft](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/SaveDraft.jpg)
 * [Discard Draft](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/DiscardDraft.jpg)
 * [Commit Document](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/CommitDocument.jpg)
 * [Retrieve Document](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/RetrieveDocument.jpg)
 * [Checkout Document](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/CheckoutDocument.jpg)

### Message Processing
The message processing use cases allow a trusted person or other process managed
by the Bali Nebula™ to post messages to other people or processes, and to
publish events of interest to any potentially interested party.  When a message
is removed from a message bag, a lease time for that message is set.  If the
message has not been accepted or rejected before the lease expires, the message
is placed back onto the bag for processing by another process.
 * [Publish Event](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/PublishEvent.jpg)
 * [Post Message](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/PostMessage.jpg)
 * [Retrieve Message](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/RetrieveMessage.jpg)
 * [Accept Message](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/AcceptMessage.jpg)
 * [Reject Message](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/RejectMessage.jpg)
 * [Expire Lease](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/ExpireLease.jpg)

The use cases also cover how the Bali Nebula™ reacts when a new event or message
is placed into a bag.  For an event, all interested parties are notified by a
separate message being sent to each party.  For a message, if the target of the
message is a notarized document then the method of dealing with the message is
defined in the type document for the target document.
 * [Process Event](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/ProcessEvent.jpg)
 * [Process Message](https://raw.githubusercontent.com/wiki/bali-nebula/specifications/docs/images/ProcessMessage.jpg)
