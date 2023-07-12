# Multix SDK

## How to make multisig calls compatible with Multix  
As you may know, when making a multisig transaction using conventional tools such as Polkadot.js/apps, users need to copy the "encoded call data" and send it to other signatories for them to verify and sign. Multix enhance the user experience in that it will display the multisig transaction directly to users, if the call has originally been made using Multix. Now you may want to submit this call programmatically, and let users see, verify and approve this transaction in Multix.


## Where and how are multisig transactions saved
Multix makes on-chain multisig calls without needing off-chain communication or a database to share the needed information. It actually doesn't even need an API! Here is why and how you can make your calls Multix compatible:

### The old way
When the proposer of a multisig submits a transaction, traditional tools use the method `multisig.approveAsMulti`. This method only requires the call hash. The information of the actual call is therefor not know to the chain. The last signer of the transaction will need to pass the call data to the chain using `multisig.asMulti`.

### The Multix way
If instead of using `multisig.approveAsMulti` for the first proposer's call, you use the method `multisig.asMulti`, this method requires as parameter the encoded call. The call ends up being stored in the block. Now, because the storage of the `mulisig.multisigs` keeps track of when a multisig transaction was made along with the extrinsic index, Multix can ask the nodes to give this information. 

## TL;DR
To make a multisig transaction compatible with Multix, initiate it with `multisig.asMulti`.
