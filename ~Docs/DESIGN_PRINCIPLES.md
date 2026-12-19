# Design principles for Unity utilities

Bezoro maintains this framework to spend less time rebuilding infrastructure across games. A useful addition can start with a repeated task or a concrete plan for a future game. Describe one realistic use and what the developer can skip, simplify or verify as a result. A second consumer is optional.

## Where the code belongs

| Concern | Example from a board game |
| --- | --- |
| Portable C# | Calculate legal moves and project board coordinates without scene objects. |
| Unity framework | Map pointer input to a board plane and release event subscriptions when a component is disabled. |
| Game | Choose the board artwork, hint timing and animation for a winning move. |

A utility can serve a narrow family of games. Keep the Unity-specific work reusable by taking scene references explicitly and letting each project provide its own assets. If only one game needs a particular sequence, compose it there.

## Keep adoption inexpensive

- Start with the smallest useful component or editor action. Add an option when you can show how changing it affects the outcome.
- Check existing modules before adding another abstraction. Keep optional integrations separate so a caller can use a utility without adopting a particular scene layout or game architecture.
- Compare time saved with setup, testing, maintenance and future migrations. A small local implementation can be cheaper while the requirement is unclear.
- Consider a commercial offering only after the utility has proved useful and mature. Market demand has no bearing on whether a feature belongs here.

## Module maturity

Assign maturity to an individual module when the evidence supports it. Record the level and its rationale in the module documentation. An unlabeled module has no implied rating. Package versions follow separate release rules.

| Level | How to evolve it |
| --- | --- |
| Experimental | Explore, replace or remove designs while the intended use is still being tested. |
| Evolving | Define the public contract, cover it with focused tests and justify incompatible changes. |
| Stable | Preserve predictable behavior. Break compatibility only for a clear benefit that outweighs migration costs. |

Revisit the level when the contract, test coverage or experience in actual projects changes. A working example can establish intent. Repeated use and predictable upgrades provide stronger evidence for stability.

## Changing a contract

At every level, identify affected consumers, explain the benefit and document the migration. A field rename can compile while a prefab loses its assigned reference. Compare the saved value before and after a native reload, check for missing references and verify that reopening an unchanged asset does not dirty it. Report any untested migration explicitly.

See [sharing and upgrades](SHARING.md) for package ownership and [the CI guide](../CI_GUIDE.md) for native validation.
