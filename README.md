# Volleyball Position Rankings

Single-page app (one `index.html`, no build, no dependencies). Open it in a browser, drop in a spreadsheet, and it shows the top N players for each position.

## Input
- **.xlsx**: sheet 1 = player ratings, sheet 2 = position weighting matrix (header row: `Position, Serving, Passing, Defense, Blocking, Setting, Attacking`).
- **.csv**: player ratings only; uses the matrix shown in the app (editable, saved in your browser).

Player sheet needs a `Name` column plus skill columns (`Serving`, `Pass/Set` or `Passing`+`Setting`, `Defense`, `Blocking`, `Attacking`). Other columns are ignored (`Primary`/`Secondary` are shown if present).

## Scoring
`score = Σ(weight × skill) / Σ(weights)` per position, so scores stay on the same scale as the ratings. By default each skill is first rescaled so its highest rating in the data equals 7 (configurable). If the data has a single combined `Pass/Set` column, it feeds both the Passing and Setting weights.

If a list has fewer than the chosen number of primary/secondary/no-preference players for its position (default 1), the next best-rated available players who list it or have no preference are added below the list with their true ranks.

Ties in the scaled score are broken by the raw score (alphabetical only if those tie too).

The card also shows the sheet's overall `Rating` column when present. Normalization uses each skill's 99th percentile (or highest / 95th) as the reference and can cap ratings above it (off by default), so a few outliers (e.g. Attacking) do not squash everyone else; the note beside the setting lists how many players were capped per skill.

Search for a player (or click a name in any list) to open their card in a pop-up (close with Esc, the Close button or by clicking outside): height, raw and scaled skill ratings, plus raw score, scaled score and rank at every position.

If the sheet has a `Height` column (e.g. `6'-3`, `6'3"` or inches), it is shown under each score in the lists (in place of the old bar) and on the card; players without one show a dash.

A cut-off rating (compared against the overall `Rating` column from the sheet, not the position scores) outlines players below it in red with a "Below the line" tag. The "Show players below the line" checkbox (Display, on by default, remembered in this browser) can hide them from the position lists once you no longer want any: the lists refill with the next available players and the minimum-preferred extras skip them too, while true ranks, search and My draft picks are unchanged. It only has an effect when a cut-off is set.

Players whose listed Primary/Secondary position matches a card are highlighted (green = primary, amber = secondary).

A player whose Primary is "No Preference" is treated as willing to play any position: they get a small grey "No pref" tag (hover for the explanation) in every list and the card, no row highlight, and they count as preferred players for the Minimum preferred players logic in all five lists. Untick **Accept no preference as a position** (Lists card) to stop counting them, so the extras only come from players who actually list the position; they still keep their tag. A "No Preference" Secondary just means no second choice and is ignored.

## Drafting
In a player's pop-up, "I drafted them" (a pick of yours) or "Mark as drafted (someone else)" removes them from the top lists (saved in this browser). They keep their true rank, so the lists show the top N of who is still available, with gaps in the rank numbers. Players with a value in the `Teams` column are already on a team: they can't be drafted and are hidden from the lists too.

Players you mark with "I drafted them" are also compiled, in pick order, in a "My draft picks" list under the search bar. Each has a Role dropdown that defaults to the position list you drafted them from (blank if drafted via search) and can be changed.

## Suggest a player
Two buttons next to the search bar recommend your next pick, using who you have drafted (and their Role), who is still available, your roster needs and your below-the-line allowance. **Suggest a player** only considers players for positions they list (primary, secondary, or no preference if that setting is on). **Suggest (ignore preferences)** considers every player at every position. Either shows the top pick with reasons, the next six, and an "I drafted them as ..." button; the suggestion refreshes as you draft.

Settings (Suggestions card): *Below-the-line picks allowed* (needs a cut-off; once used up, everyone below the line is skipped), *Picks before my next turn* (how many players other teams take first), and *Roster needs* per position (collapsed by default; Libero 1, Setter 1, Middle 2, Outside 2, Opposite 1).

How a candidate is valued at a position: 0.8 x scaled position score + 0.2 x overall rating (scaled to the same top) + 0.75 x "regret", the gap between them and the best you would likely still get at that position after the next picks (other teams are assumed to take the highest overall ratings). That is multiplied by 1 if the position still has an open need (0.3 if it is full, i.e. depth), by 1 / 0.93 / 0.88 for primary / secondary / no preference when preferences count, and by 0.9 for a below-the-line pick that the remaining spots do not force. Each result lists its reasons so you can overrule it.

