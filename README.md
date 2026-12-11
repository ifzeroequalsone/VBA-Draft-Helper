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

A cut-off rating (compared against the overall `Rating` column from the sheet, not the position scores) outlines players below it in red with a "Below the line" tag. The "Show players below the line" checkbox (Display, on by default, remembered in this browser) can hide them from the position lists once you no longer want any: the lists refill with the next available players and the minimum-preferred extras skip them too, while true ranks, search and the team picks list are unchanged. It only has an effect when a cut-off is set.

Players whose listed Primary/Secondary position matches a card are highlighted (green = primary, amber = secondary).

A player whose Primary is "No Preference" is treated as willing to play any position: they get a small grey "No pref" tag (hover for the explanation) in every list and the card, no row highlight, and they count as preferred players for the Minimum preferred players logic in all five lists. Untick **Accept no preference as a position** (Lists card) to stop counting them, so the extras only come from players who actually list the position; they still keep their tag. A "No Preference" Secondary just means no second choice and is ignored.

## Drafting
In a player's pop-up, "Draft to <team>" gives the player to the selected team and removes them from the top lists (saved in this browser). They keep their true rank, so the lists show the top N of who is still available, with gaps in the rank numbers. Players with a value in the `Teams` column are already on a team: they can't be drafted and are hidden from the lists too.

The **selected team** is the one you clicked in Team view (before that, the team on the clock). Its players are compiled, in pick order, in a picks list under the search bar. Each has a Role dropdown that defaults to the position list they were drafted from (blank if drafted via search) and can be changed. Roster needs, the below-the-line allowance and suggestions are all counted for that team.

## Suggest a player
Two buttons next to the search bar recommend the selected team's next pick, using who it has (and their Role), who is still available, your roster needs and your below-the-line allowance. **Suggest a player** only considers players for positions they list (primary, secondary, or no preference if that setting is on). **Suggest (ignore preferences)** considers every player at every position. Either shows the top pick with reasons, the next six, and a "Draft to <team> as ..." button; the suggestion refreshes as you draft.

Settings: *Cut-off* and *Below-line picks* (right of each division header in Teams) (needs a cut-off; once used up, everyone below the line is skipped) and *Roster needs* per position (Team composition card; Libero 1, Setter 1, Middle 2, Outside 2, Opposite 1).

How a candidate is valued at a position: 0.8 x scaled position score + 0.2 x overall rating (scaled to the same top) + 0.75 x "regret", the gap between them and the best you would likely still get at that position after the next picks (other teams are assumed to take the highest overall ratings). That is multiplied by 1 if the position still has an open need (0.3 if it is full, i.e. depth), by 1 / 0.93 / 0.88 for primary / secondary / no preference when preferences count, and by 0.9 for a below-the-line pick that the remaining spots do not force. Each result lists its reasons so you can overrule it.

