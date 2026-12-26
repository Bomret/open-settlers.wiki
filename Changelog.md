# Changelog

What each milestone added, newest last. The milestones are listed on the [Roadmap](https://github.com/Bomret/open-settlers/wiki/Roadmap).

## M0 Analysis access

- The Settlers History Edition is the reference install. Its program `Siedler1.exe` opens directly in the
  analysis tool REA, and its game code is the original game code rebuilt for Windows.
- The repository records recovered rules under `docs/rules/`, each with an address in `Siedler1.exe`.
- Recorded findings: where the game code lies in `Siedler1.exe`; a 50 Hz timer drives a game clock of
  100 units per second at normal speed; the program generates each map from a 48-bit seed.

## Map view

`mise run map` opens a window that draws a generated map. A seed field takes 16 digits from 1 to 8 and a size picker
offers the three sizes. Enter applies a valid seed, an invalid seed shows its reason and keeps the last map, and the arrow
keys or a mouse drag move the view, which wraps at the edges. The map generator reproduces the original's passes for
height, terrain, objects, and resources. The map view needs an install, as the asset check and the asset browser do.

## Game view play runs

A play script runs on the game view as it runs on the map view: start Godot under Movie Maker with `--game-view --play <script>`. Two steps click without screen pixels. `click-tile <column> <row>` clicks a map tile where it shows on screen, and `button <name>` clicks a game-view button by its label. A `dump` in the game view also writes the tick count and the castle's log count, and `expect` checks both. This lets a script reproduce a game situation, such as building a road and a woodcutter's hut, and check what the game did. The README's "Run a play script" lists every step.

## First loop

The game view (`--game-view`) runs a game on the shown map at the original's normal speed. The player draws roads between flags and takes flags, roads, and buildings down. A carrier walks from the castle to each new road and moves goods between flags. A woodcutter walks to a finished hut, cuts a tree, and carries the log home to the castle. The view shows the tick count and the castle's log count. Each rule follows the original program's code, and a rule the program does not confirm is marked inferred or a stand-in in `docs/rules/`.

## Settlers drawn with their bodies

In the game view the carrier and the woodcutter walk as whole figures, with the body in the player's colour. Each figure 1850 + i takes its colour overlay from entry 2500 + i. Its second figure (a head, a tool) moves by the figure's header bytes 0 and 1. A settler draws its figure, then its overlay, then its second figure. The original program's routine `0x406610` confirms all three rules.

## Transport priorities

When several goods wait at one flag for the same road, the good with the highest transport priority goes next. A new game gives each good the original's default rank, and the game reads these ranks from the install's `Siedler1.exe`. Before this, a second log at a woodcutter's flag could stay there for good. A good that gets a road where another good already waits takes that place only when its rank is higher. An install whose program does not hold the ranks where expected is refused with a message. The routines are `0x445570` (the default ranks), `0x43b054` (the carrier's exchange), and `0x46501a` (the direction step); `docs/rules/goods.md` describes the rules.

## Play scripts check what stands on the map

Open Settlers now names the original's bare codes: map object codes, settler jobs and states, and building types get a name wherever the project holds evidence for one, and the raw value always shows beside it. Play scripts use the names. The `list` step writes every thing on the map (map objects in the map view; map objects, settlers, buildings, flags, and road nodes in the game view) to a file, and the `expect-at` and `expect-count` steps check that a node holds a thing, or how many things match a kind or a name. `tools/play-run.sh` takes `--game-view` to run a script on the game view. Developers who write play scripts find the steps in the README's "Run a play script".

## Layouts set up a game by hand

Developers can now draw a map and set up a game in a JSONC file called a layout, then start the game view on it with `--layout <file>`. A layout holds the map's height, terrain, and objects, then a castle, flags, roads, a woodcutter's hut, a woodcutter or a carrier, and goods on flags. The game refuses an entry it cannot place and names the file and the entry. Play scripts gain a `fast-forward` step that runs the game's ticks without drawing until a settler of a job reaches a state or carries a good, so a script reaches a moment in seconds without clicks. `tools/play-run.sh` takes `--game-view` and `--layout <file>`. `layouts/woodcutter.jsonc` and `layouts/carrier.jsonc` are the first layouts. The README's "Run a play script" and the verification guide describe them.

## Thing history

