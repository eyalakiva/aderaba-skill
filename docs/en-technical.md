# Aderaba — Technical Guide for Experienced Users (English)

[Back to Main Page](../README.md) | [Non-Technical Guide (English)](en-non-technical.md) | [מדריך טכני (עברית)](he-technical.md)

This repository packages **Aderaba** (by Eyal Akiva) as standalone, portable Agent Skills following the `SKILL.md` convention, in both English and Hebrew.

## Repository Structure

```text
aderaba-skill/
  README.md                  # Bilingual entry point with 4-way guide routing
  LICENSE                    # CC BY-NC-ND 4.0 + open-door permission note
  aderaba-en/
    SKILL.md                 # Complete English mentor skill (name: aderaba)
  aderaba-he/
    SKILL.md                 # Complete Hebrew mentor skill (name: אדרבא)
  docs/
    en-non-technical.md      # English guide for non-technical users
    en-technical.md          # This file
    he-non-technical.md      # Hebrew guide for non-technical users
    he-technical.md          # Hebrew guide for technical users
```

## Installation & Usage

### Option 1: Install as a Persistent Agent Skill (Gemini / Compatible Frameworks)

1. Choose the language directory you want:
   * English: `aderaba-en/SKILL.md` (trigger name: `Aderaba`)
   * Hebrew: `aderaba-he/SKILL.md` (trigger name: `אדרבא` / `אדרבה`)
2. Clone the repository or download the chosen `SKILL.md`:

```bash
git clone https://github.com/eyalakiva/aderaba-skill.git
```

3. Import or save `aderaba-en/SKILL.md` (or `aderaba-he/SKILL.md`) into your Agent Skills environment.
4. Trigger explicitly in any new session:
   * English: `"Hey Aderaba, let's run a Parliament session on my non-profit initiative."`
   * Hebrew: `"היי אדרבא, בוא נתחיל תהליך עבודה עם הפרלמנט על מיזם חברתי."`

### Option 2: Direct Context Injection / Gem / Custom Instructions

Each `SKILL.md` is intentionally self-contained (protocol + all 7 personas + concept glossary + writing constraints in one file) so it can be attached directly to a chat or pasted into a custom system prompt/Gem without external file dependencies.

## Architecture Highlights

* **Strict 13-Step State Machine:** Enforces explicit stop gates at every stage, separates target persona(s) from the founder, and gates Chacham Chanuka behind both user consent and founder reflection (Iron Rule 2).
* **Decisions Bank & Premature-Output Guard (Step 10):** Tracks `[Done]` vs. `[Open]` axes from Step 5 and blocks proactive generation of comprehensive deliverables until the user makes an explicit choice and passes through Vision Refinement (Step 11).
* **Context-Window Resilience (Axis Mileage + Transfer Card):** Tracks session length by resolved axes rather than unavailable token counters. Triggers a lightweight refresh reminder every 2 axes and before major outputs, paired with a deterministic `Transfer Card` serializer and auto-resume header that skips Steps 1–4 in a new context window.
* **Anti-AI Writing Constraints & Direct Execution:** Embeds plain-language rules (no em-dashes, no semicolons, no "not just X, but also Y" clichés) into both the Step 13 Golden Prompt and the one-word `"Execute Now"` flow.

## License & Collaboration

Published under **CC BY-NC-ND 4.0** by **Eyal Akiva** ([`@eyalakiva`](https://github.com/eyalakiva)). Personal and non-commercial use as-is is open with attribution. For forks, custom persona sets, organizational deployments, or commercial permissions, open a note on [GitHub Issues](https://github.com/eyalakiva/aderaba-skill/issues)—permissions are gladly granted in the vast majority of cases to grow connections across the non-profit ecosystem.

*Disclaimer: Aderaba is an AI thinking tool and does not replace professional legal, financial, or security advice.*
