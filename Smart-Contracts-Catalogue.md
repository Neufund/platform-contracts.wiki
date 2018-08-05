# Access Control contracts group
Contracts in this group provide a mixin `AccessControlled` that adds ability to limit execution of public functions via `only` modifier. `AccessControlled` implements `IAccessControlled` which allows to change the controller if such controller allows (see `setAccessPolicy` which itself uses `only` modifier). Primary use case for changing the controller is to totally separate access control in given contract by providing its private controller instance.

Controlled contracts are controlled by a controller contract implementing `IAccessPolicy` interface (see code, it's documented).

Platform used role-based access policy (`RoleBasedAccessPolicy`) where execution access is allowed per role which is required in `only` modifier. ACLs (which msg.sender addresses belong to which role in which contract) are defined RoleBasedAccessPolicy. For more flexibility, special msg.sender and contract contexts were defined: `GLOBAL` contract context that applies to all controlled contracts and `EVERYONE` msg.sender which allows to execute given role to everyone (see `burn` function of `Neumark` contract).

Code and behaviors are documented with 100% test coverage. Read code and tests for details.

`RoleBasedAccessPolicy` was deployed during ICBM and we intend to use it forever. 

Roles are defined in `StandardRoles` (just a role to change ACLs and access policy) and ``AccessRoles` which defines all roles recognized by platform contracts.

*Note that we still use other access control schemes, for example in ETOCommitment contract there are functions that only Company (Issuer) or Nominee can execute and this is done via locally implemented modifiers*

# Universe
Universe contract server as a root of trust of Platform. Add that Universe points to are supported and official "Neufund Platform" contracts. Supported contracts are classified by `KnownInterfaces` which are unique identifiers of services provided by those contracts (can be implemented differently by particular contract with different ABI). There are two types of services:
1. Singletons - there just one instance of service present in Universe. Setting new instance, replaces old one. Example: Neumark token, RoleBasedAccessPolicy
2. Collections - there may be many such instances present in Universe. You need to add and remove instances explicitely. Example: ETO Commitment contracts, Equity Token contracts

There is test coverage for essential functions, missing tests are declared

**we plan to add implementation identifier on top of known service id for easier versioning and UI generation**

# Agreement
Concept is well explained in `IAgreement` and `Agreement` mixin with corresponding tests. Best Agreement usage is Neumark.sol.
Also we have a nice diagram: https://github.com/Neufund/platform-contracts#smart-contract-and-legal-contract-parity

# IdentityRegistry
We use it to store claims from a single issuer. Otherwise we have identical mechanics to uPort implementation (which is simple and cheap as well ;> https://github.com/uport-project/ethereum-claims-registry/blob/master/contracts/EthereumClaimsRegistry.sol

For more details please read `IIdentityRegistry` and `IdentityRegistry` implementation. Please take a look at `IdentityRecord`, there is a little bit of assembly trickery and homework is to explain how it works

# Token Rate Oracle and Gas Exchange
Token rate oracle provides price feeds of token pairs. Oracle is centralized and only a special platform role may provide rates. `ITokenExchangeRateOracle.sol` defines how rates are read (please note that we provide timestamps where rate was obtained). Writing is not part of oracle spec. Look at implementation of reading and writing in `SimpleExchange.sol` where public methods are sufficiently documented.

Gas Exchange lets users without any Ether to exchange "other token" (ie. Euro Token) to ether. It happens via backend service that has permission to use exchange functionality and will throttle such operations so exchanged amounts are very small. Exchange process also requires ERC20 allowance in the "other token" for the exchange contract to do the `transferFrom` of "other token" to itself (as a part of "ether purchase" transaction).

We intend to use it with Euro Token to onboard new users with gas. If user has no gas then how he makes allowance to exchange contract which is Ethereum transaction? In case of Euro Token he does not. There is always small constant allowance to simple exchange embedded in Euro Token Controller. That's explained separately.

Gas Exchange interface is defined in `IGasExchange.sol` and implemented by `SimpleExchange.sol`. This interface is not perfect and possibly we should split it into IGas and IExchange parts so IExchange can handle token rate writes. Tbd.

There is a test coverage for happy path in `SimpleExchange.js`

# EtherToken and ICBMEtherToken
ICBMEtherToken is ERC223 compatible token that is used to keep ether of ICBM investors. Currently all ether is kept as ICBMLockedAccount balance (so this contract is the only token holder). We didn't intend to migrate from this contract however a few things changed
* Ethereum community settled on different callback function name for ERC223 (compare `IERC223LegacyCallback` vs `IERC223Callback`)
* We need a few convenience methods that will make our UX better.

So we offer new EtherToken. It's based on zeppelin/StandardToken (which does not have much in common with Zeppelin now). It's not a snapshot token. Code base is simple read it!

Now we have two convenience methods
* depositAndTransfer
* withdrawAndSend

**Homework is to explain what they do**. The problem solved is as follows: as investor you have ether on your wallet but you can also have ether in ether token. Now you want to invest whole amount. or withdraw to other wallet (whole amount). we do not want to bother investor with such complexity...

look at the tests of ICBMEtherToken and EtherToken - how they are standardized. tests for convenience methods are missing. this code was never run

# EuroToken and EuroTokenController
Token controller is a pattern that let's you abstract away checking who can do transfer to whom (also deposit, withdraw, allowance).
We use it to limit transfers in Euro Token but also in Equity Token (where you need voting to enable transfers). Token controller is a powerful pattern.
Euro Token is even simpler than Ether Token, derives from the same code base.
* look how token controller is attached via modifiers
* look how permanent allowance for gas exchange works (in `transferFrom` overrid). super ugly trick, I know
Now the token controller.
The only complicated thing is logic to allow transfer to happen in `isTransferAllowedPrivate`
* you can explicitely enable an address to send or receive transfers (`setAllowedTransfer...`) - it's an mechanism from old ICBMEuroToken. It overrides other logic
* you can receive transfer if you are ETO contract and sender has KYC
* you can send when you are ETO contract and sender has KYC (refund, payout of fund-raising amount to Nominee)

Also look how euro token controller settings are changed and what special transfer permissions are set

There is interesting quirk for transfer with a broker. I'll explain that later.

EuroTokenController has separate tests, we still are missing several tests they must be implemented

# PlatformTerms, ETOTerms, DurationTerms and ShareholderRights
Required read: https://github.com/Neufund/platform-backend/wiki/5.7.-Use-Case-ETO-Listing - the role of each contract is explained.

ETOTerms contains several function to manage whitelist and also abstracts away computations of min - max tickets, token prices etc. for particular investor. This (in theory) allows to change discount and pricing structure (for example: introduce price curves) without changing ETO Commitment.

For each contract there is unfinished test suite. Objective is to finish them. Also PlatformTerms are not fully tested. See todo in deploymentContracts.js helper.

ETOTerms will get upgrade for whitelist discounts: https://github.com/Neufund/platform-contracts/issues/130