Every settler, building, and flag has a thing ID such as `settler#12.3`: its kind, its slot, and a count of how often that slot was filled, so no ID is handed out twice in a game. The game records an event for each change a rule makes to one of these things. An event holds the tick, the rule that made it, the thing's state after the change, and the cause, which is the player's command or the rule area that acted on its own.

Play scripts use this to follow one thing over time. The steps `name`, `mark`, `expect <alias>.<field>`, `expect-event`, `expect-gone`, and `events` check a thing's fields and events in the game view, and the `list` file shows the IDs and links. Recording never changes the game: the same seed and commands give the same digest. The example is `play/named-woodcutter.play`.

## Fast-forward until

A play script reaches a state many ticks away with `fast-forward until <condition> max <ticks>`, in the game view. The step ticks the game without drawing until the condition holds, then draws once and holds the game until the next `shot`, so that shot shows the tick the step stopped at. The condition is an `expect` on a game field (`ticks`, `logs`, `flag-goods:<column>,<row>`) or an `expect-count` written with `count`. A condition on a game field lists none of the map's things on the ticks it runs. A condition that already holds runs no tick, and a run that misses it within `ticks` ticks fails, naming the step and the tick count. Every `wait` draws every frame, so the play scripts first-loop, two-logs, hut-flag, road-loop, and road-split wait for their logs and carriers with this step.

## Graphics sources

The map view and the game view draw through a graphics source, chosen with `--graphics <history-edition|open-settlers>` (`history-edition` is the default). `history-edition` draws the art of the install. `open-settlers` draws the repository's own content set, `content/open-settlers/`: flat terrain, road strips, crude shapes for objects, buildings, goods, and one figure per job and activity for settlers, from PNG files that hold nothing derived from an install. The rules still come from `Siedler1.exe`, so one seed and one command list give the same game under both sources, which a play script checks with the `digest` line of `dump`. `tools/play-run.sh` takes `--graphics` too. The page Graphics sources describes the set.

## Construction

The game view has four build buttons, Woodcutter, Forester, Stonecutter, and Sawmill. A click puts a building site and its flag on the map. The castle hands out planks and stones, and carriers bring them over the roads to the site. A large site, the sawmill, first waits for a digger who levels its ground. A builder then builds the site from the planks and stones into a working building, and its worker walks to it. The forester plants saplings that grow into trees, the woodcutter fells them, the sawmiller saws the logs into planks, and the stonecutter cuts stone heaps into stones. Taking a site down returns its goods. The bar shows the castle's log, plank, and stone counts. The Open Settlers graphics set draws the new buildings, sites, and settlers. Each rule follows the original program's code, and `docs/rules/` records them.

## Build-site overlay

The game view's Build help button shows what may be put on every node of the player's territory. That is a flag, a mine, a
small building, or a large building. Before the castle stands, it shows the castle sites. The History Edition source draws
the original's markers, entries 367 to 370 of the graphics archive, with no shadow. The Open Settlers content set draws
four images of the repository's own. The overlay follows every change of the game and changes nothing in it.
The rule notes record the original's overlay: which nodes it judges, the marker for each judgment, and its toggle.

## Rule edges

Three rules follow the original program at their edges. A lake's detail moves to a neighboring lake node at every
detail, and the cap of 10 limits only its growth, so the water of a game's lakes changes as in the original. A terrain
triangle whose nodes differ in height by more than four draws the texture the original's unchecked table index
reaches. The asset browser reports a music file whose tempo event is not 3 bytes long as unreadable, with the track
and the length.

## Food buildings

The game view builds six more buildings: a fisher's hut, a farm, a mill, a bakery, a pig farm, and a butcher's shop. Each has a Build button beside the first four. The original has no well, so none is built. Every building gets its worker from the castle, and each worker follows the original program's work cycle.

- The fisher casts at a lake and carries fish home.
- The farmer sows and harvests grain in fields around the farm, and a field blocks a flag, a road, and a building as it does in the original.
- The miller turns grain into flour, and the baker turns flour into bread.
- The pig farmer raises pigs on grain, and the butcher turns a pig into meat.
- The mill and the pig farm both ask for grain. The two start ranks of their requests decide how the castle's grain splits between them.

A new layout file can place each building, and the play run `play/food-chain.play` runs the whole chain to eight breads. The content set (`content/open-settlers/`) holds a stand-in picture of each building, worker, field, and good. The rules are in `docs/rules/` (`food-buildings.md` and the note of each building), and the "Run a play script" section of the README lists the steps.

## Settler supply

