# Pokemon Randomizer: beta

<img align="right" src="beta-qr.png" width="168" alt="QR code that installs the Pokemon Randomizer beta through FBI">

**2.5.0 beta 4** is a test build of the next version. The stable version,
2.4.4, is on the [main page](https://github.com/ZIPender/pkmn-randomizer-3ds).

1. On your 3DS, open **FBI** › **Remote Install** › **Scan QR Code**.
2. Point the camera at this code. It always installs the newest beta, over
   the version you have: your settings and randomized games stay.
3. Start **Pokemon Randomizer** from the HOME Menu. The first screen says
   **Version 2.5.0 beta 4**.

No camera handy? Copy `pokemon-randomizer.cia` from the
[beta release](https://github.com/ZIPender/pkmn-randomizer-3ds/releases/tag/beta-latest)
to the SD card and install it with FBI. Use the CIA rather than the `.3dsx`:
the installed app gets more memory than the Homebrew Launcher one, and only
the installed app can put games on the HOME Menu.

## New in beta 4

- **Fix: Black 2 and White 2 showed "An error has occurred. Please turn off
  the power." as Colress's battle started in the Pokémon World Tournament**
  (Driftveil Tournament, a player's report). *Trainer held items* gave two of
  his Pokémon the same berry, and the tournament, like a battle facility,
  can't build a team that holds an item twice. Tournament teams now never
  hold the same item or the same Pokémon twice. Seen in an emulator with the
  player's own seed and settings code: the error screen with 2.4.4, the
  whole tournament played through with this beta. If your game has
  *Trainer held items* on, make it again with the same seed and settings
  code and keep playing your save: only the tournament teams' items change
  (and some trainers' Pokémon use another of their own abilities).
- **Totem Pokémon follow the level options**
  ([issue #8](https://github.com/ZIPender/pkmn-randomizer-3ds/issues/8)):
  totems and the allies they call take the higher of *Wild Pokémon levels*
  and *Trainer levels*, whether they are randomized or not.
- **A last check before every game is written.** Every Pokémon a battle can
  put in front of you (trainers, totems, legendaries, wild Pokémon, gifts,
  trades) is checked against what the game's battle code accepts: a real
  Pokémon and form, a level from 1 to 100, real moves with none twice, an
  item it can hold, an ability it has, a team of 1 to 6. Anything wrong is
  put back the way the game had it and noted in the log.

## New in beta 3

- **Fix: Ultra Sun crashed at Hau's first battle with Double battles on**
  (a player's report). Your rival's first battle now stays single in every
  game: Hau's first battle in Sun, Moon, Ultra Sun and Ultra Moon, and the
  first battles with your rival and friend in X, Y, Omega Ruby and Alpha
  Sapphire. If you made a 3DS game with Double battles, make it again with
  this beta (same seed and settings code) before that battle.
- **Fix: the settings code on the Seed screen ended in "..."**
  ([issue #7](https://github.com/ZIPender/pkmn-randomizer-3ds/issues/7)).
  The three new settings made it too long for one line: it now shows in full
  on two lines.

## New in beta 2

- **Double battles in Diamond, Pearl, Platinum, HeartGold, SoulSilver,
  Black, White, Black 2 and White 2.** They follow the Game Boy Advance
  rule: a trainer fights you in a single battle while you have only one
  Pokémon able to fight, and in a real double battle once you have two.
  Your rival's first battle stays single. In these games a trainer made
  double speaks its single battle lines. Beta 1 left these games with single
  battles: make yours again with this beta to get double battles.

## New in 2.5.0 (betas 1 to 4)

- **Alternate forms** (General tab, on in every style). A Pokémon the
  randomizer places can come in any of its real forms: Alolan Vulpix,
  Rotom's appliances, Vivillon's patterns, East Sea Shellos... The Pokémon is
  picked first, then its form, so a Pokémon with many forms is no more
  common than one without. With *Similar strength*, only forms close to the
  usual stat total are used. Platinum and HeartGold/SoulSilver: trainers'
  Pokémon; Black/White and Black 2/White 2: wild and trainers' Pokémon; X to
  Ultra Moon: also legendaries, gifts and fossils. The spoiler log names each
  form, for example "Geodude (Alola)".
- **Double battles** (Customize › Trainers, off by default; every game from
  Ruby and Sapphire on). Every trainer battle becomes a double battle. A
  trainer with a single Pokémon gets a second one of the same level, marked
  "added for doubles" in the spoiler log. Partners who fight beside you,
  battle facilities and the games' own two-trainer battles stay as they are,
  and your rival's first battle stays single. From Ruby and Sapphire to
  Black 2 and White 2, a trainer fights you in a single battle while you have
  only one Pokémon able to fight. From X and Y on your one Pokémon faces
  both, and a Bulbasaur stands in your empty spot (in X, Y, Omega Ruby and
  Alpha Sapphire with a "Lv 999" box): a stand-in that never acts, and the
  battle ends when your last Pokémon faints.
- **Special shops** (Customize › Items; *Shuffle* in Standard, *Random* in
  Chaos; [issue #7](https://github.com/ZIPender/pkmn-randomizer-3ds/issues/7)).
  What the special shops sell changes: the second clerk of a Poké Mart,
  department stores, markets. The clerk who sells Poké Balls and Potions
  never changes. *Evolution items for sale* (on) keeps every evolution stone
  and item buyable in some shop. The spoiler log lists every shop.
- **Totem Pokémon** (Sun, Moon, Ultra Sun, Ultra Moon; *Similar strength* in
  Casual and Standard, *Random* in Chaos;
  [issue #8](https://github.com/ZIPender/pkmn-randomizer-3ds/issues/8)).
  Each trial's Totem and the allies it calls become other Pokémon at their
  level (raised by the level options), with the moves those learn by then.
  They keep their aura and held item.
- **Fix: eShop Sun, Moon, Ultra Sun and Ultra Moon without their update.**
  The app read their game code wrongly: no TM, shiny or cheat changes, and
  their HOME Menu copy crashed at start (a black screen and an error on the
  Old 3DS XL of a player). If that happened to you, make the game again with
  this beta.
- A game made with an older version keeps its old content: make it again
  from its page, with the same seed and settings code. With the new options
  on, the same seed gives different trainers, shops and totems than 2.4.4.

## What to test

Tested before this beta, in emulators and on real dumps:

- Every game opens, randomizes and saves with each new option, in every
  style (about 408,000 automated checks on 35 game dumps, plus fault and
  memory tests). The last check above finds nothing to fix on any of the 35
  games, with every style and with every option at its strongest.
- **Trainer battles, for real:** a test bench loads a save in front of a
  trainer, swaps in any trainer of the randomized game as the battle starts,
  and fights it with a strong team, while watching for error screens,
  crashes and freezes. With the Standard style and with every option at its
  strongest (Double battles on):
  - **Game Boy, Game Boy Color, Game Boy Advance:** about 9,000 battles in
    Red, Blue, Yellow, Gold, Silver, Crystal, Ruby, Sapphire, Emerald,
    FireRed and LeafGreen, including double battles, double battles with one
    Pokémon able to fight, and Emerald's battle beside Steven. No crash.
  - **DS:** about 2,600 battles in White 2, Black 2, White and Platinum,
    including battles beside a partner and against two trainers. No crash.
  - **World Tournament:** the Driftveil Tournament played through in White 2.
  - **3DS:** under way (Ultra Sun so far without a crash); results will be
    added here.
- **Double battles on 3DS:** Ultra Sun and X, one Pokémon against two (a
  loss sends you home as usual).
- **Totems:** in Ultra Sun a randomized Totem showed its aura, used its
  ability and called a randomized ally.
- **Special shops:** Red, Emerald, Platinum and Sun showed the shop lists of
  the spoiler log, and an item could be bought; the Poké Ball and Potion
  clerk stayed the same.
- **Alternate forms:** a trainer's Unown in Ultra Sun showed the form the
  spoiler log names.

Not yet seen in a game: Diamond, Pearl, HeartGold, SoulSilver and Black
trainer battles on the test bench, Hau's first battle with Double battles
on, the double battles of Y, Omega Ruby and Alpha Sapphire, the shops of
the DS and 3DS games other than Platinum and Sun, Totems in Sun and Moon
and at raised levels, and forms outside Ultra Sun.
Feedback on those is the most useful. A freeze, a black screen or a
Pokémon that looks wrong in battle is worth a report.

Report what you see on the
[issues page](https://github.com/ZIPender/pkmn-randomizer-3ds/issues), with
**Options › Save a log file** turned on: your console, the game and where it
comes from, the settings code and seed, and the file
`sd:/3ds/pokemon-randomizer/logs/app.log`.

Unofficial fan project, not affiliated with Nintendo, Game Freak, Creatures
or The Pokémon Company. It contains no game data: use games you own.

The app includes curl, Mbed TLS and zlib for its update check: see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
