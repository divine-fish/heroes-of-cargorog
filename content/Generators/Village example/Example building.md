---
fcg-generator: Example building
fcg-key: ExampleBuilding
---
Part of the village example. Takes $wealth and $race from the village (or rolls its own). The first line is the building's name; the Templater script uses it as the note's name. Inns use the built-in Inns and taverns and Drinks generators.

```pattern
{$wealth ?= 1d100}{$race ?= Race}{$kind ?= Kind}{#if $kind = Inn}
{@InnsTaverns}
On tap: {#repeat 3: {@Drinks}}
{else}
{#if $kind = Shop: {Shop name} | {Temple name}}
Kind: {$kind}
{/if}
Condition: {#if $wealth > 60: Condition high | {#if $wealth <= 20: Condition low | Condition middle}}
```

## Race
- Dwarf
- Elf
- Human

## Kind
- Inn
- Shop
- Temple

## Shop name
- Shop A
- Shop B
- Shop C

## Temple name
- Temple A
- Temple B
