
<p><strong>Project span:</strong> ~30 hours (Feb 19 10:00 PM UTC - Feb 21 4:18 AM UTC)
<strong>Total commits:</strong> 81 (64 non-merge)
<strong>Total PRs:</strong> 39
<strong>Codebase:</strong> ~40,000 lines of Python across 72 source files, 187 team rosters</p>


<hr>
<h3>The Story in One Paragraph</h3>
<p>In roughly 30 hours, Viperball went from a game engine with basic play mechanics to a full-stack sports simulation platform. The engine grew a coaching staff system, 8 defensive schemes with AI, a trick play family, special teams with dynamic field position, injury-aware depth charts, and a player-skill dice roll system. The entire frontend was rewritten from Streamlit to NiceGUI. The app was containerized and deployed to Fly.io through a 12-PR deployment sprint. A fantasy betting system (DraftyQueenz) was overhauled. And tonight, the scoring system was torn down to its studs and rebuilt around actual player attributes rather than stacking multipliers — fixing the "200-point game" problem by making defense and talent matter.</p></body></html>

<hr>
<h3>Part 1: Tonight's Session (~30 minutes, 03:50 - 04:18 UTC)</h3>
<p><strong>The problem:</strong> Games were producing absurd scores — 200+ points, 800+ yards. Every layer of the engine was multiplying yards on top of each other: momentum, coaching, scheme, home field, weather — stacking multiplicatively with no ceiling.</p>
<p><strong>What happened in 4 commits, 27 minutes:</strong></p>
<ol>
<li>
<p><strong>Strip all yard-inflating multipliers</strong> (03:50) — Ripped out every stacking bonus. Reduced base yards from wild ranges down to a tight 1.1-1.6 window. This was the "scorched earth" reset — deliberately overcorrecting to establish a sane baseline.</p>
</li>
<li>
<p><strong>Add player-skill dice roll system</strong> (03:54) — Rebuilt yardage from the ground up. Instead of flat multipliers, each play now rolls against the ball carrier's actual attributes (speed, agility, strength, elusiveness). Better players genuinely earn more yards through a skill-weighted random roll rather than arbitrary multipliers.</p>
</li>
<li>
<p><strong>Scoring zone boost + home field advantage</strong> (03:58) — Re-introduced meaningful modifiers, but this time as <em>additive nudges</em> rather than multiplicative explosions. Red zone plays get a small center boost. Home teams get a slight edge. Neither can run away with the score.</p>
</li>
<li>
<p><strong>Tackling, gaussian talent, coaching fixes</strong> (04:17) — The defensive side: defenders now actively reduce yards based on their own tackling/awareness stats. Player talent generation switched from flat random to gaussian (bell curve), so most players cluster around average with rare elite outliers. Fixed the coaching system to actually consume its computed modifiers (motivator was reading the wrong key).</p>
</li>
</ol>
<p><strong>Net effect:</strong> Scores should now land in a realistic range, driven by actual player skill rather than cascading multiplier math. The coaching system's amplifiers (scheme master, motivator, disciplinarian) are now correctly wired into the skill roll instead of floating as dead computed values.</p>
<hr>
<h3>Part 2: The Full Arc (~30 hours)</h3>
<p>This is where it gets wild. Here's the progression, roughly chronological:</p>
<p><strong>Phase 1 — Core Game Mechanics (Feb 19-20 early)</strong></p>
<ul>
<li>Six-down system tuning for kick plays</li>
<li>Drop kick frequency and scoring adjustments</li>
<li>Kick pass stat tracking</li>
<li>Run play mechanics, fumble reduction, aggression settings</li>
<li>Play mix rebalancing (~40% kick pass / 30% run / 25% lateral / 5% territory)</li>
</ul>
<p><strong>Phase 2 — Rich Tactical Systems (Feb 20 mid)</strong></p>
<ul>
<li>Trick plays as a full new PlayType/PlayFamily</li>
<li><strong>Complete defensive overhaul</strong>: 8 schemes with situational AI, matchup matrices, personnel impact</li>
<li>Special teams scheme system with dynamic kickoff field position and punt return mechanics</li>
<li>Compelled efficiency stat and sacrifice drive tracking</li>
</ul>
<p><strong>Phase 3 — Coaching &amp; Dynasty (Feb 20)</strong></p>
<ul>
<li>Full coaching staff system: 6 attributes, classifications, salary pools</li>
<li>Dynasty mode integration for coaching</li>
<li>COACHING_SPEC.md — a full technical specification document</li>
<li>Coaching history tracking</li>
<li>Special teams scheme selection across all game modes</li>
</ul>
<p><strong>Phase 4 — Simulation Fidelity (Feb 20)</strong></p>
<ul>
<li>Running game efficiency improvements</li>
<li>Rushing and all-purpose yard tracking</li>
<li>Player selection logic for simulation/penalties</li>
<li>Injury-aware depth chart with dynamic recovery</li>
<li>Expanded player name pools from NCAA women's sports data</li>
</ul>
<p><strong>Phase 5 — Platform Migration (Feb 20-21)</strong></p>
<ul>
<li><strong>Streamlit to NiceGUI migration</strong> — full frontend rewrite</li>
<li>DraftyQueenz page rewrite for NiceGUI</li>
<li>Fly.io deployment (PRs #28-39, a 12-PR deployment gauntlet):
<ul>
<li>Docker containerization</li>
<li>Memory tuning (256MB -&gt; 512MB)</li>
<li>Uvicorn server swap</li>
<li>Port alignment</li>
<li>GET cache + parallel fetch for performance</li>
<li>CI/CD auto-deploy pipeline</li>
<li>Deadlock resolution</li>
<li>Health check tuning</li>
</ul>
</li>
<li>DraftyQueenz fantasy/betting UX overhaul</li>
<li>Debug Tools and Play Inspector wiring</li>
</ul>
<p><strong>Phase 6 — The Yards Fix (tonight)</strong></p>
<ul>
<li>The scoring/yards rebalance described above</li>
</ul>
<hr>
<h3>By the Numbers</h3>

Metric | Value
-- | --
Calendar time | ~30 hours
Non-merge commits | 64
Pull requests | 39
Python source files | 72
Lines of Python | ~40,000
Team rosters | 187
Game engine alone | 6,550 lines
Major systems built | Coaching, defense schemes, special teams, trick plays, injuries, dynasty, fantasy, deployment
Frontend frameworks | Migrated from Streamlit to NiceGUI
Hosting | Deployed to Fly.io with CI/CD