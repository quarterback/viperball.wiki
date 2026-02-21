
<h2>SITREP: V2 Engine Architecture Rebuild</h2>
<p><strong>Date:</strong> 2026-02-21 | <strong>Branch:</strong> <code>claude/validate-mechanics-spec-7tkGQ</code></p>
<h3>What Changed</h3>
<p>Rebuilt the core game engine from V1.5 (player-level sigmoid resolution) to the full V2 architecture described in the QA spec. This was a 10-phase implementation touching 5 files (+1,146 lines). Every V2 system ships behind a feature flag (<code>V2_ENGINE_CONFIG</code>) so individual systems can be toggled for A/B testing or rollback without reverting code.</p>
<h3>Systems Implemented</h3>

Phase | System | Status | Notes
-- | -- | -- | --
1 | Power Ratio Contest | LIVE | Replaces additive sigmoid with multiplicative (carrier/tackler)^1.8. Feature flag toggles between v1 and v2.
2 | Halo Model | LIVE | Prestige → halo derivation table. 90% of plays resolve at team level; stars use individual ratings.
3 | Fatigue Tiers | LIVE | Elite (0.8x drain) / Standard / Low (1.5x drain) based on overall rating.
4 | R/E/C Archetypes | LIVE | Reliable (tight variance), Explosive (boom/bust), Clutch (+15% in pressure). Additive on top of position archetypes.
5 | Star Override | LIVE | Pregame designation (up to 3/team, min 75 OVR). Performance floor. Explosive stars keep full variance.
6 | Hero Ball + Keying | LIVE | Force-feed after 3+ consecutive star touches. Defense keys after 4+ (diminishing returns).
7 | Composure | LIVE | Dynamic 60-140 range. Tilt at <70, 5-pt hysteresis exit. Pregame context (rivalry/playoff/trap). Underdog surge in Q4.
8 | Prestige Decision Matrix | LIVE | ai_coach now prestige-driven. Bravado tiers (90+/70+/<40). Panic decisions when tilted. Desperation override.
9 | Prestige Decay | LIVE | Per-game asymmetric: fast decay on loss, slow rebuild on win. Streak amplifiers. Season-end 20% mean regression.
10 | Narrative Gen | LIVE | YAR (Yards Above Replacement), headline generator with composure-driven templates (upset, tilt_collapse, comeback, etc).


<p>Power ratio produces lower scoring, tighter margins, more close games, fewer blowouts. This is the intended design target.</p>
<h3>Known Tuning Needed</h3>
<ul>
<li><strong>Composure tilt threshold may be too conservative.</strong> Zero tilts in 30 games means the -8/-10 event penalties aren't stacking fast enough to breach 70. May need to lower the threshold to ~75 or increase event magnitudes.</li>
<li><strong>Star designation threshold (75 OVR)</strong> leaves some generated teams with 0-1 stars. Could lower to 72 for smaller programs or scale by prestige.</li>
<li><strong>Fatigue tier distribution</strong> is 82% Standard — working as intended (elite is rare, low is very rare), but Low tier barely exists at 1%. May want to widen the bands.</li>
</ul>
<h3>Backward Compatibility</h3>
<p>Engine constructor now accepts optional <code>home_prestige</code>, <code>away_prestige</code>, <code>is_playoff</code>, <code>is_trap_game</code>. All default to neutral values — existing callers don't need to change anything.</p>
<hr>
<p>That should slot right into your captain's log. The tilt tuning is the main thing I'd flag for the next pass — the system is wired correctly but the numbers are conservative enough that it rarely fires.</p></body></html>


