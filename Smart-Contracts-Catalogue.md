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


