# Idle Game Dev Simulator — community design guide

A community reference for design sliders, project setup and review reactions. The machine-readable companion is [configuraciones.json](./configuraciones.json). See the [screenshot index](./SCREENSHOTS.md) and [Spanish guide](./README.es.md).

## Design sliders

Each value is a normalized visual position from 0 (far left) to 10 (far right). The four columns follow the in-game order. A value of 5 is the middle. The screenshots supplied the selected positions. Red marks in those screenshots indicated previously unsuccessful positions.

| Genre | Gameplay → Graphics | Story → Missions | Atmosphere → Mechanics | Easy → Hardcore |
|---|---:|---:|---:|---:|
| Action | 4 | 5 | 5 | 6 |
| Adventure | 7 | 3 | 6 | 7 |
| Cinema | 9 | 2 | 2 | 3 |
| Fighting | 3 | 7 | 7 | 7 |
| Horror | 8 | 4 | 5 | 6 |
| Novel | 8 | 2 | 3 | 3 |
| Platformer | 3 | 3 | 4 | 5 |
| Puzzle | 2 | 2 | 3 | 6 |
| Racing | 4 | 7 | 6 | 6 |
| RPG | 8 | 4 | 6 | 7 |
| Sandbox | 7 | 5 | 8 | 5 |
| Shooter | 4 | 7 | 6 | 6 |
| Sports | 5 | 5 | 5 | 5 |
| Strategy | 5 | 4 | 6 | 4 |

These positions are community findings. They have not all been independently verified at 10/10. Studio upgrades, concept affinity and other conditions can affect the result.

## Creating a project

1. In Concept, select the genre, then topic, audience and platform. Look for the strongest positive affinity marks (+ or +++). Check all visible pairings.
2. In Design, set the four sliders for the selected genre. Check the design indicator.
3. In Marketing, select the options appropriate to the available budget. In one mature studio, all six options gave 100/100 hype.
4. In Draft, choose a size whose requirements and summary are green. If any requirement is red, lower Game Size and recheck the price. Give the game a name.
5. Start development. Collect the timed bubbles with green timers to add progress. Open Results when ready, fix bugs if needed, and publish.

## 10/10 combinations

The [combination guide](./COMBOS.md) contains 59 unique concepts. The player reported 58 with 10/10 releases and 90–100% concept affinity. Two releases were previously observed, with one overlap. [Structured data](./combos.json) includes sources and links to the screenshots. Exact percentages are unavailable.

## Observed releases

- RPG / Fantasy / Teenagers / All, AAA, $100, all six marketing options. Review 10/10, 13,609 new fans and zero bugs at release.
- Puzzle / Detective / Adults / All, AAA, $100. Review 10/10.

These are individual runs. The $100 price was the minimum offered for the AAA example and may differ with size or version.

## Review reactions

Like matched clear praise. Tip matched specific improvements. Joke matched playful or absurd comments. Negative matched the general complaint “Needs more dynamics.” Check the actual game feedback when wording is ambiguous.

| In-game comment | Correct reaction shown | Observed fan change |
|---|---|---:|
| It’s great to see such a quality execution. | Like | +183 |
| Improve responsiveness to player actions and controls. | Tip | +178 |
| Events sometimes unfold in the most absurd way =) | Joke | +222 |
| Needs more dynamics. | Negative | -69 |
| Every action can turn into a comic situation =) | Joke | +181 |
| Improve visual feedback on player actions. | Tip | +248 |
| I loved the world and atmosphere. | Like | +246 |
| Add tutorial hints for newcomers. | Tip | -70 |

The eight examples were checked in one session. Six applied reactions were correct and two incurred penalties. For the tutorial-hints comment the applied reaction was uncertain because the list was scrolling. For “Needs more dynamics.” Tip was selected and the game marked Negative as correct. Fan changes depend on the session and streak.

## Evidence and scope

Slider positions were read from player-shared screenshots. Reaction labels and fan changes were observed in the game. The game version shown in the tested browser was 1.2.0.5. Other versions may differ.

General references include the [official Playgama game page](https://playgama.com/game/idle-game-dev-simulator) and a [first-project walkthrough](https://floor2p5.com/idle-game-dev-simulator/). These references do not validate the full slider table.

For automated readers, use the JSON file and its axis order. Report new test results with the game version, exact settings and observed outcome.