<hr>
<h2>VIPERBALL V2 Spec vs. Implementation — Gap Analysis</h2>
<h3>Methodology</h3>
<p>I searched every file in <code>engine/</code>, <code>viperball_v2/</code>, and supporting scripts for implementations of each spec subsystem. The primary engine is <code>engine/game_engine.py</code> (~308KB, ~7000 lines).</p>
<hr>
<h3>Section 2: Halo Model — NOT IMPLEMENTED</h3>
<p><strong>Spec requires:</strong> A Team Halo derived from Prestige that provides baseline play resolution for 90% of plays, with individual player ratings only consulted for Star-designated players at Critical Contest Points.</p>
<p><strong>What exists:</strong> The engine resolves <em>every play</em> at the individual player level. <code>_contest_run_yards()</code> at <code>game_engine.py:3515</code> always reads carrier and tackler attributes directly — there is no team-level halo floor. Team averages (<code>avg_speed</code>, <code>avg_stamina</code>, <code>kicking_strength</code>, <code>lateral_proficiency</code>, <code>defensive_strength</code>) exist on the <code>Team</code> class (<code>game_engine.py:671</code>) but are only used for breakaway checks and carrier selection weighting, not as a "halo" that replaces individual resolution.</p>
<p><strong>Missing pieces:</strong></p>
<ul>
<li>No <code>halo_offense</code> / <code>halo_defense</code> derived from prestige</li>
<li>No prestige-to-halo derivation table (the 5-tier system in spec 2.2)</li>
<li>No conditional "use halo vs. use player rating" branching</li>
<li>No "90% team-level / 10% individual" resolution split</li>
<li>Prestige exists in <code>season.py</code> and <code>nil_system.py</code> but is never passed into the game engine at all</li>
</ul>
<p><strong>Gap severity: CRITICAL</strong> — This is the foundational layer the entire V2 architecture builds on.</p>
<hr>
<h3>Section 3: Individual Talent System — PARTIALLY IMPLEMENTED (divergent design)</h3>
<h4>3.1 Player Archetypes — DIVERGENT</h4>
<p><strong>Spec requires:</strong> Three archetypes (Reliable, Explosive, Clutch) with specific variance profiles:</p>
<ul>
<li>Reliable: clamp roll to rating ±10</li>
<li>Explosive: full 0–100 roll range</li>
<li>Clutch: standard variance + conditional boost</li>
</ul>
<p><strong>What exists:</strong> The engine has a <em>position-based</em> archetype system (<code>game_engine.py:314-507</code>) with ~20 archetypes: <code>kicking_zb</code>, <code>running_zb</code>, <code>distributor_zb</code>, <code>dual_threat_zb</code>, <code>receiving_viper</code>, <code>power_viper</code>, <code>speed_flanker</code>, <code>reliable_flanker</code>, etc. These archetypes modify play outcomes through multipliers (fumble rate, yards per touch, breakaway bonus) but do <strong>not</strong> implement the three-archetype variance model from the spec.</p>
<p>The <code>viperball_v2/player.py</code> file has a separate (unused in the main engine) set of archetypes (<code>chaos_operator</code>, <code>option_master</code>, etc.) that also don't match the spec's Reliable/Explosive/Clutch model.</p>
<p><strong>Missing:</strong> The spec's variance clamping mechanism. No roll is clamped to <code>rating ± 10</code> for Reliable; no "full 0-100" unclamped roll for Explosive; no <code>+15%</code> conditional boost for Clutch.</p>
<h4>3.2 Discrete Talent Types — PARTIALLY ALIGNED</h4>
<p><strong>Spec requires:</strong> Exactly 4 talent types: Speed, Kicking, Lateral, Tackling (1–100).</p>
<p><strong>What exists:</strong> The <code>Player</code> class (<code>game_engine.py:553</code>) has the 4 core stats (speed, kicking, lateral_skill, tackling) <strong>plus</strong> 6 extended attributes (agility, power, awareness, hands, kick_power, kick_accuracy). The 4 core stats roughly match the spec, but the engine uses all 10 attributes in contest resolution, not just the 4 at specific Critical Contest Points.</p>
<h4>3.3 Power Ratio Contest Resolution — NOT IMPLEMENTED</h4>
<p><strong>Spec requires:</strong> <code>success_chance = (carrier_rating / tackler_rating) ^ 2</code> — a multiplicative/power-ratio system where the gap between elite and average feels exponential.</p>
<p><strong>What exists:</strong> The engine uses <strong>additive sigmoid-based</strong> contest resolution (<code>game_engine.py:3515-3634</code>):</p>
<pre><code class="language-python">delta = off_skill - def_skill  # additive
center = 5.0 + 2.5 * (2.0 / (1.0 + math.exp(-delta / 12.0)) - 1.0)  # sigmoid
yards = random.gauss(center, variance)
</code></pre>
<p>This is explicitly the opposite of what the spec calls for — additive resolution rather than multiplicative power ratios.</p>
<h4>3.4 Star Override — NOT IMPLEMENTED</h4>
<p><strong>Spec requires:</strong> <code>star_designated</code> boolean, pregame designation of 2-3 Stars, performance floor of <code>max(roll, player_rating - 10)</code> for Reliable/Clutch Stars only.</p>
<p><strong>What exists:</strong> No <code>star_designated</code> field. No pregame star selection. No performance floor mechanism.</p>
<h4>3.5 Fatigue as Talent Expression — PARTIALLY ALIGNED</h4>
<p><strong>Spec requires:</strong> Three fatigue tiers (Elite 0.8x drain, Standard 1.0x, Low 1.5x) with per-point stat loss varying by tier.</p>
<p><strong>What exists:</strong> The engine has a per-player fatigue system (<code>game_engine.py:6042-6083</code>) with progressive drain by quarter and a fatigue cliff model. However:</p>
<ul>
<li>Drain rate is <strong>not</strong> tiered by player overall rating</li>
<li>There are no Elite/Standard/Low tier designations</li>
<li>The drain is role-based (carrier: 1.8, tackler: 1.2) and quarter-based, not talent-tiered</li>
<li>The <code>player_fatigue_modifier</code> uses fixed energy thresholds (80/60/40/20%) rather than rating-derived tiers</li>
</ul>
<h4>3.6 Hero Ball + Defensive Keying — NOT IMPLEMENTED</h4>
<p><strong>Spec requires:</strong> Force-feeding a Star whose overall exceeds roster average by 15+ points (2x touch percentage), with counter-mechanic of Defensive Keying (+15% Awareness, -10% Stamina on the keying defender) after 3+ consecutive touches. Must ship as a pair.</p>
<p><strong>What exists:</strong> The engine tracks <code>consecutive_star_touches</code> is not present. <code>hero_ball_target</code> does not exist. No force-feeding or keying logic.</p>
<hr>
<h3>Section 4: Composure System — NOT IMPLEMENTED</h3>
<p><strong>Spec requires:</strong> A per-team Composure variable (60–140 range, starting at 100), modified by pregame context and in-game momentum events. Includes:</p>
<ul>
<li>Baseline modifiers for rivalries (+15% variance), playoffs (+25%), trap games (-15/+15)</li>
<li>In-game shifts: turnover -8, TD +6/-4, failed conversion -10, etc.</li>
<li>Tilt mechanic at Composure &lt; 70 (Awareness -15%, Fumble Risk 1.2x, panic AI)</li>
<li>5-point hysteresis for tilt recovery</li>
<li>Underdog Surge: fatigue slowed 15% for underdog leading in Q4</li>
</ul>
<p><strong>What exists:</strong></p>
<ul>
<li><code>composure</code> exists <strong>only</strong> as a coaching staff attribute in <code>coaching.py:197</code> (a 25–95 rating of the head coach, not a per-game team variable)</li>
<li><code>composure_amplification</code> in <code>coaching.py:86</code> narrows game rhythm variance for "motivator" coaches — this is a static pregame modifier, not a dynamic in-game system</li>
<li><code>_home_momentum_plays</code> / <code>_away_momentum_plays</code> are tracked (<code>game_engine.py:1957-1958</code>) but only used for minor momentum effects, not the spec's Composure system</li>
<li>Rivalry games apply flat stat boosts (<code>_apply_rivalry_boost</code>), not variance amplification</li>
<li>No tilt mechanic, no composure clamping, no hysteresis, no underdog surge, no composure timeline</li>
</ul>
<p><strong>Gap severity: CRITICAL</strong> — The entire "feel" layer that generates upsets, trap games, and late-game collapses does not exist.</p>
<hr>
<h3>Section 5: Prestige Decision Matrix — PARTIALLY IMPLEMENTED (different design)</h3>
<p><strong>Spec requires:</strong> Coaching AI that uses prestige as a proxy for confidence, with a specific aggression formula:</p>
<pre><code class="language-python">aggression = base_aggression * energy_mod * delta_mod * composure_mod
</code></pre>
<p>Three decision outputs: HUNT_TD, SNAP_KICK, FIELD_GOAL. Prestige bravado tiers (90+, 70-89, &lt;70) with specific 4th/5th/6th down behaviors. Conference Culture differentiation in the 70-89 tier. Desperation override at &lt;2:00 with score_delta &gt; 9.</p>
<p><strong>What exists:</strong> The <code>ai_coach.py</code> has an aggression system (<code>ai_coach.py:257-428</code>) but it's <strong>not prestige-driven</strong>. It uses a coaching "template" system with 5 templates (aggressive, balanced, conservative, adaptive, volatile), each with a <code>base_aggression</code> value. The aggression calculation considers:</p>
<ul>
<li>Score delta (trailing → +0.20, leading → -0.20)</li>
<li>Critical downs (4th/5th → aggression bumps)</li>
<li>Coaching instincts attribute</li>
</ul>
<p>But it does <strong>not</strong> incorporate:</p>
<ul>
<li>Team prestige as a base</li>
<li>Composure modifier (since Composure doesn't exist)</li>
<li>The three-output decision (HUNT_TD / SNAP_KICK / FIELD_GOAL)</li>
<li>Prestige bravado tiers</li>
<li>Conference culture axis</li>
<li>Desperation override</li>
</ul>
<p>The engine does have snap kick aggression per offensive style (<code>snap_kick_aggression</code> in various offense styles), and some late-down kicking decision logic, but this is style-driven, not prestige-driven.</p>
<hr>
<h3>Section 6: Prestige Decay — PARTIALLY IMPLEMENTED (different mechanism)</h3>
<p><strong>Spec requires:</strong> Between-game prestige adjustment with asymmetric decay:</p>
<ul>
<li>Win vs higher prestige: +2 to +4</li>
<li>Loss vs lower prestige (upset): -4 to -6</li>
<li>3-game losing streak: additional -3</li>
<li>Season-end regression: 20% toward mean (50)</li>
<li>Tier boundary effects (crossing 90/70/50/30 changes AI behavior)</li>
</ul>
<p><strong>What exists:</strong> <code>compute_team_prestige()</code> in <code>nil_system.py:463-490</code> recalculates prestige once per offseason from cumulative historical record (win%, championships, recent wins). It does <strong>not</strong> adjust after each game. There is no:</p>
<ul>
<li>Per-game prestige adjustment</li>
<li>Asymmetric decay (fast loss, slow rebuild)</li>
<li>Losing/winning streak modifiers</li>
<li>Season-end regression toward mean</li>
<li>Tier boundary crossing effects on in-game behavior</li>
</ul>
<p>Prestige tiers exist (<code>season.py:280-286</code>) with thresholds at 80/60/40/20, but these are only used for matchup display, not engine behavior.</p>
<hr>
<h3>Section 7: Narrative Generation — NOT IMPLEMENTED</h3>
<p><strong>Spec requires:</strong></p>
<ul>
<li>Yards Above Replacement (YAR) per Star player</li>
<li>Headline Generator with templates driven by Composure log inflection points</li>
<li>Composure Graph (UI) showing per-play composure for both teams</li>
</ul>
<p><strong>What exists:</strong> The engine generates a <code>game_summary</code> with detailed stats (box scores, EPA, OPI, etc.) but none of the V2 narrative systems:</p>
<ul>
<li>No YAR calculation (would need halo baseline to compute "expected yards")</li>
<li>No headline generator / template system</li>
<li>No composure timeline / graph (no composure data to graph)</li>
<li>No inflection point tracking</li>
</ul>
<hr>
<h3>Section 9: Data Contracts — DIVERGENT</h3>
<p><strong>Spec <code>Player</code> object requires:</strong> <code>archetype: enum (RELIABLE | EXPLOSIVE | CLUTCH)</code>, <code>star_designated: bool</code>, <code>speed/kicking/lateral/tackling</code> (exactly 4), <code>energy</code>, <code>fatigue_tier: enum</code></p>
<p><strong>What exists:</strong> <code>Player</code> at <code>game_engine.py:553</code> has ~20+ position-based archetypes (not the 3-archetype enum), no <code>star_designated</code>, 10 attributes (not 4), <code>game_energy</code> (similar to <code>energy</code>), no <code>fatigue_tier</code></p>
<p><strong>Spec <code>TeamGameState</code> requires:</strong> <code>composure</code>, <code>is_tilted</code>, <code>hero_ball_target</code>, <code>consecutive_star_touches</code>, <code>momentum_delta</code>, <code>stars: list[Player]</code></p>
<p><strong>What exists:</strong> None of these fields exist on any team state object.</p>
<p><strong>Spec <code>GameContext</code> requires:</strong> <code>is_trap_game</code>, <code>is_rivalry</code>, <code>is_playoff</code>, composure integration</p>
<p><strong>What exists:</strong> <code>is_rivalry</code> is tracked. <code>is_playoff</code> is not passed to the engine. <code>is_trap_game</code> does not exist.</p>
<p><strong>Spec <code>PostGameLog</code> requires:</strong> <code>composure_timeline</code>, <code>inflection_points</code>, <code>star_plays</code>, <code>upset</code>, <code>tilt_triggered</code>, <code>underdog_surge_triggered</code>, <code>yar_report</code></p>
<p><strong>What exists:</strong> None of these fields exist in the post-game output.</p>
<hr>
<h3>Summary Scorecard</h3>

Spec Section | Status | Notes
-- | -- | --
2. Halo Model | NOT IMPLEMENTED | No team-level halo, no prestige→engine integration
3.1 Archetypes (R/E/C) | NOT IMPLEMENTED | Has 20+ position archetypes instead of 3 variance archetypes
3.2 Four Talent Types | Partial | Has the 4 + 6 more; not restricted to 4
3.3 Power Ratio | NOT IMPLEMENTED | Uses additive sigmoid, not multiplicative power ratio
3.4 Star Override | NOT IMPLEMENTED | No star designation or performance floor
3.5 Fatigue Tiers | Partial | Has per-player fatigue, but not tiered by rating
3.6 Hero Ball + Keying | NOT IMPLEMENTED | Neither system exists
4. Composure | NOT IMPLEMENTED | No dynamic per-game composure system
5. Decision Matrix | Partial | Has aggression system, but not prestige-driven
6. Prestige Decay | Partial | Offseason recalculation only, no per-game adjustments
7. Narrative Gen | NOT IMPLEMENTED | No YAR, no headlines, no composure graph
9. Data Contracts | Divergent | Most spec fields don't exist


<h3>Key Architectural Observations</h3>
<ol>
<li>
<p><strong>The engine is a V1.5, not V2.</strong> It has evolved substantially (player-level contest resolution, archetypes, coaching AI, weather, EPA metrics) but has not adopted the V2 layered architecture described in the spec.</p>
</li>
<li>
<p><strong>Prestige is disconnected from the game engine.</strong> Prestige exists in <code>season.py</code> and <code>nil_system.py</code> for recruiting, NIL, and matchup labeling, but is never passed to <code>ViperballEngine</code> and has zero effect on play resolution, coaching decisions, or game feel.</p>
</li>
<li>
<p><strong>The current archetype system is richer but different.</strong> The spec's 3-archetype model (Reliable/Explosive/Clutch) is a variance-control system. The current 20+ position-based archetypes are a role-specialization system. These are complementary — the spec's R/E/C could layer on top of the existing position archetypes.</p>
</li>
<li>
<p><strong>Contest resolution is fundamentally different.</strong> The spec wants multiplicative power ratios. The engine uses additive sigmoid with Gaussian noise. This is the deepest architectural change required.</p>
</li>
<li>
<p><strong>The Composure system is the largest missing "feel" subsystem.</strong> Without it, upsets are purely random rather than narratively driven. The engine has <code>game_rhythm</code> (a pregame random roll) as a rough proxy, but it doesn't shift during the game.</p>
</li>
</ol></body></html>