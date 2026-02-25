**Date:** 2026-02-25
**Scope:** Complete redesign of the offensive strategy layer — kick pass sub-family integration, two new offense styles, formation shells, and defensive style wiring
**Status:** Spec complete, ready for implementation

---

## The Problem

The 9 offensive styles were designed before the V2 engine existed. They predated kick pass sub-families, the 4th down movement mechanic, the Solved Puzzle adaptation system, Film Study Escalation, the composure system, and the coaching personality layer. Each style was a dict of weights and modifiers that controlled play selection, but the play resolution underneath was flat — a kick pass was a kick pass regardless of whether Ground & Pound or Chain Gang called it, a run contest picked the same generic tackler regardless of whether the defense was Pressure or Coverage, and there was no concept of pre-snap formation.

The styles had been patched to survive V2, but they were never redesigned for it. The engine had outgrown the playbook.

More specifically, three structural gaps had emerged:

**The kick pass had no strategic depth.** Phase 1 shipped four kick pass sub-families (Quick Kick, Territory, Bomb, Kick-Lateral) with distinct H2H contest surfaces, but the 9 existing styles all treated "kick_pass" as a single undifferentiated play family. Ground & Pound threw Bombs at the same rate as Ghost. There was no Viperball equivalent of West Coast vs Air Raid — no styles built around the kick pass as their primary weapon.

**There was no pre-snap information layer.** Every play started from an invisible formation. The DC's adaptation system tracked play-family frequency but had no pre-snap read to work with. In real football, the defense reads the formation before the snap and adjusts. Viperball's defense was playing with its eyes closed until the ball was snapped.

**Defensive styles were labels, not mechanics.** The 5 defensive styles (Base, Pressure, Contain, Run-Stop, Coverage) created statistical differences through flat matchup multipliers and DC gameplan suppression, but the individual H2H contest resolution was style-blind. Pressure and Coverage sent the same defenders to tackle the ball carrier, contest the kick pass, and pursue the lateral chain.

---

## What Was Designed

Four interconnected specs, each building on the prior:

### 1. Kick Pass Sub-Family Backfill

Every existing offense style received a `kick_pass_weights` dict controlling the distribution across Quick Kick, Territory, Bomb, and Kick-Lateral. The distributions reflect each style's offensive philosophy:

| Style | Quick Kick | Territory | Bomb | Kick-Lateral | Identity |
|-------|-----------|-----------|------|-------------|----------|
| Ground & Pound | 80% | 15% | 0% | 5% | Play-action safety valve |
| Lateral Spread | 15% | 30% | 10% | 45% | Entry into lateral chains |
| Boot Raid | 35% | 40% | 10% | 15% | Positioning for snap kicks |
| Ball Control | 70% | 25% | 0% | 5% | Conservative chain-mover |
| Ghost | 25% | 25% | 35% | 15% | Deep shots off misdirection |
| Stampede | 50% | 25% | 5% | 20% | Tempo accelerator |
| Chain Gang | 10% | 15% | 15% | 60% | First link in the chain |
| Slick 'n Slide | 40% | 35% | 5% | 20% | RKPO reads |
| Balanced | 30% | 35% | 15% | 20% | No tendency |

Ground & Pound and Ball Control at 0% Bomb is a hard zero — these styles philosophically reject deep ball risk. Chain Gang at 60% Kick-Lateral means the kick pass literally exists to feed the lateral chain. Ghost at 35% Bomb is the third-highest Bomb user in the game because misdirection creates the single-coverage deep shots that Bombs need.

Boot Raid also received a `kick_pass_weights_attack` variant for the Launch Pad zone — when Boot Raid enters its attack mode, it shifts to 50% Quick Kicks (positioning shots before snap kick attempts) and 0% Bombs (why bomb when you can snap kick for 5 points?).

### 2. East Coast & Shock & Awe

Two new offense styles that fill the kick-pass-philosophy gap, bringing the total from 9 to 11.

**East Coast** is the West Coast Offense of Viperball. Short, rhythmic Quick Kicks that move the chains methodically. The ZB kicks to Flankers and the Halfback in space, who run after the catch. 42% of plays are kick passes — highest in the game. 55% of those are Quick Kicks. The offense wins by possession dominance: long drives, high conversion rate, low punting. The opponent can't score if they don't have the ball.

Style-specific mechanics include rhythm escalation (3+ consecutive completions boost accuracy by 5%), a possession drive bonus (+8% conversion rate on drives lasting 6+ plays), and a YAC bonus on Quick Kicks. East Coast also received four weight modes: base, attack (red zone — shifts to 75% Quick Kicks), siege (starting inside own 10 — Quick Kicks to escape safely), and chase (trailing by 10+ — forces deeper kick passes at higher tempo).

**Shock & Awe** is the Air Raid. Bomb Kicks from everywhere at maximum tempo. 38% of plays are kick passes, and 45% of those are Bombs — the highest Bomb volume in the game. Completion rate is low (~35% on Bombs), interception rate is high, and the offense doesn't care. A single Bomb completion goes for 30-40 yards. The style has a `volume_shooting` flag that prevents the AI from pulling back after interceptions — the identity demands that it keeps bombing regardless.

