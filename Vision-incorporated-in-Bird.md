[`Back`](https://github.com/blockchainbird/bird/wiki/The-tool-design) - [`Forward`](https://github.com/blockchainbird/bird/wiki/Entity-Relationship-Model-and-Flowchart)

`Written by: product owner`\
`Date: July 5th, 2019`
***
![Proof and verify process - high level](https://i.ibb.co/3hbXHWJ/bird-proof-verify2.png)

# Adhere to design principles

See also: https://github.com/blockchainbird/bird/wiki/Entity-Relationship-Model

## Definitions
CRUD features
: Create, Read, Update and Delete protocol functionality of Bird of all kinds of objects and attributes.

Volunteer (organisation)
: an individual or an organisation of individuals that currently does not actively participate in a Trust network, but still wants to proof for the sake of the Trust network's objectives.

Trust narrative
: the way we express the extra layer of guarantee in all its aspects (e.g. a map, a pie chart or blinking circles in a graph)

Trust attestation
: a contribution to a narrative (can be done by proofer, notary, verifier, anyone)

Reputation in Bird
: anyone can conclude reputation from narratives

**To do:**
> write down CRUD features of Bird, and connect to the\
> use cases of a roles working with Bird

## Clusters and deduction of vision
Three clusters of design principles behind open public blockchains are:
1. Immutability -> decentralisation, consensus model
2. Self-Sovereignty -> free to step in, free to step out, any time, with privacy
3. Efficiency -> an extra layer of guarantee and keep it simple

Andreas Antonopoulos covers five pillars of open blockchains:  [open, public, borderless, neutral, and censorship resistant](https://www.youtube.com/watch?v=qlAhXo-d-64), which can be categorized in 1. or 2.

## Building blocks

### Consensus
Bird is open source software and should be freely available and not controlled by any party. _Immutability_ is protected by a carefully designed prisoners dilemma or 'Nash equilibrium' that we're able to improve over time.
**To do:**
> The consensusmodel of Bird elections and tactical and operational choices 

### Signees
Bird considers real individuals as signees. Any relationship or group behavior apart from those explicitly offered in the core _Bird_ protocol, has to be managed separately from Bird.

> Example: Suppose an individual is appointed as signee in a certain role by an organisation that takes part in a _Trust Network_. If this individual does not follow the marching orders from their organisation, Bird will neutrally observe that fact. The individual has a full mandate in Bird. If an organisation wants to get rid of a role / individual, they have to use the _CRUD-features_ of Bird.

Any one should be able to use bird as a proofing tool\
Anyone should be able to verify _Bird_ proofs\
Anyone should be able to choose an established _trust network_ to proof to

### Freedom
Bird opposes favoritism and offers features to counteract against favoritism\
Anyone should be able to join and leave bird proofing and verification at any time, with respect to the design principles of _Bird_ and open public blockchains.
Anyone should be able to join and leave a _Trust Network_, with respect to the design principles of that Trust Network, _Bird_ and open public blockchains.

Bird acknowledges the GPDR and sticks to its principles. 

**However Bird is not able to follow [preliminary EU guidelines](https://www.eublockchainforum.eu/sites/default/files/reports/20181016_report_gdpr.pdf)** that, in our opinion, currently have fundamental flaws, regarding public private encryption, wallet management and identity. We have expressed a quite different opinion about this topic, but our comments have not been answered to, yet (July 2019).

> Example: anyone leaving can have its connections to public keys on blockchains undone, the right to be forgotten, but cannot ask the impossible to have those transactions removed from the bitcoin blockchain

### Clarity and simplicity
No confusion should be introduced by any measure to increase self sovereignty and immutability over the central objective of Bird: to deliver an extra layer of guarantee. 

> Example: _economic consensus_ is good enough: if an adversary is willing to frustrate the process at high costs, so be it, and users of Bird will have to deal with it. What doesn't kill you makes you stronger.

### No censorship
Open public blockchain implies **no censorship allowed**
1. a trust network choose narratives that match their objectives
2. anyone can conclude reputation from narratives
3. bird chooses narratives to express all trust networks


#### Choices
- Verification is a role agnostic activity of an individual
- Bird permits Trust networks to enforce a role based Volunteer. That means only a committal join is possible. If the Trust Network allows Volunteers to join non-committing, than a Volunteer can join the Trust Network with a void role.

`Volunteering is quite different from non-commiting. To volunteer could imply mandatory choices and activities.`

### Level playing field
Bird supports **equivalency and equal chances** among participants, regardless whether that applies to a Trust Network, a family, a town, a society or the world as a whole. One of the main concerns nowadays is the lack of a level playing field. Rich get richer, the poor get poorer. Rights can be bought one way or another by the biggest, the most powerful, the richest.
Individual actors are able to hide behind the virtual walls of giant organisations. On behalf of those centralised powers staff and management with hardly any skin in the game send no-reply mails or hard-copy mail with steering and often unfair content to helpless people, that have to follow all the guidelines and surrender their beliefs, their time and their wallet.

Nowadays, citizens find themselves in an unfair, highly centralised, thoroughly globalised world where they've lost control over their identity, their values. Large organisations rule and pay no taxes. Their leaders bathe in wealth, are uncatchable and go unpunished for their often criminal behavior, that at least is morally despised by the vast majority of people wanting to live in peace with each other. 

What can we do. How to get rid of the mentally disordered people in indefeasible positions at centralised power strongholds. We (normal sociable people) outnumber those villains largely, but we haven't been able to isolate them and neutralise their behavior.

Bird brings individual control back and establishes a more levelled playing field among actors, regardless their position, their power, their money. 
Step by step, one self sovereignly managed virtual ID and every virtual credential at a time, Bird and DID schemes in general "fight" to get our basic digital human rights back.

### Choices

There are several digital reference to identity that can be self sovereignly controlled. The mix of those digital representation of one identity and collection over time determines the level of equality among actors in Trust Networks.

![Outside actors and DIDs inside Trust Network](https://i.ibb.co/YXJYkQT/Access-rights-level-playing-field-Bird.jpg)

#### Decentralised ID
1. Anyone can `Read` anyones virtual identity expressed in a DID scheme
2. Anyone can `Create` a DID
3. Anyone can `Update` and `Delete*` his own DID
'*In practise `Delete` means `Revoke`

#### DDO DID Documents
1. Anyone with a DID can `Create` a DDO
2. Anyone can `Update` and `Delete` his own DDO, and can `Revoke` the reference to the DDO by `Revoking`the related DID 
3. Anyone with access rights can `Read` and `Delete` DDOs, and can `Revoke` its own VC's that were handed out in the past regarding DDOs 
4. anyone who controls his DDO 
5. Anyone can dismiss a DDO (soft `Revocation`) within their own context

#### Virtual Credentials, receiving
1. Any SSI can collect (`Read`) attestations from other DIDs: Virtual Credentials.
2. Any SSI can collect (`Update`) new attestations, to create valuable context and collect proofs: Virtual Credentials in context offered.
3. Anyone can dismiss a VC (soft `Revocation`) within their own context.

> Example: A car rental could reject a certain type of VC used by one or more of their customers.

##### From inside Trust Network (in picture "VCI")
1. Any SSI **who has a DID in the TN** can collect (`Read`) attestations from other DIDs in the Trust Network: Virtual Credentials Internally attested. The context of these credential might largely be the topic of - and the roles within a Trust Network. 
2. By default: Any SSI from outside the Trust Network is not allowed to see valuable information for inside. It is a level playing field: you have to enter the TN and behave according to the viable protocol of the network to enjoy the inside information.

> Example: A farmer could attest that a certain transporter has left the farm with certain amounts of goods on his trailer. This VC is available to anyone within the TN and to no one outside the Trust Network.


##### From outside Trust Network (in picture "VCE")
Any SSI can collect (`Read`) attestations from outside organisations: Virtual Credentials Externally attested. Often these credentials are time stamped credentials for authentication purposes. Are you really who you say you are?

> Example: A producers might key be compromised. The government could attest that the one that is using the key to sign the receipt of raw materials really is the person that accepted that role in the Trust Network a while ago. 
This VC is available to anyone, however encrypted. The issuer has to provide context and access in an outsider wants to access that External VC.

#### Virtual Credentials, handing out
Any SSI can give out (`Create`) attestations to other DIDs: Virtual Credentials.

##### To inside Trust Network
Anyone within the TN can enjoy the credential at face value. If it is encrypted or issued to some DID specifically, that the real value of the information is not provided. The VC has to be amended with access rights.

##### To outside Trust Network
Be aware anyone (also the outside world) can see the information at face value. If it is encrypted, no worries.

Note that these are the _current design decisions _for Bird. Time will tell what changes and what stays the same.
To allow **external** people a view on **internal** virtual credentials could be a configurable parameter of Bird: a Trust Network decides how their protocol should be.
And again: Bird is open source software, so feel free to implement and roll out your own system if we deviate too much from a certain vision. 

## Wallet
### CRUD
#### Create
**Action:** Create DID\
**Result:** Wallet Proofer-ID created and backup seed available

**Action:** Backup seed\
**Result:** 3 copies on 2 different media and 1 other geo location

**Action:** Restore seed initially :  buy a little Crypto -> restore seed on same device -> check public keys / balance\
**Result:** Wallet Proofer-ID with tested restored seed

**Action:** Restore seed after inaccessibility:  restore seed -> check public keys / balance / DID \
**Result:** Wallet Proofer-ID with tested restored seed

**Action:** Sign transaction\
**Result:** Raw transaction 

**Action:** Send transaction\
**Result:** Raw transaction broadcasted

#### Read
**Action:** Check transactions\
**Result:** Verified personal transactions

#### Update
**Action:** Change Role in wallet? \
**Result:** Proofer-ID gets an extra attestation, zero or more attestation withdrawn

**Action:** "Soft kill" switch Role in Wallet\
**Result:** Virtual credential attested by Organisation withdrawn (revoked) from Proofer-ID 

#### Delete
**Action:** Revoke keys, Wipe Wallet\
**Result:** DID revoked

**Action:** Wipe seed in backup-locations and wipe Wallet device\
**Result:** Wallet device reusable and Proofer-Device-ID deleted

**Action:** Priv Key stolen by Adversary, no backup, and DID abused, but not revoked by Adversary\
**Result:** New DID extra and social recovery (If multisign: DAO decision to revoke compromised priv key)

**Action:** Priv Key copied by Adversary, backup available to original holder\
**Result:** New DID, revoke compromised key as soon as possible

**Action:** Priv Key lost, so no back up, no abuse yet\
**Result:** New DID, time lock should revoke the lost priv key

## Organization
### CRUD
#### Create
**Action:** Request for attestation from (legal?) representatives of the organisation\
**Result:** Request granted or not granted, attestation provided or not.

**Action:** Check if request is granted and correct attestation is provided.\
**Result:** Organisation is created and distributed by the notary

![](https://i.ibb.co/b2hn0Fs/Notary-Create-new-org-volunteer.png)

#### Read
Action: Revoke virtual credential
Result: Delete

#### Update
Action: Revoke virtual credential
Result: Delete

#### Delete
**Action:** Request for attestation from (legal?) representatives of the organisation\
**Result:** Request granted or not granted, attestation provided or not.

**Action:** Check if request is granted and correct attestation is provided.\
**Result:** Organization is disabled by the notary, all wallets attached to the organization are disabled

![](https://i.ibb.co/7nssLzw/Notary-Delete-org-volunteer.png)

## Notary
### CRUD
#### Create
**Action:** Install one notary per Trust Network with at least one person fulfilling that role\
**Result:** Notary installed

**Action:** Create founding organisations of the Trust Network with at least one person fulfilling the representative role per organisation\
**Result:** Trust Network installed with orgs

**Action:** Accept founding individuals of the Trust Network with at least one person fulfilling the representative role per organisation\
**Result:** Trust Network installed with orgs

#### Read
**Action:** Log of activities and decisions\
**Result:** Verification of tasks

**Action:** Status Report Trust Network
**Result:** Verification of community / eco system

#### Update
**Action:** Add individuals to an Organisation\
**Result:** Verified members of an organisation

**Action:** Remove individuals from an Organisation\
**Result:** Verified members of an organisation

**Action:** Add Organisation to the Network\
**Result:** Trust Network up to date

**Action:** Remove Organisation from the Network\
**Result:** Trust Network up to date

**Action:** Add Individuals to the Network\
**Result:** Trust Network up to date

**Action:** Remove Individuals from the Network\
**Result:** Trust Network up to date

#### Delete
**Action:** Install one notary per Trust Network with at least one person fulfilling that role\
**Result:** Notary installed

[`Back`](https://github.com/blockchainbird/bird/wiki/The-tool-design) - [`Forward`](https://github.com/blockchainbird/bird/wiki/Entity-Relationship-Model-and-Flowchart)
