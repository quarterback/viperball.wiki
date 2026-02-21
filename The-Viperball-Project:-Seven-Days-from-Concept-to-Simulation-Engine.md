
**A Development Report on the Collegiate Viperball League Sandbox**
**February 14 - 21, 2026**

## Executive Summary

In seven calendar days, the Viperball Simulation Sandbox went from a blank repository to a fully functional sports simulation platform: 47,000+ lines of Python across 440 files, 187 college teams organized into 16 conferences, a complete game engine with original mechanics, a FastAPI backend serving 45+ API endpoints, a browser-based UI, a fantasy sports mini-game, and a multi-season dynasty mode with coaching staffs, recruiting, injuries, and historical tracking. The project accumulated 344 commits, 23 merged pull requests, and shipped a published web application within its first 48 hours of existence.

This is the story of how it happened.

---

## Part I: The Spark (Day 1 — February 14, 2026)

The project began on the evening of Valentine's Day with a single commit: "Initial commit." What followed over the next few hours was not code, but world-building. The first real work was a rulebook — a comprehensive document defining a sport that didn't exist yet.

Viperball was conceived as women's college football, but not a copy of any existing game. It drew from the NFL, CFL, rugby, Australian rules, and arena football, then synthesized something new:

- **Nine-point touchdowns** instead of six
- **Six downs** to gain 20 yards (not four downs for 10)
- **Drop kicks worth 5 points** — the sport's premium scoring play, treated like the NBA three-pointer
- **Kick passing** — a legitimate offensive weapon where players punt to teammates downfield, with completion rates comparable to NFL passing
- **Lateral chains** — multi-player pitch sequences with genuine fumble risk
- **CFL-style rouge scoring** on unreturned kicks

By midnight on Day 1, the rulebook had already gone through two major revisions (v1.1 and v1.2), and the first pull requests were merged. The sport existed on paper before a single line of simulation code was written.

**Day 1 output:** 6 commits. A complete sport rulebook. The conceptual foundation for everything that followed.

---

## Part II: The Engine Ignites (Day 2 — February 15)

Day 2 was the most explosive day of development. Fifty commits landed. The project went from a rulebook to a working simulation in a single session.

The morning started with the core simulation engine — the Python code that could actually play a game of Viperball. By midday, the scope expanded dramatically:

- A **women's name generation system** was built to populate rosters with authentic player names
- **Team expansion** grew the league from a handful of test teams toward the eventual 187
- A **Tkinter desktop GUI** appeared briefly as the first interface (it would be replaced within hours)
- **Dynasty infrastructure** was laid down — the concept that you could simulate not just one game, but entire seasons, entire careers, entire program histories

Then came the pivotal architectural decision. Rather than continuing with the desktop GUI, the project pivoted to a **web-first architecture**: a FastAPI backend serving a Streamlit frontend. This meant the simulation could run on any device with a browser — phones, tablets, laptops — which was essential for a playtesting tool.

By the end of Day 2, you could:
- Start a game between two teams
- Watch it simulate with play-by-play output
- See box scores and basic statistics
- Run it from a web browser

The project was also **published to the web for the first time** on this day.

**Day 2 output:** 50 commits. Working game engine. Web application deployed. First publication.

---

## Part III: Tuning the Machine (Days 3-4 — February 16-17)

With the engine running, the next phase was making it feel right. Nearly 100 commits across these two days focused on gameplay tuning, new features, and making the simulation produce results that looked like a real sport.

**Scoring and mechanics refinements:**
- AFL-style gridiron hybrid mechanics were integrated
- CFL rouge/pindown scoring (1 point for unreturned kicks) was added
- Fumble recovery scoring and safety mechanics went in
- The kicking game was overhauled — strategic decisions about when to drop kick vs. place kick vs. punt became meaningful

**The analytics revolution:**
- Down conversion tracking (3rd, 4th, 5th, 6th down rates)
- Expected Points Added (EPA) calculations — real sabermetrics applied to a fictional sport
- Play-by-play styling with drive outcome color coding

**Defense got depth:**
- A complete defensive play-calling system with 5 archetypes
- Matchup-dependent outcomes — defense wasn't just a random number generator anymore

**Season and dynasty modes matured:**
- Full season simulation with schedules, standings, and playoffs
- Dynasty mode with multi-season tracking and historical records
- Conference setup and weekly polls
- The 6-down system was formally implemented as a first-class mechanic