The interplay between the two styles creates a genuine defensive puzzle. Pressure defense destroys East Coast (0.82 multiplier — collapses the pocket before the short kick can land) but helps Shock & Awe (1.12 — blitzing leaves single coverage deep, and Bombs feast on 1-on-1). Coverage blankets Shock & Awe (0.78 — deep safeties positioned exactly where Bombs land, INTs spike) but barely dents East Coast (0.90 — Quick Kicks complete underneath coverage). A DC can't just say "play Coverage" and be safe against both kick-pass offenses. The scouting decision matters.

### 3. Formation Shells

Four pre-snap alignment shells that create a visible information layer for the defense to read:

**Tight** — 2-back power set, SB and VP in close. Boosts inside runs (+0.8 to +1.0 yards on dives and power), suppresses edge plays and deep kick passes. The play-action setup for Quick Kicks off heavy run looks.

**Split** — Standard balanced alignment. No modifiers up or down. The baseline that every other formation deviates from. Hardest for the DC to read because it doesn't telegraph intent.

**Spread** — Maximum horizontal spacing, 4 targets deployed wide. Boosts kick passes (+0.05 to +0.06 on Territory and Bomb completion), edge runs (+0.8 to +1.0), and lateral chains (+0.6). Suppresses inside runs (-1.0 on dives) and increases sack exposure (+0.05). This is where East Coast and Shock & Awe live.

**Heavy** — Maximum interior density, 8 bodies within 5 yards of the ball. Massive inside run bonuses (+1.2 to +1.5 on dive and power) but terrible for kick passes (-0.06 to -0.10 on Territory and Bomb completion). Goalline, short yardage, and clock-killing.

Each of the 11 offense styles received a `formation_weights` dict. Ground & Pound runs 40% Heavy and 30% Tight. Chain Gang and Shock & Awe both run 70% Spread. Ghost runs an even 20/30/30/20 distribution because unpredictability is the formation strategy.

The formation system uses Formation-First play selection: the formation is chosen before the play call, and the play family weights are adjusted for formation coherence. Heavy formation suppresses kick pass selection; Spread formation suppresses inside run selection. This creates realistic pre-snap sequencing and gives the DC a meaningful read window.

Formation × Defense matchup multipliers stack multiplicatively with the existing Style × Defense multipliers. Coverage vs Spread = 0.85 (coverage blankets). Heavy vs Coverage = 1.12 (nothing to cover). The combined multiplier for Shock & Awe in Spread vs Coverage is 0.78 × 0.85 = 0.663 — a 33% yardage suppression. A combined multiplier floor of 0.70 prevents unplayable blowouts.

The DC formation read system lets the DC (based on instincts_factor) correctly identify the formation's intent and partially negate the formation advantage. Elite DCs read correctly ~70% of the time. Ghost gets a -0.10 penalty to the DC's read chance — it's specifically designed to be unreadable.

Weather shifts formation tendencies toward safety: sleet pushes Chain Gang from 70% Spread down to ~50%, forcing them into Tight and Heavy looks that don't match their identity.

### 4. Defensive Style Wiring

The deepest layer. Each of the 5 defensive styles received `personnel_weights` dicts controlling which defenders show up in H2H contests across four contest surfaces:

**Run Tackler Pool** — Run-Stop loads 40% line anchors (interior dominance on dive and power). Coverage pulls edges into coverage, relying more on cornerback tackling for outside runs.

**Kick Pass Coverage Pool** — Coverage puts cornerbacks at 40% (elite man coverage). Pressure has edge at only 5% in the coverage pool because edges are rushing, leaving the secondary thin.

**Sack Model** — Replaced the flat sack rate with a rush_count / protection / release_time formula. Pressure sends 4 rushers base with a 35% blitz chance. Formation modifies protection (Heavy = 7 blockers, Spread = 5). Sub-family modifies release time (Bombs = 1.4x, Quick Kicks = 0.6x). This produces a 14% sack rate for Pressure vs Spread + Bomb but only 4% for Pressure vs Spread + Quick Kick. The counter-play is mechanical: East Coast survives Pressure through quick release.

**Lateral Pursuit Pool** — Contain has the most balanced pursuit pool (high cornerback + spotback representation — disciplined, positionally sound defenders). This produces higher aggregate pursuit quality against lateral chains, giving a mechanical explanation for Contain's 0.78 multiplier against Chain Gang.

The coaching instincts hook tightens the personnel pool for elite DCs — a DC with 0.85 instincts shifts +12% toward the correct position group for the detected play, getting the right defender to the right spot more often.

The long-term trajectory: as the personnel system matures, it produces emergent matchup outcomes that can gradually replace the flat lookup-table multipliers entirely. For the initial implementation, both systems coexist — flat multipliers reduced to 50% of their current deviation from 1.0, personnel system at full strength.

---

## The Full Interaction Chain

After all four specs ship, a single play resolves through this sequence:

