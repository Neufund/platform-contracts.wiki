# Access Control contracts group
Contracts in this group provide a mixin `AccessControlled` that adds ability to limit execution of public functions via `only` modifier. `AccessControlled` implements `IAccessControlled` which allows to change the controller if such controller allows (see `setAccessPolicy` which itself uses `only` modifier). 

Controlled contracts are controlled by a controller contract implementing `IAccessPolicy` interface (see code, it's documented).

Platform used role-based access policy (`RoleBasedAccessPolicy`) where execution access is allowed per role which is required in `only` modifier. ACLs (which msg.sender addresses belong to which role in which contract) are defined RoleBasedAccessPolicy. For more flexibility, special msg.sender and contract contexts were defined: `GLOBAL` contract context that applies to all controlled contracts and `EVERYONE` msg.sender which allows to execute given role to everyone (see `burn` function of `Neumark` contract).

Code and behaviors are documented with 100% test coverage. Read code and tests for details.

`RoleBasedAccessPolicy` was deployed during ICBM and we intend to use it forever. 

# Universe
Universe contract server as a root of trust of Platform. Add that Universe points to are supported and official "Neufund Platform" contracts.

