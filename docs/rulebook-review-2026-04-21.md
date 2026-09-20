# April 2026 rulebook review

Source: `DOC51_SWQ_Rulebook.pdf`, effective April 21, 2026, 64 pages.
SHA-256: `cc0fa42b1124c4210fc4058bffe86be2dc76d163b5dc0a114a70b4822885da18`.
Reviewed September 19, 2026 against locally supplied PDFs; relevant pages were visually checked.
Page numbers below are printed page numbers.

## Corrected keyword extraction

- **Cunning (p. 48):** replaced the missing-text placeholder. It applies to a tied, character-specific Commander or Operative command card belonging to the unit with Cunning. Two qualifying cards still tie.
- **Treat X: Capacity Y (p. 62):** removed the adjacent Permanent keyword and extraction artifacts.
- **Repair X: Capacity Y (p. 62):** removed extraction artifacts. The source explicitly prints **up to 1** wound/ion/vehicle-damage token, versus **up to X** restored miniatures. This review preserves that distinction; it does not infer a correction to the printed rule.
- **Restore (p. 62):** removed the accidentally appended changelog and token legend. A miniature must have been defeated this round and returns in cohesion with its leader with wounds equal to its threshold minus one.

Both `official_rules_text` and `description` contain the cleaned text. Icon names are expanded to words (Commander, Operative, range); obvious spelling/spacing and PDF ligature artifacts are normalized. These are transcription corrections, not new gameplay rulings.

## Activation flow reference

- **Pass pool (p. 22):** the smaller surviving army receives `max(0, opponent undefeated units - own undefeated units - 1)` pass tokens when building the pool each round. Defeated units do not contribute new order tokens.
- **Unusable drawn order (p. 23):** remove that token from the game. The player may pass; if they decline and have units left to activate, they choose again between a faceup order and another bag draw.
- **Spending a pass token (p. 23):** requires that the player did not pass on their previous turn this round. The restriction is about passing, including a previous forced pass, rather than only consecutive pass-token expenditures. Faceup orders do not themselves prevent spending a pass token.
- **Order assignment (p. 22):** obey the command card's recipient restrictions, issue all possible orders, and do not give a unit more than one order per round. Other effects apply their own criteria.

## Version scope

Older local references include the November 2025 core rulebooks and errata. Tours of Duty has its own rulebooks and must not be mixed into standard play without explicitly selecting that mode. This review does not replace newer compiled or website-derived reference data with an older local PDF. The canonical keyword corrections are separate from the existing uncommitted catalog sync.

## Second review: attack, order, and activation keywords

Visually verified pages 45-48. Replaced 21 placeholder records and added the missing Cache record. Parameterized keyword names/slugs are preserved for compatibility; X and listed actions/types come from the unit or upgrade card. The four AI variants share the complete generic AI rule, with each variant retaining its own action identifier.

- `rules/keywords/agile.json`: p. 46.
- `rules/keywords/armor.json`: p. 46.
- `rules/keywords/arsenal.json`: p. 46.
- `rules/keywords/ataru_mastery.json`: p. 46.
- `rules/keywords/barrage.json`: p. 46.
- `rules/keywords/block.json`: p. 46.
- `rules/keywords/calculate_odds.json`: p. 47.
- `rules/keywords/charge.json`: p. 47.
- `rules/keywords/climbing_vehicle.json`: p. 47.
- `rules/keywords/compel.json`: p. 47.
- `rules/keywords/coordinate.json`: p. 47.
- `rules/keywords/cover.json`: p. 48.
- `rules/keywords/danger_sense.json`: p. 48.
- `rules/keywords/dauntless.json`: p. 48.
- `rules/keywords/defend.json`: p. 48.
- `rules/keywords/direct.json`: p. 48.
- `rules/keywords/disengage.json`: p. 48.
- `rules/keywords/cache.json`: p. 47.
- `rules/keywords/ai_attack.json`: p. 46.
- `rules/keywords/ai_dodge.json`: p. 46.
- `rules/keywords/ai_dodge_move.json`: p. 46.
- `rules/keywords/ai_move.json`: p. 46.

Block's defense-surge/block icons are expanded into words. Printed optional language is retained, including Armor. These records describe this dated rulebook, not a claim that this is the latest online edition.

### Implementation implications (not implemented by this data correction)

- AI is conditional on both no faceup order and one of the listed suppression/damage/casualty conditions. Lack of an order alone is insufficient in this edition. An impossible compulsory action costs one action.
- Charge requires a move that starts melee and targets that enemy with melee weapons.
- Cache explicitly survives the loss of the miniature supplied by its upgrade. General card-owner death logic must preserve this exception.
- Danger Sense includes an optional suppression-retention decision, separate from its extra defense dice.
- Coordinate allows one order, not one per instance. Direct and Coordinate have different timing and range.
- Appendix E (p. 45) orders cover before Dodge, attack modification after Dodge, and suppression before choosing the next attack pool. Preserve those timing windows for optional effects and multiplayer decisions.
- Counterpart (p. 47) has special wound redirection: the last non-Counterpart miniature cannot be defeated while an undefeated Counterpart can receive that wound. Losing a Counterpart removes its card effects. This needs a dedicated casualty rule, not a blanket leader-last shortcut.
