# Tekken 8 Tournament

A single-page tournament manager for the inter-university Tekken 8 event. No build step and no dependencies: just `index.html`.

## Default format
1. **Stage 1: Campus qualifiers.** Each university with 3 or more players plays a knockout among themselves, and the **last two left standing** qualify. Universities with 1–2 players go straight to the main bracket. Each campus counts as its own university (COMSATS Wah, Attock, Islamabad and Abbottabad are separate).
2. **Stage 2: Main bracket.** At most 2 players per university, split into **Group A** and **Group B**. The two players from the same university are always in opposite groups, so they can only meet in the Grand Final. With 34 entrants, 2 play-in matches bring it down to an even Round of 32.
3. **Grand Final:** Group A winner vs Group B winner.
4. **Match length:** Best of 3, except the Semi-finals and Grand Final, which are Best of 5. Every match card shows its format.

The main bracket's qualifier slots ("Qualifier 1 – CUST") fill in automatically as the campus qualifiers finish.

## Doing it your own way (manual control)
- **+ New stage** creates a knockout bracket or a **group stage** (round robin) from any players you pick. Same-university players are spread apart automatically.
- In a group stage, enter scores (2–0, 2–1, and so on). The standings update live. **Knockout from top N per group** then creates a bracket that fills in when the groups finish.
- **Edit draw** in any stage: tap two slots (or two players in different groups) to swap them.
- **Redraw** gives a stage a new random draw. **Reset results** clears one stage.

## On the day
- **Find a player** shows where a player is: their next match, their opponent and the match format.
- **Withdraw** (in the Participants tab) is for no-shows. The opponent advances by walkover, and no other results change.
- Add or delete participants only before the event, because it redraws the qualifiers and main bracket.

## Sharing
Results are saved in each device's browser. **Share link** packs everything (draws, results, withdrawals, custom stages) into one link. Re-share it after each round, for example in WhatsApp, and anyone who opens it sees exactly the organiser's view.

The first time anyone opens the site, they see the official draw, which comes from `DRAW_SEED` in `index.html`. If you edit the participant list (`RAW`) and redeploy, everyone's saved copy is redrawn automatically.

## Deploy to Vercel
1. Push `index.html` and this README to a GitHub repository (`index.html` at the root).
2. On vercel.com: **Add New → Project →** import the repo. Framework preset: **Other**. Leave the build settings empty.
3. **Deploy.** Every push redeploys automatically.
