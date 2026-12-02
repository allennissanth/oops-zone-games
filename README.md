OOPS ZONE — ORIGINAL HTML5 MINI-GAME PACK

Included games:
1. neon-snake.html — Snake with keyboard and touch direction controls; saved best score.
2. tic-tac-toe.html — Two-player Tic Tac Toe with score tracking.
3. memory-match.html — Eight-pair memory game.
4. 2048.html — 2048 tile puzzle with keyboard, buttons, swipe and saved best score.
5. neon-breakout.html — Breakout arcade game with keyboard and pointer/touch movement.

HOW TO TEST
Open any .html file in a modern browser. Each game is self-contained and runs locally.

HOW TO PUT ON BLOGGER
Blogger posts are not a reliable place to host full standalone HTML game apps. Host each HTML file on a static host you control (for example GitHub Pages or Netlify), then embed the hosted URL in a Blogger post using HTML view:

<div style="width:100%;aspect-ratio:4/3;min-height:480px;">
  <iframe src="YOUR-HOSTED-GAME-URL"
    title="Neon Snake"
    loading="lazy"
    allow="fullscreen; gamepad"
    allowfullscreen
    style="width:100%;height:100%;border:0;border-radius:16px;">
  </iframe>
</div>

Replace YOUR-HOSTED-GAME-URL with the public URL of your uploaded game. Use a separate Blogger post for each game and add labels such as Games, Arcade, Puzzle, Action.

All five games are original small browser games created for this pack. They do not require external libraries or game-provider embeds.