A player gains new settlers over time, as in the original. From the castle's placement on, one settler without a job appears in one of the player's storages for each period that passes. Now and then the new settler is a knight, where that storage holds a sword and a shield. The settler rate sets the period: 375 ticks (3000 clock units) at rate 0, 125 ticks (1000 clock units) at rate 40. A road or a building that found no settler without a job takes the next new one.

- The rate is the one the original's free-game screen opens with for the seed. A layout takes the rate of its own seed.
- The launch option `--rate <0..40>` sets the rate of the game view, under the same rules as `--stock`.
- The settler table holds 500, 1000, or 2000 settlers by map size, less one, and the supply makes none beyond it.

## Territory border posts

The map view and the game view draw the territory border: a border post on each edge between two neighbor nodes whose
owners differ and where no road lies, a black and white pole on land and a red post in water, drawn with the roads so
trees, buildings, flags, and settlers cover it. Placing the castle shows its border at once. The History Edition
content draws the original's images, picked by the slope and the ground of the edge; the basic content set draws two
plain stand-ins (`border/pole`, `border/water`). The rule is recovered from the game's program and recorded in
`docs/rules/roads.md`, "How a border is drawn".

## Castle contents in layouts

A layout's castle entry can name what the castle holds. `stock` names the goods by good name, such as `{"scythe": 1}`. The
castle then holds exactly those counts and none of any other good, whatever start stock the seed draws. `settlers` names the
settlers that wait in the castle by job name, such as `{"jobless": 1}`. The castle then holds its castle settler and exactly
those settlers, in the order the file names them, in place of the 20 first settlers. Each key is optional and replaces only its
own part, so every existing layout loads as before. Both keys are engine stand-ins: the original has no such start. A name
that is no good's or no job's, a name given twice, and a bad count fail the load with a problem that names the file and the
castle entry. The same names work on the install and on the basic content set.

The food layout names the scythe, the butcher's knife, and the grain its buildings need, so it loads on the install.
`layouts/castle-contents.jsonc` with `play/castle-contents.play` shows a castle of two carriers and one settler without a job. Of
its two sawmills, the first takes the settler without a job and the second finds no settler. The rules are in `docs/rules/layouts.md`, "The castle's goods" and "The
castle's settlers".

## Road markers

While a road is drawn in the game view, the road markers show what the next step does: the end mark on the end of the
road, and on each of its six neighbors a blocked mark where the step is refused, a way-back mark on the node the road came
from, or a slope mark for the height difference of the step. The markers change with each step and step back, follow the
game's changes around the end, and are gone once the road is built or dropped. A click on a marker is a click on its node.
The History Edition content draws the original's images; the basic content set draws its own images for the three marks
and for each slope from -4 to 4 (`road-marker/...`). The rule is recovered from the game's program and recorded in
`docs/rules/roads.md`, "The road markers".

## Castle under construction

After the player places the castle, the game view draws it growing from the bottom up while its first settler builds it, and
draws it whole from the moment it stands. The growth follows the castle's progress in the game alone, so the view keeps no
timer of its own. The castle shows no ground, base, or scaffold under it, as in the original game: the original draws the
finished castle's image cut to its progress, over the castle's whole shadow. The History Edition content draws the
original's castle; the basic content set grows its own castle image. The rule is recovered from the game's program and
recorded in `docs/rules/construction.md`, "The castle under construction".

## Burning buildings

A building or a building site taken down with the Remove button burns. The game view draws the building with flames over it
until the burn frees its node. The flames flicker: their phase follows the burn's countdown at the game's clock. Drawing
writes nothing into the game. The History Edition content draws the original's flames, read from the game's program; the
basic content set draws plain flames of its own at places of its own choosing. The rule is recovered from the game's
program and recorded in `docs/rules/removal.md`, "The burning draw". The fire's sound is not played yet.

## Work areas