**New systems emerged:**
- Viperball sabermetrics — custom analytics designed for the sport's unique characteristics
- Special teams chaos: blocked punts, muffed punts, blocked kicks
- Bowl system modeled after college football

**Day 3-4 output:** ~99 commits. The engine went from "it works" to "it feels like a sport."

---

## Part IV: The League Takes Shape (Day 5 — February 18)

Day 5 was the project's busiest day: 72 commits. This was the day the Collegiate Viperball League became a real institution.

**Team and conference expansion:**
- The league grew to its full complement of **187 teams across 16 conferences**
- Teams were organized with geographic logic — the Big Pacific on the West Coast, the Yankee Fourteen in New England, the Border Conference spanning the Southwest
- Underrepresented schools were deliberately added: HBCUs, women's colleges (Mount Holyoke, Smith, Wellesley), military academies, and small institutions that rarely appear in sports games

**Player identity deepened:**
- 12 player archetypes across Zeroback, Viper, and Flanker positions
- Position-specific stat tracking
- Archetype-aware play selection — a "kicking_zb" Zeroback would actually drop kick more often

**Dynasty mode became serious:**
- Recruiting and transfer portal systems
- Rivalry assignments with in-game performance boosts
- Power Index ranking system (100-point scale) for playoff selection
- Conference champion auto-bids mixed with at-large selections

**The UI grew tabs:**
- Play, League, My Team, and Export tabs
- Sidebar settings with debug tools
- Session management for multiple concurrent simulations

**Day 5 output:** 72 commits. 187 teams. 16 conferences. A real league.

---

## Part V: The Sport Gets Weird — In a Good Way (Day 6 — February 19)

Day 6 brought 71 commits and the features that made Viperball truly its own sport, not just "football with different numbers."

**Kick passing became a real weapon:**
- Completion rates tuned to 55-70% — comparable to NFL passing, not a gimmick
- Distance-based accuracy: 75% on short kicks, down to 22% on bombs
- Yards After Catch (YAC) potential with speed bonuses
- Interceptions only on failed completions — creating risk/reward decisions
- Big-play TD mechanics for 20+ yard completions
- Kick pass stats integrated throughout: box scores, season leaders, exports

**DraftyQueenz was born:**
- A fantasy sports / prediction mini-game embedded within the simulation
- Players bet virtual currency (DQ$) on game outcomes: winner, spread, over/under
- Chaos factor and kick pass prop bets
- Fantasy roster construction with kick-pass-specific scoring
- Donation system that unlocked dynasty mode boosts — creating an in-universe economy

**The injury system went deep:**
- In-game injuries with substitution logic
- Week-to-week recovery with probabilistic variance (~35% early return, ~53% on-time, ~12% setback)
- Injury-aware depth charts that automatically promote healthy players
- UI showing recovery timelines, expected return weeks, and progress notes

**Day 6 output:** 71 commits. Kick passing, fantasy sports, injuries. The sport found its identity.

---

## Part VI: Polish and Power (Day 7 — February 20)

The final full day of development produced 45 commits focused on sophistication and polish.

**The engine got smarter:**
- Offensive style rebalancing: ~40% kick pass / 30% run / 25% lateral / 5% territory
- Trick plays added as a formal play type with full engine integration
- 8 defensive schemes with situational AI and matchup matrices
- Special teams scheme system with dynamic kickoff field position

**Coaching staffs arrived:**
- 6 coaching attributes per staff member
- Salary pool management
- Staff classifications and hiring/firing
- Full dynasty integration with coaching history tracking

**Player names got real:**
- Name pools expanded to 1,451 unique first names and 1,360 surnames
- 1.97 million possible combinations for a league that needs 6,732 roster spots per season
- Names sourced from NCAA women's sports rosters for authenticity

**The NiceGUI migration began:**
- A separate engineer started rebuilding the frontend from Streamlit to NiceGUI
- Motivated by Streamlit's memory limitations at scale
- The first two PRs of the migration merged on this day

**Conference data infrastructure was rebuilt:**
- All 187 team files verified and corrected (24 expansion teams had missing school names)
- Conference assignments sourced directly from team JSON files as the single source of truth
- A shareable conference directory was exported for external use

**Day 7 output:** 45 commits. Coaching, defensive AI, trick plays. Two engineers working in parallel.

