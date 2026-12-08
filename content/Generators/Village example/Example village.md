---
fcg-generator: Example village
fcg-key: ExampleVillage
---
Part of the village example. Type **@ExampleVillage** for a village on its own, or run the "Build a village" Templater script to make a village with its buildings and owners as linked notes. Words like "Wealth word high" are placeholders: replace them with your own.

```pattern
{$wealth ?= 1d100}{$race ?= Race}{$name ?= {Name}}# {$name}
A {#if $wealth > 60: Wealth word high | {#if $wealth <= 20: Wealth word low | Wealth word middle}} village, mostly {$race} folk (wealth {$wealth}).
Known for: {Feature}
```

## Race
- Dwarf
- Elf
- Human

## Name
- Village A
- Village B
- Village C
- Village D

## Feature
- Feature A
- Feature B
- Feature C
