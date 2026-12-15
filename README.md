# Christmas party scoreboard

A score tracker for a party with 4 teams (Red, Blue, Green, Yellow) and about 5 games. After each game you enter the points and everyone sees the new totals and each team's place.

It is one file, `index.html`, with no build step or install.

## Two views

- **Host controls:** open `index.html`. Enter scores, rename the scoreboard, teams and games, add game details, set the "now playing" game and an on-screen message, undo, reset, and export or import scores.
- **Big screen:** open `index.html#display` on the TV or projector. It shows only the standings, the current game and its details, the list of games, and each team's place after every game. Double-click it to go full screen. Upcoming game names can stay hidden on the TV (shown as "Mystery game") until each game is playing or scored: set **Game names on screen** in the host's Big screen panel. Press **H** to go back to the host controls.

## Saving and syncing

- Scores are saved in the browser (localStorage). A refresh keeps them.
- If the host controls and the big screen are open **in the same browser on the same computer** (for example two windows, one dragged onto the TV), the screen updates instantly.
- Hosted as a plain web page (such as GitHub Pages), two **different** computers do not sync. Run both windows from one computer, or move scores with Export / Import.
- **Move scores to another device:** in **Export and import scores** (host view), either
  - press **Download score file**, send the `.json` file to the other device and use **Import from file** there, or
  - press **Show score data** (or **Copy score data**), send yourself the text, then on the other device paste it into the box and press **Import pasted data**.
  Importing replaces what's on that device; **Undo** reverses it.

## Run it

Open `index.html` in a browser, or turn on GitHub Pages for this repository (Settings → Pages → deploy from the `main` branch) and open the Pages address.