## Column matching
Headers are matched forgivingly: Name / Full Name, Rating, Teams / Team Name, Member IDs / User Id, Primary / Primary Preferred Position, Secondary / Secondary Preferred Position, Height, and skill columns such as Serving, Serve rating, Pass/Set. Lookup columns like `Captain (from Team Name)` are ignored. If every player has a team (a past season's roster), teams are ignored and the status line says so.

## Division tags
Tick **Show scores as divisions** (bottom of the Scoring card) to show each scaled score as a tag with the division and the score at the end, e.g. "Power 4.11": Elite 6+, Advanced 5-6, Power 4-5, Skilled 3-4, Competitive 2-3, Intermediate 1-2, Social under 1. It applies to the position lists, My draft picks, the player card and the suggestion table. The bands assume the 7-point scale; if you normalize to a different scale the score is mapped onto 7 points first.

## Overall card
A sixth list, **Overall**, ranks available players by the sheet's overall `Rating` with no position weighting (shown as-is, never scaled; no preference tags). It follows the same Show top N, below-the-line outline/hide toggle and drafting rules as the position lists, and opening a player from it doesn't set a Role.

## Rank numbers
Typing a number (or `#12`) in the search box finds the player with that overall rank; the dropdown shows each match's rank.

The number at the left of every list row (the five position cards, the Overall card and the "other good options" under Suggest a player) is the player's **overall rank** by the sheet's Rating, since that is the order players are drafted in. The position lists are still ordered by position score; the rank column just shows where each player sits overall. The player card's per-position table keeps its position ranks.

## Disclaimer
This is an independent, unofficial tool. It is not affiliated with, endorsed by, or sponsored by VBA, and its rankings, scores, tags and suggestions are not the opinions or views of VBA.

## Snake draft
This draft is a **snake draft**: the pick order reverses every round, so the number of picks between your turns changes. Enter **Teams** and **My draft slot** (1 = first pick) in the Suggestions settings and the app works out "Picks before my next turn" itself, from how many players have been marked drafted so far (anyone, including your own picks). It shows which pick number you are on, how far away it is, and how many picks follow before your next turn after that. The manual gap box is locked while this is on; set Teams or the slot to 0 to type the gap yourself.

## Teams, "I am" and draft order
- **Who you are**: click your team in Team view, or "This is me" on a player card. You go on your roster (with your team, if the sheet's teams are in use); everyone else is unchanged.
- **Draft order**: Teams defaults to 6; opening a division in Team view (or jumping on one of its teams) sets it to that division's number of teams. When the sheet has team names, set the first-round order with the arrows: that many teams from the top of the list are in the draft (yours is always included), and your slot is where your team sits. Without team names, enter Teams and My draft slot.
- **Divisions** draft separately: only the teams in your division (from your team, or the Division box) are in the draft order. The player pool is not split by division.
- With the order set, the app shows the current pick, round and team on the clock, and records each drafted player to that team. Players should be marked in the order they are picked.
- **Suggestions use the other teams**: with a draft order, each upcoming pick is played out team by team. A team takes the highest-rated player left, leaning (15%) towards a position its roster still needs (using the same roster needs as yours). Those expected picks are treated as gone before your turn, and drive the "waiting would cost you" figure. The reasons list who is likely to go next and how many teams still need that position.
- **Positions you set** in a roster's Role drop-down are remembered when you switch teams.
- **Team view** (above the search box) shows every team, with a drop-down for each division in the sheet. Drag a team card onto another to change the draft order. For a sheet where everyone already has a team, switch between the sheet's rosters and this draft.
- **Draft for a team**: click a team's name in Team view. You become that team's highest-rated player. Suggestions then use that team's roster, and the next player you mark drafted goes to them. After each pick it moves to the next team in the snake order, until you press Back to the clock. The banner names the next team to pick, and **Swap direction** reverses the way the draft is moving from the team you are on.
- **Reset draft** clears all drafted players.

## Next-best explanations
Click any row under "Next best" to see the same reasoning the top suggestion gets, with its own draft button on your turn. Clicking the name still opens the player card.
