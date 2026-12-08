---
fcg-generator: Example owner
fcg-key: ExampleOwner
---
Part of the village example. Takes $race from the village and names the owner from the matching starter set: Dwarvish for Dwarf, Elvish for Elf, Human (English and British) for anyone else.

```pattern
{$race ?= Race}{$name = {#if $race = Dwarf: {@Dwarvish} | {#if $race = Elf: {@Elvish} | {@HumanEnglish}}}}# {$name}
{A $race} who is {Trait}.
```

## Race
- Dwarf
- Elf
- Human

## Trait
- Trait A
- Trait B
- Trait C
