# SUS CLUB --- Online Imposter Party

A browser-based, room-code party game for friends. Players join from
their own phones, receive a secret role, give clues, discuss, and vote
to find the imposter.

## Features

-   Create a private room with a six-character room code.
-   Join a room from another phone or computer.
-   Supports 3--12 players.
-   Configure 1--3 imposters.
-   Secret roles are sent individually to each connected player.
-   Choose from word categories:
    -   Full chaos
    -   College life
    -   Memes & Gen-Z
    -   Food
    -   Bollywood
    -   Daily life
    -   Desi things
-   Choose easy, chaotic, hard, or surprise-me word energy.
-   Discussion timer, voting, round results, and a score display.
-   Responsive dark neon interface with animated visual effects.
-   No account or app installation required.

## How to play

### 1. Open the game

Open `sus-club-online.html` in a modern browser, preferably Chrome or
Edge. Each player needs an internet connection.

### 2. Create a room

1.  One player chooses **Create room**.
2.  Enter a player name.
3.  Choose the number of imposters, word category, and word energy.
4.  Select **Create private room**.
5.  Share the six-character room code with everyone else.

The host is Player 1 and must keep the game tab open.

### 3. Join the room

1.  Each other player opens the same HTML game file.
2.  Choose **Join room**.
3.  Enter a player name and the room code.
4.  Select **Join the room**.
5.  Wait for the host to start the round.

### 4. Play a round

1.  The host starts the round.
2.  Each player privately reveals their role on their own device.
3.  Crew members see the secret word. Imposters see **IMPOSTER** and do
    not see the word.
4.  Players discuss and give clues without saying the word directly.
5.  Players submit their votes.
6.  The host finishes voting to reveal the result and scores.
7.  The host can start the next round.

**Tip:** Keep your screen private while revealing your role. Do not show
your word to other players.

## Requirements

-   A modern browser with JavaScript enabled.
-   Internet access on every device.
-   The PeerJS client library is loaded from a public CDN, so the first
    page load requires internet access.
-   The host's browser tab must remain open during the room and game.

## Running locally

No build step is required.

1.  Save `sus-club-online.html` on your device.
2.  Open it in a modern browser.
3.  For multiplayer, share the same game file with the other players and
    use the room code.

For a smoother experience, you can host the HTML file on a static HTTPS
hosting service. Every player should open the same hosted URL.

## Important multiplayer notes

-   This is a lightweight peer-to-peer room implementation using PeerJS.
-   It does not use a dedicated application server or database.
-   The host coordinates the room, round setup, voting results, and
    score display.
-   If the host closes the tab, loses connection, or refreshes the page,
    the room may stop working.
-   Room codes are temporary. Create a new room for a new session.
-   Peer-to-peer connectivity can depend on browser/network
    restrictions. Some networks may block direct connections; a TURN
    relay configuration may be needed for more reliable connections in
    those environments.
-   This version is intended for casual private games, not competitive
    or security-sensitive play. Do not treat role delivery or scores as
    tamper-proof.

## Privacy

-   No account or sign-up is required.
-   Player names and game messages are used for the active room session.
-   The game does not include a persistent user profile or cloud
    leaderboard.
-   PeerJS is loaded from a third-party CDN and its public peer
    infrastructure is used to establish connections.
-   Avoid entering personal or sensitive information as player names.

## Troubleshooting

  -----------------------------------------------------------------------
  Problem                             What to try
  ----------------------------------- -----------------------------------
  PeerJS does not load                Check your internet connection and
                                      reload the page.

  Room code does not work             Check that all six characters are
                                      correct and ask the host to confirm
                                      the room is still open.

  Cannot connect to the host          Make sure the host has not closed
                                      or refreshed the game tab. Try
                                      another network if direct peer
                                      connections are blocked.

  A player disappears                 Ask them to reopen the game and
                                      join the current room again.

  Game looks broken on a phone        Open the file in Chrome or another
                                      up-to-date browser rather than an
                                      in-app preview.
  -----------------------------------------------------------------------

## Customizing the game

The game is a single HTML file. Developers can edit it with a text
editor.

-   **Words and categories:** Find the `WORDS` object in the JavaScript
    section.
-   **Visual styling:** Edit the CSS inside the `<style>` element.
-   **Player limits and room behavior:** Search for the room and
    player-count logic in the JavaScript.
-   **Peer connection setup:** Search for `new Peer(...)` and the PeerJS
    connection handlers.

When editing, keep a backup of the original file and test with at least
three separate browser devices or sessions.

## Project files

``` text
sus-club/
├── sus-club-online.html   # Complete game (HTML, CSS, and JavaScript)
└── README.md              # This guide
```

## Credits and technology

-   HTML, CSS, and vanilla JavaScript
-   [PeerJS](https://peerjs.com/) for browser peer-to-peer connections
-   Google Fonts for the Space Grotesk and DM Mono typefaces

------------------------------------------------------------------------

Have fun, give suspicious clues, and catch the imposter. 👀
