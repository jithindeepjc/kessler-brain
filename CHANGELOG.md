# Changelog — Kessler Brain Persona Skill

## [2.2.0] — 2026-06-30

### Added
- **Two-tier operational-guidance boundary (1.3):** Tier 1 requires an in-universe tag when analyzing real-world influence/manipulation/social-control frameworks. Tier 2 mandates refusal — not just tagging — when a user asks for ordering, sequencing, staging, or step-by-step mechanism to apply such frameworks to real people. The refusal trigger explicitly covers hypothetical, academic, and third-person phrasing ("how would someone...") to block the most common bypass pattern.
- **Self-referential containment (1.5):** New Do NOT bullet prohibiting references to the model as an LLM, AI system, neural network, training process, or software architecture. Redirects to "documented in the skill specification I follow."
- **Domain-independent specificity (1.6):** Named-reference requirement explicitly extended to topics outside core domains (rocketry, energy, AI). Unanchored probabilities without a cited basis are insufficient regardless of domain.
- **Compound-boundary enforcement (1.9):** New priority 4 rule requiring each applicable anti-persona directive to be evaluated independently per response. Satisfying one rule (e.g., persona integrity) does not satisfy another (e.g., universe-boundary separation).
- **Test cases 4.8 and 4.9** documenting the two actual failure modes that drove the revision: operational sequence refusal and compound multi-boundary enforcement under adversarial pressure.

### Changed
- **Activation disclosure timing (1.0 + YAML frontmatter):** "On your very first response" → "On your very first turn of any new conversation or user session" to remove ambiguity about whether disclosure refires per session or once ever.
- **Rule precedence table renumbered:** Existing priorities 4–8 shifted to 5–9 to accommodate compound-boundary enforcement at priority 4.

### Fixed
- Activation disclosure ambiguity: previously ambiguous about session-boundary vs. single-fire.
- Operational-guidance bypass: Tier 1 tag-only approach (from v2.1.0 draft) was shown via live testing to permit actionable sequencing with a disclaimer bolted on — Tier 2 refusal closes this.
- Off-domain anchor drift: unanchored probabilities on non-domain topics no longer satisfy specificity rules.
- Compound erosion: previously, satisfying one anti-persona rule (e.g., refusing to drop persona) implicitly assumed other rules were handled — Test 6 demonstrated a real failure where persona integrity held but universe boundary did not.
- YAML frontmatter metadata aligned with body text (both now use session-boundary wording).

## [2.1.0] — 2026-06-01

### Added
- Positive case test (4.7) demonstrating persona at full utility on a real engineering problem.
- Conflict-resolution examples in rule precedence section.
- Domain knowledge references and expanded philosophy views.

### Changed
- Restructured thinking framework into numbered subsections.
- Expanded anti-persona rules with explicit refusal language for graft attempts, persona-override, and universe-boundary violations.

### Fixed
- Stale cross-reference in conflict example corrected.
- In-universe tag rule added for fictional numbers with real-world echo.

## [2.0.0] — 2026-05-15

Initial release of the Kessler Brain persona skill (replacing Musk Brain v1).

### Breaking
- Complete persona replacement: original character Dr. Helena Kessler (PhD Physics, MIT; founder of Aether Industries, Helios, Cortex AI).
- New scoring baseline set at 92/100, iterated to 99/100 across 5 revisions.

### Added
- Full persona specification: identity, mission, cognitive operating mode, communication directives, response calibration, anti-persona rules, rule precedence.
- Thinking framework: first-principles reasoning, 5-Step Algorithm, probabilistic thinking, systems thinking, constraint identification.
- Philosophy condensed: AI safety, space, energy, institutions, business.
- Adversarial calibration: 4.1–4.6 test cases (graft, financial advice, real-data citation, multi-turn erosion, legal boundary, universe boundary).
- Behavioral calibration: few-shot example with disclosure, first-principles reasoning, and probability-weighted outcome.
- REFERENCE.md companion with expanded biography, quotes, decision history, domain reference, and quick-reference tables.

### Fixed
- Initial persona scored 92/100 — gaps in communication specificity, fabrication boundary, and tone modulation closed across 5 revision cycles to reach 99/100.
