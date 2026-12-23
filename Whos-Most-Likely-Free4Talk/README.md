# Who’s Most Likely?

A voting game for 3–15 friends. The 216 questions are in English. Start on Risky for an established group. Choose Playful for a new room or Roast for friends who enjoy a sharper joke.

## Try it on one device

Open `index.html` in a modern browser. Select a heat level, use the shuffle button to preview the writing, and open Game settings for topics, timing and self-votes. Select Choose players. Enter nicknames or use the defaults, then pass the device around. Each player opens their own ballot. Once the last player has voted, turn the screen toward the group and reveal the totals.

The file includes the full game, art, question deck and fonts. There is no build step, external database, payment, account, microphone request or API key. Opening the standalone page on separate devices starts separate local games. Free4Talk supplies the multiplayer connection inside the room.

## Set up a Free4Talk test

1. Extract the ZIP. Create a public GitHub repository. To use the example below, create a folder named `likely` on the main branch. Put the extracted files there, with `index.html` and `icon.png` directly inside `likely`. Upload the contents, not the ZIP itself. Keep the font licenses alongside the files.
2. Enable GitHub Pages in the repository settings. Choose the main branch and its root as the publishing source. Wait for the deployment to finish.
3. Check that `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/likely/` loads the game and the corresponding `likely/icon.png` URL loads the icon. A direct visit opens Pass & play.
4. In your Free4Talk room, add `?app-store-dev=true` to the room URL, or append `&app-store-dev=true` if the URL already has a query. Open **App Store → Add New App**. Follow the developer form. Use your GitHub username, repository name and the app folder `likely` for this example. If a URL is requested, use the published Pages address.
5. Open the app in the room and have your friends open the same app session. Only players who have opened the game count. The host sees a room count, rather than Pass & play. If a tester cannot see the developer app, have them enable developer mode in the same room and follow Free4Talk’s developer prompts.
6. With at least three players, start a five-round test. Verify the same question appears for everyone. Try a pass, a tie, a swapped question and a timed round. Leave the host’s app open. Closing the host session ends the game. Free4Talk does not automatically transfer control.

## Round rules

- The host chooses Playful, Risky or Roast. Each deck has 72 questions across Friends, Crushes, Ego, Bluffing, Online and Judgment.
- Pick 5, 10, 15 or 20 rounds. A single topic allows up to 10 rounds, with extra cards for swaps. No scored question repeats within a game.
- The timer can be off, 15, 30 or 45 seconds. In a room it runs for everyone together. On one device it starts only when the current player opens their ballot.
- A player selects a name and locks their vote, or passes. A timeout counts as a pass. Swapping a question discards all ballots for that question. In Free4Talk the host can close voting early.
- Each vote adds one to that person’s total. Ties share the lead. The recap shows which player or players topped each round. There is no penalty for being picked.
- Keep it friendly. If a joke falls flat, use Pass or ask the host to swap. Nobody has to explain a vote.
- Up to 15 active players can play. Late arrivals watch until the next lobby. A guest who leaves drops out of the pending votes. Returning with the same room ID restores their seat. Scores remain for the current game only.

## Privacy and hosting

The standard interface shows totals without voter names. Free4Talk forwards a guest’s choice to the host’s browser with a sender ID. The game tracks who has responded separately from the counts. It shares only totals after the reveal and never displays a voter-to-choice list. This is casual privacy. A technically skilled host could inspect incoming messages, and small groups can sometimes infer votes. Play with people you trust.

The game uses temporary room IDs and Free4Talk’s official profile frames. It has no analytics and stores no votes, profiles or nicknames on a server. The sound button mutes the game. Minimizing the Free4Talk app silences game sounds automatically.

## Optional store listing

A developer test does not publish a listing. Follow the publishing guide for review. Suggested listing copy follows.

**App name**  
Who's Most Likely?

**App description**  
Vote privately on 216 playful or cheeky questions, reveal the room’s picks and share the spotlight on ties. For 3–15 friends.

**App path for the example above**  
likely

Include your GitHub username, repository and contact email in the submission. Keep the repository public and the Pages address stable. Free4Talk decides whether to approve the listing.

## Reference

- [Developer mode](https://github.com/daoquangphuong/app-store/blob/main/ReadMe.md)
- [Before you start](https://github.com/daoquangphuong/app-store/blob/main/Before-You-Start.md)
- [Integration protocol](https://github.com/daoquangphuong/app-store/blob/main/Integration-Protocol.md)
- [Publishing guide](https://github.com/daoquangphuong/app-store/blob/main/Publish.md)

DM Sans and Lilita One are included under their SIL Open Font Licenses. See the licenses folder.
