The following validation rules are separated into the domain they are checked on.
Note that only validation rules clearly marked as done are available, the rest are used as assumptions for the different workflow steps.

Some validation rules may be <del>deleted</del> if they are no longer an issue. The reasoning for each deleted rule shall be added.

Additional notes in `code style` provide technical details for the rules.

## UML

1. Both association ends are contained by the association (see [#56](../issues/56)).
  * `Association.ownedEnd(assoc, end)`
1. <del>Non-default multiplicities are always stored as (1) integer for lower value and (2) unlimited natural for upper value (See [#96](../issues/96)).</del>
  * `MultiplicityElement.lowerValue instanceOf LiteralInteger`
  * `MultiplicityElement.upperValue instanceOf LiteralUnlimitedNatural`
  * **Reason for deletion**: use `MultiplicityElement.lower()` and `upper()` that handles incorrect ValueSpecifications and always returns values considered default in UML.

## Common

## XTUML

## OOPLModel

## CPPModel

## Platform