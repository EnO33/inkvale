# 5. Languages: one typed text per sentence, matched in every language

Date: 2027-01-01. Status: accepted.

## Context

The game speaks English and French. Every visible text must go through a typed
translation system in which a missing text fails the build. French must read as French:
its own word order, plurals and agreements, not English with the words swapped.

## Decision

- **Texts are an enum.** `inkvale.i18n.Text` has one variant per text. What varies inside
  a sentence is a field of its variant (`FrameRate { fps }`, `Graphics { high }`), so a
  sentence is always written whole.
- **One file per language** (`en.blood`, `fr.blood`), each a single `match` over every
  variant. Blood's `match` is exhaustive: a variant missing in one language does not
  compile. No string keys, so no missing or unused key.
- **Plurals and agreements are written, not computed.** Because each language's function
  receives the values, it chooses its own forms with its own rules (French treats 0 and 1
  as singular, English only 1; adjectives agree with what they describe). There is no
  shared plural helper to get wrong across languages.
- **The starting language is the browser's.** The island asks blood-web for the visitor's
  locale (`Cmds.format_intl`) and uses French for `fr-*`, English otherwise.
- **The player's choice wins.** The language button stores the choice in the settings
  (ADR on saves to come) and it is used on every later visit. Changing language is
  immediate and also sets `<html lang>`.

## Consequences

- The site has one page, served as English; the island switches it to French within the
  first frames for a French browser. Before the module loads there is no visible text.
- A third language adds one file and one enum variant; the compiler then lists what is
  missing.
- Texts that are data (item names, dialogue) will be variants too. If their number makes
  one enum unwieldy, it will be split by domain, keeping the same rule.
- The simulation has no text at all: names are looked up when something is shown.
