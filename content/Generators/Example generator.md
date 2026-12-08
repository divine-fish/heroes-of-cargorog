---
fcg-generator: Example generator
fcg-key: Example
---
# How this generator works

Type **@Example** in any note (or pick it in the generator window under Custom). Replace the placeholder words with your own.

```pattern
{First} {Family}, {Role}
Carries {1d6} coins and {2 x Item}.
Mood: {Mood}
```

- `fcg-generator` names the generator. `fcg-key` sets the inline key; without it the key is the name without spaces (here it would be @ExampleGenerator).
- The `pattern` code block above is what the generator writes, line for line. Add more `pattern` blocks and one is picked at random each time. (A `pattern` property still works too.)
- `{List}` picks from the list under `## List`. `{A|B}` picks from either list. `- item | 3` makes an item three times as likely.
- `{1d6}`, `{2d6+1}`, `{1-4}` roll dice or a range. `{2 x Item}` gives two different items.
- A heading like `## Mood (d6)` makes a table: each row starts with the numbers it covers.
- `{@Key}` puts another generator's result here, built-in or yours (for example `{@Drinks}`).
- `{@Key $wealth=$wealth}` passes values into another generator; inside it, `{$wealth ?= 1d100}` uses the passed value or rolls one when none was passed.
- `{$gold = 2d6}` remembers a number or result; `{$gold}` prints it; `{$gold += 1}` changes it; `{Mood + $gold}` rolls a table with a modifier.
- Everything else in the note (like this text) is ignored. See the plugin's README for the full list.

## First
- First A
- First B | 3
- First C

## Family
- Family A
- Family B

## Role
- Role A
- Role B

## Item
- Item A
- Item B
- Item C

## Mood (d6)
- 1-2: Mood A
- 3-5: Mood B
- 6: Mood C