---

## By the Numbers

| Metric | Value |
|---|---|
| Calendar days of development | 7 |
| Total commits | 344 |
| Merged pull requests | 23 |
| Lines of Python | 47,342 |
| Project files | 440 |
| Teams in the league | 187 |
| Conferences | 16 |
| Players per roster | 36 |
| Engine source files | 24 |
| Game engine (core file) | 6,676 lines |
| API endpoints | 45+ |
| API server code | 2,876 lines |
| Streamlit UI code | 10,461 lines |
| NiceGUI UI code | 6,356 lines |
| Team data files | 187 JSON files |
| Player name combinations | 1.97 million |
| Player archetypes | 12 |
| Offensive styles | 9 |
| Defensive schemes | 8 |
| Penalty types | 30+ |
| Web publications | 4+ |

---

## The Technical Stack

**Backend:**
- Python 3.11
- FastAPI with session-based state management
- In-memory game object storage keyed by session IDs

**Frontend (original):**
- Streamlit with 4-tab navigation
- Sidebar session management and debug tools

**Frontend (migration in progress):**
- NiceGUI with FastAPI integration
- Single-process architecture (replacing dual-process Streamlit + FastAPI)

**Data:**
- 187 team JSON files with full metadata (school name, mascot, city, state, conference, prestige, ratings)
- Conference directory in JSON and plain text formats
- Name pools in JSON for roster generation

**Simulation engine subsystems:**
- Game engine (play-by-play simulation)
- Season management (scheduling, standings, playoffs)
- Dynasty mode (multi-year progression, recruiting, transfers)
- Coaching system (staff attributes, salaries, history)
- Injury tracker (in-game injuries, weekly recovery, depth chart awareness)
- DraftyQueenz (fantasy/prediction mini-game)
- Awards and analytics (sabermetrics, EPA, power rankings)
- Export system (CSV and JSON output)

---

## What Makes This Unusual

Sports simulation engines typically take months or years to develop. The ones with any cultural footprint — Football Manager, Out of the Park Baseball, NCAA Football — represent decades of accumulated work.

The Viperball Sandbox reached a playable, feature-rich state in seven days. Several factors made this possible:

1. **The rulebook came first.** The sport was fully designed before code was written. This eliminated the most common source of delays: figuring out what you're building while you're building it.

2. **AI-assisted development at scale.** Multiple AI coding agents (Claude and Copilot) worked in parallel across branches, with a human director making architectural decisions and steering gameplay feel. The 23 merged PRs from named branches show this multi-agent workflow in action.

3. **API-first architecture from Day 2.** The decision to separate the simulation engine from the UI — with FastAPI as the single source of truth — meant the engine could be developed and tested independently of any frontend. When the Streamlit UI hit memory limits, the NiceGUI migration could begin without touching the engine.

4. **The sport is genuinely original.** Because Viperball isn't trying to replicate an existing sport, there's no "ground truth" to match against. The simulation doesn't need to reproduce 100 years of NFL statistics. It needs to produce results that feel like a coherent sport — and that's a design problem, not a data problem.

5. **Iterative tuning with real feedback loops.** The developer ran batch simulations (20-game averages) and tuned mechanics against specific targets: 3.5-4.0 drop kicks per team per game, 55-70% kick pass completion, ~25% lateral fumble rate. These weren't arbitrary — they were chosen to create the gameplay feel the designer wanted.

---

## Where It Goes From Here

The Viperball Sandbox is a playtesting and development tool. Its purpose is to validate that the sport of Viperball produces compelling, narratively rich seasons and dynasties. The longer-term vision includes:

- **NiceGUI migration completion** — eliminating Streamlit's memory constraints for long dynasty runs
- **Engine tuning** — kick pass TDs, rushing yards, and other metrics still have gaps between current output and targets
- **Long-form dynasty narratives** — multi-decade simulations that produce conference realignment, coaching dynasties, and program arcs
- **External deployment** — moving from Replit hosting to dedicated infrastructure (Fly.io)

The conference directory, the team files, the name pools, the coaching system — these aren't just simulation features. They're the infrastructure for telling stories about a fictional sport that, after seven days of development, already has a 187-team league, a fantasy game, and coaching staffs with salary pools.

It started with a rulebook on Valentine's Day. A week later, it's a world.
