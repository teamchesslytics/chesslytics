# Chesslytics — Player Profile Radar Follow-up

**Status:** Owner-confirmed decisions and requested metric, recorded 2026-12-31. This document supplements and supersedes any earlier statement in `player-profiles-leaderboards.md` that the operational definitions of all radar dimensions remain open. It does not finalize calculation formulas.

## Confirmed playing-style radar definitions

The radar chart retains five dimensions: Aggressiveness, Defensive Behavior, Tactical Activity, Positional Play, and Initiative & Activity. Risk Appetite remains removed. The previously confirmed 0–100 scale and neutral descriptive interpretation remain unchanged.

- **Aggressiveness:** combines direct king attacks and concrete threats with general initiative, forcing play, and sustained pressure.
- **Defensive Behavior:** combines early recognition of opponent threats and avoidance of tactical errors with active, effective defense in difficult positions.
- **Tactical Activity:** combines creating and using one's own tactical opportunities with recognizing and exploiting tactical chances already available in the position.
- **Positional Play:** measures how well a player handles piece activity, pawn structure, space control, and king safety.
- **Initiative & Activity:** combines taking the initiative and forcing the opponent to respond with actively developing, coordinating, and improving one's own pieces.

Exact calculation methods, scoring rules, normalization, and aggregation across games remain open for all five dimensions.

## Additional requested profile statistic: average material loss

The owner requested a profile statistic showing how many material points a player loses on average. The following calculation decisions are confirmed:

- **Denominator:** calculate average material loss per **100 own moves**.
- **Direct recaptures:** material regained as part of the same immediate exchange/sequence is included when calculating that sequence's net material loss. The temporal upper bound is **two of the player's own half-moves**. Stockfish must additionally assess whether the recapture is causally connected to the original material loss.
- **Unrelated later blunders:** a later, independent opponent blunder must not retroactively offset an earlier material loss.
- **Material values:** pawn = **1**, knight = **3**, bishop = **3**, rook = **5**, queen = **9**; the king has no fixed material value.
- **Promotion:** after a pawn promotes, count the value of the resulting piece (for example, a promoted queen counts as 9).
- **Connected multi-capture sequences:** multiple material losses and gains belonging to one connected exchange/tactical sequence are evaluated as **one combined event**, using the net material change of the complete sequence rather than treating each capture independently.
- **Material-value example:** a rook is worth 5 material points and a knight 3; exchanging a rook for a knight therefore represents a net material loss of **2 points**, not 5.

The exact event-attribution algorithm remains open, including how to identify causally connected sequences and how to attribute net material change when a sequence contains several captures.

## Visualization

- **Playing style:** displayed as a **radar chart (Netzdiagramm)** across the five confirmed dimensions.
- **Average material loss:** displayed as a **heatmap**. This is separate from the playing-style radar chart.

The exact heatmap axes, time/position buckets, and aggregation granularity remain open. The color scale is now owner-confirmed; see the section below.

## Confirmed material-loss heatmap color scale

The heatmap is displayed on a chessboard. Each square is colored according to the average material-loss value attributed to that square. The playing-style radar chart remains a separate visualization.

### Color stops

| Material-loss value | Color name | HEX | RGB |
|---:|---|---|---|
| 0.0–0.5 | Green — no/negligible loss | `#4CAF50` | `rgb(76, 175, 80)` |
| 1 | Light apricot | `#FFC371` | `rgb(255, 195, 113)` |
| 2 | Soft peach orange | `#FCAB63` | `rgb(252, 171, 99)` |
| 3 | Light mandarin orange | `#F99255` | `rgb(249, 146, 85)` |
| 4 | Warm sun-yellow orange | `#F67A47` | `rgb(246, 122, 71)` |
| 5 | Strong coral orange | `#F26238` | `rgb(242, 98, 56)` |
| 6 | Bright red-orange | `#EF492A` | `rgb(239, 73, 42)` |
| 7 | Intense vermilion | `#EC311C` | `rgb(236, 49, 28)` |
| 8 | Fire red | `#E9180E` | `rgb(233, 24, 14)` |
| 9 | Signal red | `#FF0000` | `rgb(255, 0, 0)` |

The owner supplied exact HEX/RGB values for levels 1–8. Level 9 had no HEX/RGB value in the supplied table; `#FF0000` (pure signal red) is filled in as the proposed endpoint so the scale is complete and visibly distinct from level 8. Green `#4CAF50` is the proposed no-loss color for the specified 0.0–0.5 band.

### Decimal averages and interpolation

- Do not round decimal material-loss averages to whole numbers before coloring a square.
- Use piecewise linear interpolation in sRGB between adjacent color stops, using the exact RGB values above.
- The green stop applies from 0.0 through 0.5 inclusive. Between 0.5 and 1.0, interpolate from green to level 1 apricot.
- Between every pair of integer levels from 1 to 9, interpolate channel-by-channel between their RGB values. Integer values must render as their exact listed colors.
- Clamp values below 0 to 0 and values above 9 to 9 for display.
- Example: 2.4 uses 40% of the RGB transition from level 2 to level 3; 5.7 uses 70% of the transition from level 5 to level 6.

The color scale communicates the material-loss value, not the number of occurrences.

## Confirmed heatmap square attribution and aggregation

- **Capture-square attribution:** attribute each captured piece's material loss to the square where it was captured (the destination square), not its original square. For example, a rook moving from a1 to a2 and being captured on a2 is attributed to a2.
- **Separate loss events:** record every captured piece separately on its own capture square. If a rook is captured on a2 and a bishop on c4 in the same sequence, both squares receive their respective material-loss events.
- **Per-game then cross-game average:** for each square, first sum the material-loss events attributed to that square within each game; then calculate the arithmetic mean across games. A game with no material loss attributed to that square contributes zero to that square's average.
- These visualization rules do not override the connected-exchange rule above: captures and recaptures that belong to one causally connected exchange/tactical sequence are still evaluated using that sequence's net material change.

## Remaining open questions

- Exact event-attribution algorithm for deciding whether a recapture is causally connected to the original material loss.
- Exact calculation, scoring, normalization, and aggregation methods for all five playing-style radar dimensions.

## Related documentation

- Main feature dossier: `AI_TEAM/IDEAS/player-profiles-leaderboards.md`
- Notion: [Player Profiles & Leaderboards](https://app.notion.com/p/446933524b29818ba6a8d3745f18a0b5)

## Update — 31 December 2026: connected recapture rule

The owner selected **Option B** for determining whether a material gain belongs to the same exchange/tactical sequence as an earlier material loss:

- A recapture may count as part of the same connected sequence even when the player captures a **different opposing piece** from the one that originally captured the player's piece.
- This is allowed only when Stockfish identifies a **direct tactical connection** between the original material loss and the later material gain.
- An unrelated later opponent blunder must not retroactively offset an earlier material loss.
- This decision refines the existing causal-connection requirement; it does not change the confirmed temporal upper bound of two of the player's own half-moves, the material values, or the connected-sequence netting rule.
- The exact Stockfish-based test for a direct tactical connection remains to be specified and validated.
