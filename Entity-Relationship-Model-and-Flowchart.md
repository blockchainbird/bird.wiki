[`Back`](https://github.com/blockchainbird/bird/wiki/Vision-incorporated-in-Bird) - [`Forward`](https://github.com/blockchainbird/bird/wiki)

id = a natural person and individual\
seed = 12 to 25 word mnemonic that creates a master key of a multisign HD wallet (BIP39, BIP44, etc)\
bird = a bird implementation (bird is tool - and blockchain agnostic)\
role = a functional role in a trust network, e.g. _transporter_, or _raw material producer_, or: _farmer_

![Bird - trust network 1 to many](https://i.ibb.co/3TV07qw/bird-trust-networks-1-n.png)

## Henk's shortlist of logical relationships
1 id 0-n seeds (0: could be verifyer)

1 id m proving device-id\
m role n id\
1 proving device-id 1 role

1 id 1 verifier id

1 org contains 1-p ids\
1 trust network contains 1-m id\
1 trust network contains 0-n orgs

1 bird contains 1-n trust network
## Schematic translation of the above by Hans
![](https://i.ibb.co/Jsp7CZd/ER-Diagram-Blockchain-Bird.png)
_question(s):_\
_* is a volunteer the same concept as a natural person? Or can it be a natural person and an organization?_
_HvC: for the time being, yes a volunteer is a natural person, but in the end we might want to offer this as a dashboard switch for Trust Networks (however it seems to be complicated functonality, especially the UD of CRUD)_
## Flowchart Proving and Verifying
![](https://i.ibb.co/5cZjC5w/Context-Diagram.png)

### Configuration options for Trust Network embedded in the protocol, maintained by the notary role
1. Define / choose Roles
2. Choose whether or not a volunteer must accept one of the predefined roles
3. Choose whether or not the keystore is partially public or fully permissioned by the protocol
4. Block inclusion times, higher fees lead to faster confirmations

### Steps Proving
1. create a snapshot and hash of that snapshot, results in snapshot
2. Create a transaction in the Wallet with the snapshot hash and pay enough fee to get the transaction and plus Bird metadata included in a block; sign the transaction.
3. **Blockchain comes in:** Send / broadcast the transaction from the Wallet. _It can be Trust Network configuration parameter to choose the number of confirmations between 1 and n._
4. Add the signature and the timestamp to the notaries / public key store, results in verifiable signatures: we've notarised the snapshot and the proofers pubkey in database table with a foreign key being the hash+timestamp.
5. Confirm with an explorer that the proof is present and the snapshot available via the `notary`

### Steps Verification
1. Filter and select proofs with an explorer 
2. check availability of pubkeys of `proofer` at the `notary`
3. Check signature of public records in the keystore and open data in the snapshot database*
4. Ask permission at the `notary` by Authentication and Authorization to get access to permissioned pub keys and permissioned snapshots.
5. Verify signatures and snapshots manually
6. Report findings to the `narrative`

*What the point of proving 'Open Data'? _Changes over time_ in Open Data can be proved.

_HvC: for the time being, yes a volunteer is a natural person, but in the end we might want to offer this as a dashboard switch for Trust Networks (however it seems to be complicated functonality, especially the UD of CRUD)_

[`Back`](https://github.com/blockchainbird/bird/wiki/Vision-incorporated-in-Bird) - [`Forward`](https://github.com/blockchainbird/bird/wiki)