1. **Offense selects formation** from style's `formation_weights` + game state situational overrides
2. **Offense selects play family** from active weight mode (base/attack/siege/chase), adjusted by formation coherence
3. **If kick pass → select sub-family** from style's `kick_pass_weights` (active variant)
4. **DC reads formation** (instincts-based read chance, Ghost penalty applies)
5. **Defense selects defender** from style's personnel pool (position group × contest-appropriate attribute)
6. **Sack check** (rush_count vs protection vs release time)
7. **H2H contest resolves** between carrier/kicker and selected defender
8. **Multiplier stack applies:** style×defense × formation×defense × DC read adjustment × personnel quality

Every layer is independent and multiplicative. The game engine goes from a system where "Contain beats Chain Gang because we said 0.78" to a system where Contain beats Chain Gang because disciplined pursuit from corners and spotbacks closes lateral lanes, Spread formation is correctly read 65% of the time by a decent DC, and the Kick-Lateral sub-family (Chain Gang's bread and butter) draws the highest-awareness cornerback from Contain's coverage pool.

---

## Implementation Sequence

| Phase | Spec | Estimated Scope | Dependencies |
|-------|------|----------------|-------------|
| **2a** | Kick Pass Sub-Family Backfill | Light — add dicts to 9 existing styles | Phase 1 (shipped) |
| **2b** | East Coast + Shock & Awe | Medium — 2 new style dicts, 10 matchup tuples, AI coach wiring, 6 style-specific mechanics | 2a |
| **3** | Formation Shells | Medium-heavy — 4 formations, 20 formation×defense tuples, formation-first play selection, DC read system, weather interaction | 2b |
| **4** | Defensive Style Wiring | Heavy — personnel pools for all 5 styles, 4 contest surfaces rewired, sack model, pursuit quality model, coaching hooks | 3 |

Batch validation at each phase: 100 games per style × all defense matchups. Final cross-validation after Phase 4: 11 offense × 5 defense × 4 formations × 20 games = 4,400 games minimum.

---

## Design Principles

**Emergent behavior over declared behavior.** The flat matchup multiplier table was the right tool when the engine had 5 styles and simple resolution. With 11 styles, 4 formations, 4 kick pass sub-families, and individual H2H contests, the matchup outcomes should emerge from the mechanics. A 0.78 multiplier is a design target — the personnel system should produce approximately that level of suppression through its own resolution. If it does, the flat multiplier can be deprecated.

**Formation-first, not play-first.** The formation goes down before the play call. This is how real football works — the offense lines up, the defense reads the formation and adjusts, then the ball is snapped. Play-first selection (pick the play, then figure out the formation) produces less realistic game flow and gives the DC nothing to read pre-snap.

**Every style needs an answer to its counter.** East Coast gets crushed by Pressure. The answer is the chase weight mode + quick release time on Quick Kicks. Shock & Awe gets blanked by Coverage. The answer is siege mode Bombs from the goal line + tempo fatigue export that exhausts the secondary over four quarters. The counter exists, and the counter to the counter exists. That's strategic depth.

**Weather is a formation disruptor, not just a kicking disruptor.** Sleet pushes lateral-heavy styles out of Spread and into safety formations. Heavy wind kills kicking accuracy. Extreme heat drains stamina, punishing high-tempo styles. Weather should change *how* a team plays, not just *how well* they play.

**The DC is the most important defensive player.** Formation reads, Solved Puzzle tracking at the formation-play level, instincts-driven personnel tightening — the DC's attributes drive the entire defensive system. An elite DC with 0.90 instincts turns a mediocre roster into a defensive wall. A bad DC with 0.30 instincts wastes elite defensive talent by putting the wrong defenders in the wrong spots. This creates clear dynasty recruiting incentives: invest in a great DC.

---

## What This Unlocks

**Meaningful offensive identity across 11 styles.** A Ground & Pound game looks, feels, and statistically profiles differently from a Shock & Awe game at every layer — play selection, formation tendency, kick pass sub-family distribution, and how the defense responds.

**Real scouting and gameplanning for dynasty mode.** When you see your next opponent runs East Coast, you know: play Pressure, they'll be in Split/Spread, they'll Quick Kick 55% of their kick passes, and if your DC solves Quick Kicks they have to shift to Territory at a rate outside their comfort zone. That's a gameplan.

**DC formation reads feeding broadcast narrative.** The play-by-play can now say "Agnes Scott comes out HEAVY — the defense loads the box — Power Flanker Bennett dives for 6." Over a season, tendencies emerge in the logs that a savvy analyst could spot.

**The foundation for the run sub-family work.** The engineer's Phase 2 (run play H2H differentiation) now has a defender selection system to plug into. When dive becomes OL-power vs DL-power and speed option becomes edge-speed vs edge-speed, the personnel pool determines *which* DL or edge defender contests it. The architecture is ready.

**LLM-ready game data.** Every play now carries formation, sub-family, defender selection, and the full modifier stack. When the export system generates JSON for AI-powered game recaps, the LLM has enough context to write "The Shock & Awe offense came out Spread on every snap in the second half, bombing away despite two interceptions — the Coverage defense just couldn't keep up with the tempo." That sentence is derivable from the structured data.