The game view has a Work areas button. While it is on, a translucent yellow tint shows every node that one of your
woodcutter's, stonecutter's, forester's, fisher's, or farm buildings searches, building sites included. While it is on and
one of those build buttons is pressed, a green disc marks each node where the building fits and its worker would find a
target, and a red ring marks each node where he would find none. The button changes nothing in the game. See
[Controls](https://github.com/Bomret/open-settlers/wiki/Controls) for the details.

## Busy roads

A road gets more carriers when goods pile up at one of its flags. When three or more goods at a flag head along the same road, the flag asks the castle for another carrier for that road. It asks until the road holds as many carriers as its length allows. A road of up to three steps holds one carrier. Longer roads hold more. The castle makes the new carrier from one of its settlers without a job.

At a flag with seven or more goods, new goods at that flag do not take its busy roads. A carrier on a road with two or more carriers does not wait at the end of the road. It walks back and forth along the road. After four trips that find nothing to carry, it leaves the road and walks to a storage.

In the recorded games of the original, a worker at a flag with seven or more goods steps out of its building at the same moment as in the engine. The rules come from the original program's routines `0x46414d`, `0x43bc52`, and `0x43aea4`. `docs/rules/carriers.md` describes them.

## Territory

The game view has three more build buttons: Guard hut, Watchtower, and Large castle. A finished military building asks the castle for a knight. The knight walks to the building and occupies it. An occupied building claims the land around it, and the border posts move out to the new edge of the territory. A person can build on the new land. Taking an occupied military building down sends its knights back to the castle and gives up the land that no other building holds. The bar and the play dump show the knights, swords, and shields in the castle. Three play scripts build each military type on the basic content set without an install.

## M8 Mining and metal

The game view has four mine buttons (Granite mine, Coal mine, Iron mine, Gold mine) and four more building buttons (Iron smelter, Gold smelter, Toolmaker, Weaponsmith). A mine goes on mountain ground and needs no digger. The Geologist button sends a geologist to a flag of yours. He puts a sign on the mountain nodes he tests, in the color of what lies in the ground, and the signs fade by themselves. A mine that receives food digs ore, coal, or granite out of the ground and carries it to its flag until the deposit is empty. The two smelters turn coal and ore into iron and gold. The toolmaker makes the tool that a waiting settler needs to take a job, and the weaponsmith makes the swords and shields that equip new knights. A Settings button shows a list of the player's 23 distribution settings with a "-" and a "+" button each. The basic content set draws and runs the whole chain without an install. Each rule follows the original program's code, and `docs/rules/` records them.

## click-tile under a flag

A play script's `click-tile <column> <row>` step clicks the tile it names, or fails the run. A tile whose drawn point lies in the click box of a flag on another tile fails with `tile <column>,<row> is under the flag at <column>,<row>`, because a click there picks the flag. A cropped `shot` of such a tile is still taken.

## Generic converter

A content set can add a converter: a building type whose worker turns one or two input goods from its fill into one output good on its flag. The set states the goods and the stretches of the work as a recipe, and one job, the converter worker, plays every recipe. The original's buildings keep their own jobs. The basic set gains a charcoal burner that turns logs into coal. The game view's build panel gains a button for each added building type, and a play script can press it and name the type.

## Military

A second party's military buildings can be attacked and captured. The Attack button sends a chosen number of knights from your buildings
against an enemy military building. They fight the defenders at its flag, and the last attacker takes a building left without defenders.
A fight shows three figures of the knight. Military buildings ask the castle for gold up to the room of their type and keep it. A player's
morale, which weighs in its knights' attacks, follows the share of the game's gold the player holds. The Settings list gains the military
settings: the attackers, the occupation and the kept minimum of each line, and the castle's defenders. The Controls page describes the buttons.

## Player economies

Every player in a game, 0 to 3, has an economy of its own: a castle and storage, distribution settings, a settler supply, and a settler cap. A command applies for every player by the same rule, and a finished building's worker comes from the player's own castle. A game's players are fixed by its setup. A player with buildings and no castle stays a second party.

- Layouts: the `castle`, `flags`, `roads`, and `buildings` entries take `"player"` (0 to 3, 0 by default), and `castle` takes a list of one castle per player. `layouts/two-players.jsonc` gives two players the same economy on mirrored ground, with the play scripts `play/two-players.play` and `play/basic-two-players.play`.
- Map view: every player's castle is drawn. The panels and clicks stay player 0's.
- A captured military building's flag goes to the capturing player.

## The geologist at his flag

In the game view, a geologist no longer disappears for about a second when he reaches his flag. His search at the flag takes the game view's extra turn every pass, as the castle's settler does, so it lasts at most one pass before he walks out to a node or heads home. He is not drawn during the search. The engine gives the extra turn to every searching geologist. The original gives it only to a geologist in view. A game without the view's extra turns runs as before.

## A second party is not in the game

A second party, a player with buildings and no castle, is not in the game, as in the original. It makes no settlers and
takes no share of the settler table, so a player alone in the game beside a second party has the whole table as its
settler cap. It takes no part in the morale share: in a game of one player and a second party, the player's share is
that of a player alone in the game. A command for a second party changes nothing, and the game's digest leaves out its settings. A second
party's military buildings still hold knights and gold, can be attacked, and can be captured. The rules are in
`docs/rules/new-settlers.md`, `docs/rules/military-gold.md`, and `docs/rules/military-buildings.md`.

## Computer opponent

A layout can make player 1, 2, or 3 a computer player. Its castle entry takes `"computer": {"character": 1 to 11, "intelligence": 0 to 40}`. The computer player plays on its own: it builds an economy, grows its territory, and attacks player 0. It changes the game only through commands, as a person does.

- The character picks how far the player expands, how strong its military level is, and which targets it attacks. The intelligence sets how often it takes a turn.
- A game with a computer player runs 49 phases instead of 33. The game view's dump lists `phases` and a `computer-N` line for each computer player.
- The computer player works on both content sets. On the History Edition it attacks the castle, then the guard hut, and captures the hut. On the basic set it attacks the guard hut, which holds. `layouts/computer-opponent.jsonc` with `play/computer-opponent.play` and `play/basic-computer-opponent.play` show both.
- Not yet ported: the free-site road mode of the road search, and one branch of the attack task that the engine stands in for.
- The rules are in `docs/rules/computer-player.md` and the notes that follow it in `docs/rules/AGENTS.md`.

## Content folder

A run opens its content set through one required flag, `--content <folder>`. A folder that holds `Siedler1.exe` opens as the History Edition install, and a folder that holds the content descriptor `content.json` opens as a content set in the content format, wherever the folder lies. The flags `--content-set`, `--game`, and `--graphics` are gone and exit with code 4, and the engine no longer reads `SIEDLER_DIR`. A folder that is no usable content exits with code 2 and names the reason. `docs/content-format.md` documents the format for modders.

## The attack scan starts again

Where a computer player's attack target holds a building that is no finished military building, such as a building site, the attack task clears that
target and takes the next best target of the same goal. The original has a defect there: its scan reads on into the next goal's list, and can take the
map's first words as a target and clear node (0,0)'s flag and height bytes. The engine does not copy the defect (ADR 0026) and writes no map byte. The
rule and the defect are in `docs/rules/computer-attack.md`, "The target".

## Knights in an added military type

A knight inside a military building takes a post by the building's type, as in the original. The guard hut gives its
own post (state 0x46), and the watchtower gives its own (state 0x47). Every other military type gives the large
castle's post (state 0x48), and a type that a content set adds is one of them. The post sets the limits of the
knight's promotion draws. A knight takes the same post when it enters at the door, when a layout puts it inside, and
when a second party's building is filled at the start. The rule is in `docs/rules/military-buildings.md`, "The
knight's arrival".

## Storehouse

A person can build a storehouse, a second kind of storage beside the castle. Once it stands and its keeper has walked in, it holds goods and settlers as the castle does.

- Goods with no request go to the nearest storage, a building site is served from a storage that holds the goods, a settler whose work ends walks home to a storage, and a new worker or knight comes from one. New settlers spread over the castle and the storehouses.
- A click on your storage opens its panel, which lists the stock and sets a switch for goods and one for settlers to accept, refuse, or empty out.
- The game view's stock bar sums your storages.
- A storehouse that is taken down or burns loses its stock.
- A castle can be attacked. A castle left without defenders burns down, and its owner plays on with its storehouses.
- The computer opponent builds storehouses.
- A content set in the content format states an `attack` for its castle where an attack is to capture it.
- `layouts/storehouse-game.jsonc` with `play/storehouse-game.play` and `play/basic-storehouse-game.play` show a storehouse on both content sets.
- Not yet ported: a storage that hands goods out lays them on its flag at once, with no settler carrying them out, and the engine has no panel for the order in which goods leave.
- The rules are in `docs/rules/storehouse.md`.

## Storage carry-out

The keeper of a castle or a storehouse carries each handed-out good out of the door, lays it on the flag, and walks back in, as in the original.

- A storage holds up to two goods that wait for its keeper. While both places are taken, it hands out nothing more.
- The keeper waits inside while a settler leaves the storage, and at the door while the flag is full.
- A castle under construction and a storehouse without its keeper keep those goods until a keeper can carry them.
- The game view shows the keeper with the good on both content sets. A good reaches its site only after the keeper has carried it out.
- The rules are in `docs/rules/storehouse.md`.