## Column matching
Headers are matched forgivingly: Name / Full Name, Rating, Teams / Team Name, Member IDs / User Id, Primary / Primary Preferred Position, Secondary / Secondary Preferred Position, Height, and skill columns such as Serving, Serve rating, Pass/Set. Lookup columns like `Captain (from Team Name)` are ignored. If every player has a team (a past season's roster), teams are ignored and the status line says so.

## Division tags
Tick **Show scores as divisions** (bottom of the Ratings card) to show each scaled score as a tag with the division and the score at the end, e.g. "Power 4.11": Elite 6+, Advanced 5-6, Power 4-5, Skilled 3-4, Competitive 2-3, Intermediate 1-2, Social under 1. It applies to the position lists, the team picks list, the player card and the suggestion table. The bands assume the 7-point scale; if you normalize to a different scale the score is mapped onto 7 points first.

## Overall card
A sixth list, **Overall**, ranks available players by the sheet's overall `Rating` with no position weighting (shown as-is, never scaled; no preference tags). It follows the same Show top N, below-the-line outline/hide toggle and drafting rules as the position lists, and opening a player from it doesn't set a Role.

## Rank numbers
Typing a number (or `#12`) in the search box finds the player with that overall rank; the dropdown shows each match's rank.

The number at the left of every list row (the five position cards, the Overall card and the "other good options" under Suggest a player) is the player's **overall rank** by the sheet's Rating, since that is the order players are drafted in. The position lists are still ordered by position score; the rank column just shows where each player sits overall. The player card's per-position table keeps its position ranks.

## Disclaimer
This is an independent, unofficial tool. It is not affiliated with, endorsed by, or sponsored by VBA, and its rankings, scores, tags and suggestions are not the opinions or views of VBA.

## Divisions, teams and the snake draft
- **Team view** (above the search box) lists every division and its teams. It is built from the sheet, and you can **add, rename and delete** divisions and teams there. A sheet with no teams starts with one division of 6 teams. Edits are remembered in this browser for that sheet.
- **Drag** a team card onto another to change the draft order, or onto another division to move it.
- **Click a team** to select it: the picks list, suggestions and the next pick you mark are for that team, and the selection then moves to the next team in the snake order. The number of teams and the draft slot come from the division, so there is nothing to type in.
- The draft is a **snake draft**: the order reverses every round. The line above the suggestions shows the pick number, who is on the clock and who is next, and each drafted player is recorded to the team on the clock.
- **Drafting for another team**: click it in Team view. The next player you mark drafted goes to them, then it moves to the next team. **Swap direction** reverses the way it is moving.
- **Suggestions use the other teams**: each upcoming pick is played out team by team. A team takes the highest-rated player left, leaning (15%) towards a position its roster still needs. Those expected picks are treated as gone before your turn.
- **Drafting settings** are the cut-off rating and below-the-line allowance (per division, in the Teams headers) and roster needs. The cut-off starts at the 30th-highest rating among undrafted players, rounded to the nearest tenth (set when a sheet is loaded or the draft is reset).
- **Positions you set** in a roster's Role drop-down are remembered when you switch teams.
- **Sub rule**: a sub must be rated in the same tenth of a point as the player, or lower (a 3.48 can be covered by anyone up to 3.49). Suggestions estimate who will be left once your division fills its rosters, list the likely subs in the reasons, and mark a pick down slightly (up to 10%) if fewer than three could cover them.
- **Reset draft** clears all drafted players.
## Next-best explanations
Click any row under "Next best" to see the same reasoning the top suggestion gets, with its own draft button on your turn. Clicking the name still opens the player card.

## Export and import
**Export draft** (top of the page) saves a .json file with the players, divisions and teams, picks, roles and settings. **Import draft** (or dropping that file on the upload box) restores it, on this or another computer. Only the columns the app uses are saved, so phone numbers and other personal columns are left out; names and ratings are included, so share the file accordingly.

## Overall card
The Overall card lists every available player by the sheet's rating. Scroll inside it to load more.

## Flexible players
Roster spots are filled so that as many as possible are covered: a player who lists two positions (or no preference) can move to make room for someone else. A role you pick in the Role drop-down is fixed. Suggestions say who would need to shift, and give a pick a small boost (5%) if it could cover another open spot too.

## Scarcity

Suggestions compare the above-the-line players left at each position with the open spots across the division, and raise scarce positions (up to 10-20%). The rise is bigger the more of the selected team's remaining spots must come from above the line. A below-the-line pick is marked down more when it is the team's last one.

## Cut-off by division

The cut-off rating and the number of below-the-line picks are set at the right of each division's header in Teams. Players under their division's cut-off are marked in red on the team cards.

Once every player above the line has been drafted, suggestions stop considering the line.

## Trade ideas

**Suggest a trade** looks for one-for-one and two-for-two swaps between the selected team and the others in its division. It shows what each side gains, and a rough chance the other team agrees. **Make this trade** moves the players and can be undone. Only drafted players can be traded.

## Draft sheets

A sheet with a *Captain* column starts 6 teams per division, captains placed by overall rating from Elite down; captains left over stay in the pool. Rows ticked in a *Cutoff* column set Elite's cut-off to the lowest ticked rating. Everyone else is available to every division.

A *Photo* column with web links shows each player's picture on their card and in opened suggestions. Airtable's links expire after a few hours, so export a fresh sheet before the draft.

The Overall card runs the full width and shows each player's listed positions, height, and rank and scaled score at every position.

A blank Primary or Secondary position counts as *No Preference*.

Suggestions give a small boost (up to 5%) to players well above the average height of who is left, at Middle Blocker, Opposite and Outside; Setter and Libero ignore height.

*Hide non-preferred positions* (Lists card, on by default) limits each position list to players who list that position. Turn it off to see everyone, with *Minimum preferred players* appearing so lists still include that many who list the position.
