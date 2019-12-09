[`Back`](https://github.com/blockchainbird/bird/wiki) - [`Forward`](https://github.com/blockchainbird/bird/wiki/The-tool-design)
# Roles #
Written down in a result-driven manner.

## Definitions
snapshot
: an export of a set of digital data in a human readable form, may be structured

hash
: a fixed length digital proof of any set of data of arbitrary length

pointer
: a unique key that points back to a snapshot that may or may not be publicly available

KISS
: Keep it Simple, Stupid

Trust network
: Any (group of) individual(s) and/or organisation(s) that wants to be part of a chain or network to offer an extra layer of guarantee by using the platform of trust (here: _Bird_)

MVP
: Minimum viable product. Note: for every development phase, there will a another _definition of done_

## THEY
The scope of a client's organisation might narrow, within an organisation, or covering a much wider spectrum of the supply chain the client organisation is in.

## Decision Making Unit (DMU)
Before a customer decides to work with Bird, the decision to do so has to be prepared, made, and internalised.

In the decision making process to start investigating, - trying, - testing Blockchain Bird we have specified three main roles that could have a positive influence:
1. CEO / Board - strategic development in the supply chain
2. Quality Manager - the extra layer of guarantee
3. Product Manager - product innovation

The _second opinion_ this DMU could ask is from an internal or external officer that has fundamental knowledge (decentralised platforms, encryption) and market knowledge (parties, products) about blockchains.


Important features of a meaningful implementation:
* Mistrust should be involved
* Relevant
* Substantial
* Necessary
* Urgent
* Intrinsically financed

Consulted parties:
* End customers or Customers of the customer - implementation features in their terms
* CMO - connect to marketing budgets to ride the hype wave "blockchain, blockchain, blockchain"
* COO - measurable and doable operational consequences

Informed parties:
1. CFO
2. CIO

The end result of a DMU for Bird is:
_The customer believes in our approach, shares our vision, uses Bird for free and might pay for services via normal commercial entities and projects._

![](https://i.ibb.co/L6YtBnT/DMU-v0-1.png)

# ONCE THE DECISION IS MADE...
(The marketing of) Bird influences the DMU, and makes sure the DMU  in turn consults and informs the other parties / roles. Once that has been done effectively, the next steps can be taken in assigning tasks to roles.

## customer
1. **Believes in our approach, shares our vision, uses Bird for free and might pay for services via normal commercial entities and projects**
2. Grants access based on internal and external roles
3. Decides on who proofs and creates the _snapshot_ definitions at hand and timing of those proofs

## proofer
1. Wants to - or has to create an snapshot of a set of digital data the `proofer` is responsible for a any point in time
2. He/she proves, signs and timestamps that snapshot on open public blockchains resulting in a hash pointing back to the snapshot
3. The `proofer` offers the snapshot and the hash pointer to the `notary` and 
4. The `proofer` offers his public signing keys to a certain group of people and / or publicly

## notary
1. Autorisations have been managed correctly
2. Receives snapshots and hash pointers
3. Regularly checks whether 
* * the sigs are verifiable
*  * the snapshot produces the same hash
4. Serves snapshot to authorised `verifiers`

_In the near future the notary role could get fully decentralised and automated. For now the notary is a human controlled job that can be automated under his/hers responsibility._

## verifier
1. Wants to verify open public blockchain signatures
2. Want to verify open public blockchain proofers of snapshots

Explanation how these `verifier`, `notary` and 'proofer' roles interact:\
https://github.com/blockchainbird/bird/wiki/Entity-Relationship-Model-and-Flowchart#flowchart-proving-and-verifying

## ALL
1. Use a key chain / wallet to sign  
2. Use open source hash functions to (re)generate proofs 
3. Use the bird explorer: to Explore the blockchain using filters and select one or more proofs


## WE
Our scope will be multiple client-organisations. The architecture of Bird tool and - method has to comply with security and privacy rules of all clients.

### Marketing / Passionate supporter / `Pioneer`
The marketing group of Bird consist of people that are passionate about its abilities and believes that Bird can help to make a better, fairer, more inclusive world. 
However you can advice to use Bird for different valid reasons. These are the possible drivers:
1. beliefs
2. sick of pointless blockchain applications
3. meaningful commercial blockchain applications 

Bird's marketing group is created on the fly as soon as a field of application is identified and Bird is a possible solution direction or Bird can be considered to play an important role in the solution. You could also call these 'marketing' people the `pioneers`. They know that others must be convinced and can influence (parts of) the above DMU. An important milestone for `pioneers` is that the customers organisation decides to allocate resources to start exploring Bird.

#### General Bird pioneers
Apart from the marketing groups that can be formed on the fly to successfully introduce Bird to specific areas of application, donations to Bird should provide budget for marketing of the general idea of Bird towards the DMU mentioned above.

### Contract manager
1. Grants personal invoice codes based on excel sheet with all grants
2. Collects weekly reports
3. Links to the right wiki-pages for the procedure


### Implementer, e.g. BCWS.io
1. Has found paying `customers`, willing to implement the bird solution
2. Has educated `proofers`, `verifiers` and `notaries` and tested:
    1. fundamental bitcoin and blockchain knowledge
    2. key management, using a cold store: signing and sending transactions
    3. hashing using open source software
    4. bird explorer usage
    5. verified proofs, manual check that historical source data hash and freshly produced snapshot hash are identical
3. Has found mistrust in the `customers` supply chain and has put an extra layer of guarantee over it, by enforcing customers mandate to
    1. assign proofers
    2. define snapshots
    3. design process and timing of the snapshot proofs, signatures of proofers

### product owner bird
KISS approach has created a MVP in all [stages of development](https://github.com/blockchainbird/bird/wiki/Stages-of-development)

### scrum master bird
Generalistic overview and hands-on attitude has produced a working MVP that adheres to the _definition of done_

### Technical Lead
Focusses on Architecture, Engineering, Coding and documentation of the system and the step by step to keep a Bird Trust Network up and running.

### Decentralisation, voting and consensus - officer
Focusses on Architecture and decision making within the project, the resulting toolbox and the GITbook documentation of the system. The main focus is to keep it as centralised as strictly needed and as decentralised as possible.

This role is the litmus test of conscientious application of our own moral. Do we walk the way we talk?!

### storyteller bird
* Uses bird explorer backend
* Has created an impressive, creative and presentation of clickable proofs. On click a representative set of public data and the proofer's function will be presented
* Geolocation ready solution has been delivered

### Solution provider
* Has solution(s) for Bird building blocks
* Potentially has developers available to actuale code for Bird
* Scores well on the Vision & Architecture scorecard of Bird


_Note that we will split the activities for customers and development and maintenance of the bird tool._

[`Back`](https://github.com/blockchainbird/bird/wiki) - [`Forward`](https://github.com/blockchainbird/bird/wiki/The-tool-design)