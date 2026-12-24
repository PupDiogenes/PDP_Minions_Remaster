Pup Diogenes Presents: DESKTOP MINIONS REMASTERED
1.9.1, public beta

Two teams of tanks, one base each, and waves of minions in between. Up to
6 against 6, with friends online, with computer players, or both. It's a
remake of the Flash game Minions 1.5 that needs no Flash and no browser.

START
  Windows  Double-click Desktop-Minions-Remastered-1.9.1-beta.exe.
           Windows may say it doesn't know the publisher: More info, then
           Run anyway.
  Mac      UNTESTED. In Terminal, in the folder with the game:
             xattr -dr com.apple.quarantine .
             chmod +x Desktop-Minions-Remastered-1.9.1-beta-mac-*
             ./Desktop-Minions-Remastered-1.9.1-beta-mac-arm64
           (mac-intel instead of mac-arm64 on an Intel Mac.) It needs
           macOS 12 or newer.
  Linux    UNTESTED. chmod +x the file and run it. 64-bit Intel or AMD,
           Ubuntu 22.04 or something as recent, with OpenGL.

  Quick Play starts a match against computer players right away. Game
  Lobby is where you set one up, or join one on the official server. To
  use another server, put its address in Settings. See
  Playing_online-1.9.1.md.

FOUND A BUG, OR WANT SOMETHING ADDED?
  Click "Report a bug or request a feature", on the main menu or in the Esc
  menu during a match. Say what happened, or what you'd like, and press
  Send. It goes to the server in your Settings. If that can't be reached,
  the game keeps the report and sends it later. Sent with it: your player
  name, the game's version, your system, the window's size, what the game
  was doing, the settings, players and replay of your last match, and what
  the game noted if it crashed. Nothing is sent unless you press Send.

IF THE GAME STOPS BY ITSELF
  It should say why. "Your graphics card stopped responding and was reset"
  means trouble with the graphics card or its driver, and a newer driver
  from the maker of the card or the computer often helps. For anything
  else, start the game again and send a report: it takes the game's own
  note of what went wrong along.
  If you were playing online, start the game again and go to Game Lobby
  with the same name. If your match is still going, you get your tank
  back.

NEW IN 1.9.1
  Setup screen
  - Two new choices in Unit Selection, for every mode:
      Random Respawn    a new random tank every life. Each player has an
                        opposite number on the other team, and both get
                        the same tanks in the same order.
      Pick on Respawn   you choose a tank before every life, and you stay
                        out until you do. There's no pick screen.
  - Elimination works with every unit selection. In Pick, Random, Mirror,
    Draft and All you keep one tank for all your lives.
  - Respawn isn't a game mode any more: it's Random Respawn. Your saved
    setups play the way they did before.
  Tanks
  - Stinger takes up as much ground as Sneaky. It used to be so small that
    it could drive into buildings and through most of another tank.
  - A tank that died just as you ordered it to Blink could turn into a
    wreck that nobody could shoot or move, and that could shoot back.
    That can't happen any more.
  - Random Respawn starts you where you've driven your ghost. (Respawn
    used to take you back to base.)
  - Tanks don't come back partly inside a wall or on top of another tank.
  Online
  - The game goes to the official server unless Settings says otherwise.
    If you've played 1.9.0, your Settings may still say localhost: click
    Default there.
  - Coming back to a match after dropping out could crash your game, or
    put it out of step with everyone else's. Fixed.
  When things go wrong
  - The game says so when the graphics card is reset or it crashes, instead
    of just disappearing, and keeps a note of every kind of crash.
  Server
  - The console can have a password: see Playing_online-1.9.1.md.
  - The server could freeze for everyone when the only players left in a
    match were ones who had dropped out and come back. Fixed.

  Everyone in an online match needs 1.9.1, and so does the server.

NEW IN 1.9.0
  Setup screen
  - Game Mode and Unit Selection are separate lists: any mode with any
    selection. Classic and Classic Fast play at the original's speed,
    experience and respawn times.
  - Experience Progression: Classic (XP for being active in the battle)
    or Skill (XP for kills and teamwork; it was called Modern).
  - Each computer player has its own skill list: Nub, Balanced,
    Defensive, Aggressive, Advanced, Pro.
  - Click any number to type it.
  - New limits: Game Speed 50-500%, Lives 2-8, King of the Hill to
    30-300 points or 1-25 minutes. New defaults: Respawn Wait 40%, 5
    lives, 101 points.
  Computer players
  - Their names say how good they are: Nubo, Balanco, Defenso, Aggresso,
    Advanco, Pro, with other endings when there's more than one.
  Tanks
  - Cutter: twice the damage, and half as much again per level. Its saw
    blade shows and spins, and its gun is gone.
  - Dash: every shot does 25% less damage, during Frenzy too.
  - Shouty: its damage grows more slowly past level 6, and slower still
    past level 10.
  - New tank pictures, redrawn in the style of the early versions.
  Fixes
  - Every click counts, however fast.
  - The picture keeps its shape in any window, with black bars around it.
    A tall window used to show the battlefield under the controls.
  - Smoother on computers without a strong graphics card.

ALSO HERE
  Playing_online-1.9.1.md      connecting, and running your own server
  Bot_Difficulty-1.9.1.txt     what each computer player does
  Skill_Experience-1.9.1.txt   how Skill experience works
  Console_Commands-1.9.1.md    the ~ console

CREDITS
  Original Minions: designed and developed by Grrr and Critters.
  Desktop Minions Remastered: PupDiogenes and Claude.
  The original art and sounds are used with permission.
