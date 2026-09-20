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
