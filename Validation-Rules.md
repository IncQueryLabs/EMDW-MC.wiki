The following validation rules are separated into the domain they are checked on.
Note that only validation rules clearly marked as done are available, the rest are used as assumptions for the different workflow steps.

Additional notes in `code style` provide technical details for the rules.

## UML

1. Both association ends are contained by the association.
  * `Association.ownedEnd(assoc, end)`
1. Non-default multiplicities are always stored as (1) integer for lower value and (2) unlimited natural for upper value.
  * `MultiplicityElement.lowerValue instanceOf LiteralInteger`
  * `MultiplicityElement.upperValue instanceOf LiteralUnlimitedNatural`

## Common

## XTUML

## OOPLModel

## CPPModel

## Platform