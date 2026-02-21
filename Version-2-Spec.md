<html><head></head><body><h1>VIPERBALL V2 — Engine Architecture Specification</h1>
<p><strong>Individual Talent • Composure • Prestige • Decision AI • Narrative Generation</strong></p>
<p>Prepared for Engineering Implementation | February 2026 | Version 2.0</p>
<hr>
<h2>1. Executive Summary</h2>
<p>This specification defines the V2 engine architecture for Viperball, a collegiate dynasty simulator built around pre-forward-pass gridiron football. The V2 engine replaces the current team-level simulation with a layered system that produces emergent narrative through five interconnected subsystems: the Team Halo (baseline performance), Individual Talent (player-level impact), Composure (dynamic variance), the Prestige Decision Matrix (coaching AI), and Prestige Decay (between-game progression).</p>
<p>The core design principle is computational efficiency with narrative depth. In a 187-team league managing 6,000+ players, the engine cannot evaluate 20 stats per player on every play. Instead, it uses the Team Halo for the 90% of play resolution that is routine, and switches to individual player evaluation only at Critical Contest Points where talent changes outcomes. The result is a sim that feels like it has deep individual player modeling while running at team-level speed.</p>
<blockquote>
<p><strong>Design Philosophy</strong></p>
<p>Team Prestige is the Floor. Player Talent is the Ceiling. Composure is the Weather. The engine resolves most plays at the floor, spikes to the ceiling when stars touch the ball, and Composure determines how wild the variance gets on any given night.</p>
</blockquote>
<hr>
<h2>2. The Halo Model (Team Base + Player Peak)</h2>
<p>The Halo Model is the foundation of the V2 engine. It establishes that Team Prestige provides a baseline performance level for every play, while individual player ratings are only consulted at specific, high-impact moments. This keeps computation cheap while preserving the feeling of individual talent.</p>
<h3>2.1 How the Halo Works</h3>
<p><strong>Team Level (The Floor):</strong> Every play starts with the Team Halo. A Prestige 90 team has a halo that makes their 1st-down dives consistently gain 3–4 yards, their laterals succeed at a high rate, and their defense holds against average opponents. The halo is derived directly from the team's current Prestige rating.</p>
<p><strong>Player Level (The Peak):</strong> When the ball is in the hands of a designated Star player, or when a Star defender is the primary tackler, the engine ignores the Team Halo for that contest and uses the player's individual rating instead. This is the "Stochastic Spike" — the moment where individual talent overrides team averages.</p>
<p><strong>Resolution Rule:</strong> On any given play, identify the Carrier and the Primary Tackler. If either is a Star (top 2–3 players on the roster as designated pregame), use their individual rating for the contest. Everyone else uses the Team Halo.</p>
<h3>2.2 Halo Derivation from Prestige</h3>

Prestige Range | Halo Effect | Baseline Yards/Carry | Lateral Success %
-- | -- | -- | --
90–100 | Elite floor. Routine plays succeed consistently. | 3.8–4.2 | 92%
70–89 | Solid floor. Competent execution on standard plays. | 3.2–3.7 | 85%
50–69 | Average floor. Inconsistent on routine plays. | 2.6–3.1 | 78%
30–49 | Weak floor. Routine plays frequently stall. | 2.0–2.5 | 70%
<30 | Fragile floor. Even standard execution is unreliable. | 1.5–1.9 | 62%


<blockquote>
<p><strong>Critical Path</strong></p>
<p>Phases 1–5 are the engine core. Nothing else works without Power Ratios and the Halo/Star distinction. Phase 6 (Hero Ball + Keying) is the most important paired deployment — shipping one without the other creates a dominant strategy. Phases 7–9 are the "feel" layer that makes the sim produce stories. Phase 10 is pure presentation.</p>
</blockquote>
<hr>
<h2>9. Data Contracts</h2>
<p>The following data structures define the interfaces between subsystems.</p>
<h3>9.1 Player Object</h3>
<pre><code class="language-python">Player {
    id: str
    name: str
    position: str              # Viper, Zeroback, Shiftback, Kicker, etc.
    archetype: enum            # RELIABLE | EXPLOSIVE | CLUTCH
    star_designated: bool      # Set pregame by coaching AI

    # The four talent types (1-100)
    speed: int
    kicking: int
    lateral: int
    tackling: int

    # Derived
    overall: float             # Weighted average based on position
    energy: float              # 100.0 at start, drains per play
    fatigue_tier: enum         # ELITE | STANDARD | LOW (derived from overall)
}
</code></pre>
<h3>9.2 Team State (Per-Game)</h3>
<pre><code class="language-python">TeamGameState {
    team_id: str
    prestige: float            # Current prestige (0-100)
    halo_offense: float        # Derived from prestige
    halo_defense: float        # Derived from prestige
    composure: float           # 60-140, starts at baseline
    avg_energy: float          # Average energy across active roster
    stars: list[Player]        # 2-3 designated star players
    momentum_delta: float      # Running momentum tracker
    is_tilted: bool            # Composure &lt; 70
    hero_ball_target: Player?  # Current force-feed target, if any
    consecutive_star_touches: int  # Triggers defensive keying at 3+
}
</code></pre>
<h3>9.3 Game Context</h3>
<pre><code class="language-python">GameContext {
    is_rivalry: bool
    is_playoff: bool
    is_conference_title: bool
    is_top_10_matchup: bool
    is_trap_game: bool         # Prestige gap &gt; 40
    quarter: int               # 1-4 (or OT)
    time_remaining: float      # Seconds
    score_delta: int           # Home score - Away score
    down: int                  # 1-6
    yards_to_go: int
    field_position: int        # Yards from opponent endzone
}
</code></pre>
<h3>9.4 Post-Game Log</h3>
<pre><code class="language-python">PostGameLog {
    composure_timeline: list[ComposureSnapshot]  # Per-play composure for both teams
    inflection_points: list[InflectionEvent]      # Events that shifted composure &gt; 5pts
    star_plays: list[StarPlay]                    # Every play involving a Star + outcome
    upset: bool
    tilt_triggered: dict[team_id: bool]
    underdog_surge_triggered: bool
    final_prestige_change: dict[team_id: float]
    yar_report: dict[player_id: float]            # Yards Above Replacement per Star
}
</code></pre>
<hr>
<p><em>End of Specification</em></p></body></html>