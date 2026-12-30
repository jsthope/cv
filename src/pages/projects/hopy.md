---
layout: ../../layouts/MarkdownProjectLayout.astro
title: Hopy
year: 2026
articleClass: hopy-article
---

Hopy is a reinforcement-learning agent for
[Teamfight Tactics](https://teamfighttactics.leagueoflegends.com/), built from recorded matches of the game's
Set 19. It is an offline study. The agent plays in a simulator: it has never played on the game client, and it
is not a live assistant.

Chess, Go and Pokémon have an exact, open engine that an agent can play against itself millions of times.
Teamfight Tactics does not. Here every part of the environment is rebuilt from data: a rules engine whose
constants are measured on real games, a learned model that predicts each fight from the two boards and names
the winner 85% of the time, and opponents that replay what real players did.

Hopy is a 2.2M-parameter transformer. It first learns to imitate human players. It then improves with
[PPO](https://arxiv.org/abs/1707.06347), while a KL term keeps it close to the kind of play the simulator is
able to judge.

In simulated lobbies whose seven other seats replay held-out games of Master, Grandmaster and Challenger
players, Hopy finishes 3.18 on average. An average player of those lobbies finishes 4.50. Hopy comes first
in 26.9% of the lobbies. Against Gold players it finishes 1.73.

These are simulator placements. The simulator has no augment choice and no carousel, the replayed opponents do
not react to the agent, and fights are predicted rather than played. The Master+ lobbies also served to compare
earlier candidates: on a fresh set of lobbies, the earlier generations finished 0.1 to 0.2 place higher. The
section [Limits](#limits) is part of the result.

## Architecture

<figure class="hopy-figure"><a href="/hacking/hopy/architecture.webp"><picture><source media="(max-width: 640px)" srcset="/hacking/hopy/architecture-phone.webp" width="1080" height="3684"><img src="/hacking/hopy/architecture.webp" width="2000" height="936" alt="Diagram of the policy network. Left: the 60 input tokens, 1 for the player, 37 for the board hexes and bench slots, 5 for the shop, 10 for the item bench, 7 for the other players. Centre: a transformer encoder of 4 layers. Right: the 1,821 action scores, read on the player&#x27;s token, on shop tokens, on position tokens and on pairs of tokens, then masked to the legal actions."></picture></a></figure>

The policy is a non-causal transformer with pre-norm layers: 4 layers, width 192, 4 attention heads, 2.2M
parameters. It reads a seat as a set of 60 tokens:

- 1 for the player: gold, health, level and XP, round, win or loss streak, players alive, what the seat has
  already done this turn, and the champions counted per trait
- 37 for the positions, 28 board hexes and 9 bench slots: the champion, its star level, its items (three at
  most), and how many copies the player owns
- 5 for the shop slots: the champion, and its cost against the gold in hand
- 10 for the item bench
- 7 for the other players: health, level, alive or not

What a player counts at a glance is computed and handed to the network instead of being left to learn: copies
owned of each champion, champions per trait, whether a shop slot is affordable.

A decision is one atomic action among 1,821: end the turn, reroll the shop, buy XP, buy one of 5 shop slots,
sell one of 37 positions, move or swap between two positions (37 × 37), put one of 10 items on a position
(10 × 37), or take the items off a position. A turn is a sequence of such actions, closed by "end the turn".
Each score is read where its action happens: on the player's token for the first three, on a shop token for a
purchase, on a position token for a sale, and as a product between two tokens for a move or an item. Illegal
actions are masked exactly.

One more input is the rank of the player to imitate, from Iron to Challenger. After imitation the network
plays like a Gold player or like a Diamond player on request. Reinforcement learning leaves that input on
Diamond.

## Training

Training has three parts: imitation, a reward, then reinforcement learning by generations.

**Imitation.** The logs give the state of each player at the end of every round, with the shops the player
saw and what was bought in them. They do not give the clicks. So each real round is replayed in the simulator
to find a sequence of legal actions that leads from one recorded state to the next. The round is kept only if
the simulator ends on the recorded champions, level, XP and board. This gives 14.9 million decisions from
57,903 matches, with 96% of the rounds kept. On the 2,756 most recent matches, held out, the clone's first
choice is the player's action 67.3% of the time, and that action is among its first three choices 85.8% of
the time.

Imitation is not enough. Seated in lobbies of replayed Platinum to Diamond players, the clone finishes 6.55
on average, where a player as strong as the lobby would finish 4.44.

**Reward.** A small perceptron reads 76 numbers at the end of each round and gives the distribution of the
player's final placement. The expected points under that distribution, from +1 for first place to −1 for
eighth, serve as a potential. The reward of a round is the change of the potential, and the round where the
seat is knocked out pays the points of its real placement:

<div class="hopy-math"><math display="block" class="tml-display" style="display:block math;"><mtable displaystyle="true" class="tml-jot"><mtr><mtd class="tml-right" style="padding-left:0em;padding-right:0em;"><msub><mi>r</mi><mi>t</mi></msub></mtd><mtd class="tml-left" style="padding-left:0em;padding-right:0em;"><mrow><mo>=</mo><mrow><mi mathvariant="normal">Φ</mi><mspace></mspace></mrow><mrow><mo fence="true" form="prefix" stretchy="false">(</mo><msub><mi>s</mi><mrow><mi>t</mi><mo>+</mo><mn>1</mn></mrow></msub><mo fence="true" form="postfix" stretchy="false">)</mo></mrow><mo>−</mo><mrow><mi mathvariant="normal">Φ</mi><mspace></mspace></mrow><mrow><mo fence="true" form="prefix" stretchy="false">(</mo><msub><mi>s</mi><mi>t</mi></msub><mo fence="true" form="postfix" stretchy="false">)</mo></mrow></mrow></mtd></mtr><mtr><mtd class="tml-right" style="padding-left:0em;padding-right:0em;"><mrow><mrow><mi mathvariant="normal">Φ</mi><mspace></mspace></mrow><mrow><mo fence="true" form="prefix" stretchy="false">(</mo><mi>s</mi><mo fence="true" form="postfix" stretchy="false">)</mo></mrow></mrow></mtd><mtd class="tml-left" style="padding-left:0em;padding-right:0em;"><mrow><mo>=</mo><mrow><munderover><mo movablelimits="false">∑</mo><mrow><mi>k</mi><mo>=</mo><mn>1</mn></mrow><mn>8</mn></munderover></mrow><mi>P</mi><mrow><mo fence="true" form="prefix" stretchy="false">(</mo><mtext>place</mtext><mo>=</mo><mi>k</mi><mo lspace="0.22em" rspace="0.22em" stretchy="false">|</mo><mi>s</mi><mo fence="true" form="postfix" stretchy="false">)</mo></mrow><mspace width="0.1667em"></mspace><mfrac><mrow><mn>4.5</mn><mo>−</mo><mi>k</mi></mrow><mn>3.5</mn></mfrac></mrow></mtd></mtr></mtable></math></div>

The rewards of a game add up to its final points: the potential changes when the agent is paid, not what it
is paid for.

**Reinforcement learning.** The agent plays one seat of lobbies whose 7 other seats replay real players. The
algorithm is PPO with [generalized advantage estimation](https://arxiv.org/abs/1506.02438) and no discount:
the decay λ = 0.95 applies from one round to the next, never between two actions of the same round. The
critic is a separate copy of the network with a value head. It trains alone at first, until its explained
variance stops rising. The policy's learning rate then rises from zero over 20 updates.

There is no entropy bonus. In its place stands an anchor: the KL divergence from the agent to a frozen
reference policy, over the legal actions. It splits exactly into two parts, and each part has its own target
and a coefficient that adapts to hold it:

<div class="hopy-math"><math display="block" class="tml-display" style="display:block math;"><mtable displaystyle="true" class="tml-jot"><mtr><mtd class="tml-right" style="padding-left:0em;padding-right:0em;"><mrow><mi class="mathcal">ℒ</mi><mo>=</mo><msub><mi class="mathcal">ℒ</mi><mtext>PPO</mtext></msub></mrow></mtd><mtd class="tml-left" style="padding-left:0em;padding-right:0em;"><mrow><mrow></mrow><mo>+</mo><msub><mi>β</mi><mi>e</mi></msub><mspace width="0.1667em"></mspace><mrow><mo fence="true" form="prefix" symmetric="true" minsize="1.2em" maxsize="1.2em">(</mo><msub><mpadded lspace="0"><mi>KL</mi></mpadded><mtext>group</mtext></msub><mo>+</mo><msub><mi>P</mi><mtext>econ</mtext></msub><mspace width="0.1667em"></mspace><msub><mpadded lspace="0"><mi>KL</mi></mpadded><mtext>econ</mtext></msub><mo fence="true" form="postfix" symmetric="true" minsize="1.2em" maxsize="1.2em">)</mo></mrow></mrow></mtd></mtr><mtr><mtd class="tml-right" style="padding-left:0em;padding-right:0em;"><mrow></mrow></mtd><mtd class="tml-left" style="padding-left:0em;padding-right:0em;"><mrow><mrow></mrow><mo>+</mo><msub><mi>β</mi><mi>b</mi></msub><mspace width="0.1667em"></mspace><msub><mi>P</mi><mtext>board</mtext></msub><mspace width="0.1667em"></mspace><msub><mpadded lspace="0"><mi>KL</mi></mpadded><mtext>board</mtext></msub></mrow></mtd></mtr></mtable></math></div>

The economy part covers ending the turn, rerolling, buying XP, buying and selling. The board part covers
moves and items. The agent may drift far from the reference in how it spends its gold (target 0.2 nat), less
in what its boards look like (0.08), and least in the hex a moved champion lands on (0.005, a third part
split off the board part in later runs). The reason is the combat model: it can only be trusted on boards
that look like the ones real players field.

Four things made the agent stronger, in the order they were found:

- **A looser board anchor and a lower temperature.** The first agents were held within 0.005 nat of the clone
  on the board. A target of 0.08 gained 0.3 place on the validation panel. Sampling actions at a temperature
  of 0.6 instead of 1 gained another 0.2 to 0.3 place, on any checkpoint: a policy anchored on a clone keeps
  the spread of the players it imitates, and its likeliest actions play better than its draws.
- **Averaging runs.** The mean of the weights of several PPO runs is about 0.4 place better than each of
  them, from three or four runs on. The runs of a generation start from the same weights and are anchored on
  the same policy, the setting where [averaging weights](https://arxiv.org/abs/2203.05482) works. Every agent
  on this page is such a mean, taken over the checkpoints of updates 120 to 220 of each run.
- **Generations.** A run anchored on the clone stops improving after about 120 updates. A new generation that
  starts from the previous mean, and is anchored on it, resumes the progress: the second generation gained
  0.44 place over the first.
- **More games per update.** With 1,024 games played at once instead of 256 (about 133,000 decisions per
  update) and the same number of gradient steps, the third generation gained 0.3 to 0.4 place over the second,
  depending on the judge. The same generation at 256 games gained 0.02. The noise of PPO's gradient was the
  limit.

Hopy is the eleventh generation: the mean of two runs of 220 updates at 2,048 games per update, under four
hours each on a rented RTX 5070 Ti, with 63 million decisions and 195,000 games per run. The earlier
generations took one to seven hours per run on cards of the same class, except generation 5, which ran for 25
hours per run on free Kaggle T4 GPUs.

The later generations changed the recipe. In generation 6, three of the seven other seats were played by
frozen policies, a clone and two earlier agents, instead of recordings. In generation 7 the seven seats are
recordings again, each update plays twice as many games, and each fight is settled by a network drawn either
from the usual ensemble or from two control networks, so that the agent cannot fit a single set of judges.
Generations 8 to 11 are shorter: each update makes one pass over its decisions instead of three, with a
learning rate three times higher, and a generation is the mean of two runs, for $1.3 to $1.4. In generations
10 and 11, the fights are settled by new combat networks, trained on games played after a balance patch: the
section on fights tells why.

## Game Engine

<figure class="hopy-figure"><a href="/hacking/hopy/pipeline.webp"><picture><source media="(max-width: 640px)" srcset="/hacking/hopy/pipeline-phone.webp" width="1080" height="3048"><img src="/hacking/hopy/pipeline.webp" width="2000" height="1092" alt="Diagram of the pipeline. Recorded matches feed five parts: the rules engine, the combat model and the replayed opponents, which together form the simulator; the human clone; and the placement predictor. PPO trains the agent in the simulator, starting from the clone and paid by the placement predictor. The mean of several runs becomes the start and the anchor of the next generation. Panels of held-out replays score each agent under a held-out judge."></picture></a></figure>

**Rules.** The engine handles the shop, gold, XP, the bench, the board, items, champion unlocks, pairings and
eliminations. Its constants are measured on 20,000 real games: income, shop odds per level (on 4.5 million
shop slots), sale values, pairing rules, loot, starting states. Replaying 71,405 real rounds in the engine
reproduces 49.4% of the ordinary rounds exactly: the champions in 84.6% of them, level and XP in 92.1%, gold
in 55.8%. The misses are income that the logs do not explain and champions that the game gave for free. The
engine renders both with a loot table drawn from real games. It plays 1.8 games per second on 6 CPU cores.

**Fights.** A fight is not simulated. Its outcome is drawn from a learned model: a transformer of 3.3M
parameters reads both boards, each unit with its star level, its items and its hex, and returns a
distribution over the signed damage to the player, that is, who wins and how much health the loser loses.
The simulator draws one value and takes it from the loser's health. The model is an ensemble of 4 networks,
trained on 622,000 fights whose two boards are known exactly and on 10.5 million fights whose opposing board
is a partial snapshot. Two control networks, each trained on half of the games, serve to check it.

On 38,971 fights from later games, the model names the winner 85.0% of the time, with a mean error of 0.9 HP
on the damage. It is calibrated: when it says 75%, the player wins 75% of the time. For comparison, the win
prediction that comes with the logs is right on 75.4% of the same fights.

**The agent found a hole in it.** The first combat model overrated boards of two or three champions. In the
logs, the opposing board is a snapshot taken during the fight, so a small board late in the game only ever
appeared as an incomplete snapshot of a board that had won. The first PPO agent learned to sell its
champions, and went from 6.5 to 3.2 on the panel. The control models, trained on the same kind of data,
agreed with 2.6. Only the report of its behaviour and the probes of its boards showed that the result was
false. The next combat model was trained with one more rule: in 10% of the fights whose loser is known
exactly, the loser loses champions drawn at random, because taking champions off a board that lost cannot
make it win. Under that model the same agent finishes 6.8, behind the clone, and no later agent took that
path.

**A balance patch aged the judges.** The game was rebalanced on December 16 (patch 19.2), and the combat
networks used in training had learned from games of December 2 to 10. A third ensemble, trained on games of
December 14 to 21 and kept out of all training, showed the drift. Four short generations were trained from
generation 7 with the old networks as judges. Over the four, those judges saw 0.34 place of progress on the
Master+ panel, and the third ensemble 0.06 ± 0.08. On 3,419 real fights played after the patch, the old
networks misjudge 17 champions out of 50 by more than two standard errors, and the third ensemble 3. Overall
accuracy hides it: on those fights, all from stage 4 on, the old and the new networks name the winner about
as often, 80% of the time.

Two new ensembles of 4 networks were then trained on 3.6 million fights each, from games of December 19
to 23. They share no game with each other or with the third ensemble, which stays out of training and
scores the results below. Generations 10 and 11 start again from the second of the four short generations,
generation 9, and train against the new ensembles.

**Opponents.** The library holds 121,528 recorded games of single players, round by round. A replayed seat
decides nothing: at each round its board is the one its player fielded, and only its health is simulated. A
lobby draws 7 recordings of neighbouring ranks whose final placements are all different. A seat that outlives
its recording goes on with the boards of a real player who survived longer. Before that rule, such seats kept
their last board, and that flattered the agent by a quarter of a place.

## Evaluation

Every number on this page comes from a panel: 1,024 fixed lobbies of 7 replayed players, with the candidate in
the free seat. The placement left free in each lobby says what a player as strong as the lobby would score:
between 4.4 and 4.65 on average, depending on the panel. The standard error of a panel is about 0.06 place.

Four rules kept the numbers honest:

- **The criterion is written before the result.** Each experiment had its threshold written down before it
  ran.
- **Panels are held out.** No panel game was used to train the combat models, the clone or the agent.
- **Two Master+ panels.** The validation panel has compared candidates all along, so it flatters what it
  helped to choose. The final panel was played once, by generations 2 to 5. Hopy is generation 11, trained
  after that, and has been played on the validation panel only. Its number awaits a new final panel, built
  from more recent games.
- **A held-out judge.** In training, fights are settled by combat networks, and an agent can learn their
  flaws. Unless said otherwise, the placements on this page are scored by an ensemble that no agent trained
  against, learned from other games. Each agent is also scored under the networks it trained against: a gap
  between the two readings is the sign of an agent that exploits its judges. On the same held-out fights,
  the held-out judge names the winner 85.4% of the time and the training ensembles 84.7% to 85.3%.

Each retained agent also goes through behaviour probes: illegal actions (none so far), boards weaker than
the weakest 5% of real boards at the same round, formations that real players almost never use, gold left
idle, mass selling.

## Results

**By rank.** Hopy plays one seat in lobbies of 7 real players of a single rank, 1,024 lobbies per rank,
under the held-out judge.

<figure class="hopy-figure"><a href="/hacking/hopy/ranks.webp"><picture><source media="(max-width: 640px)" srcset="/hacking/hopy/ranks-phone.webp" width="1080" height="1872"><img src="/hacking/hopy/ranks.webp" width="2000" height="748" alt="Two charts by rank of the lobby, Gold to Master+. Left: mean placement of Hopy, from 1.73 against Gold to 3.18 against Master+, beside the average player of the lobby, between 4.43 and 4.65. Right: share of first places, from 60.4% against Gold to 26.9% against Master+, against 12.5% for an average player."></picture></a></figure>

| | Gold | Platinum | Emerald | Diamond | Master+ |
|---|---|---|---|---|---|
| Mean placement | 1.73 | 2.05 | 2.58 | 2.98 | 3.18 |
| *Average player of the lobby* | *4.43* | *4.52* | *4.47* | *4.65* | *4.50* |
| First place | 60.4% | 50.2% | 38.8% | 30.9% | 26.9% |
| Top 4 | 95.9% | 91.3% | 83.9% | 78.1% | 73.0% |

An average player comes first in 12.5% of games and finishes in the top 4 in 50%. The standard error is 0.04
to 0.06 place per cell, and about 1.5 points for first places. Each rank up costs it 0.2 to 0.5 place. A
lobby of a single rank is stricter than the real ladder, where matchmaking mixes neighbouring ranks. The Gold
to Diamond lobbies replay games of December 11, before the patch. The Master+ column is the validation
panel, whose games date from December 14 to 17.

**Against Master+ players, by generation.** Two panels of Master, Grandmaster and Challenger games measure the
generations. The validation panel has compared candidates since generation 2. The final panel, made of games
played from December 18 to 20, later than anything those generations trained on, was played once, by
generations 2 to 5.

<figure class="hopy-figure"><a href="/hacking/hopy/generations.webp"><picture><source media="(max-width: 640px)" srcset="/hacking/hopy/generations-phone.webp" width="1080" height="1656"><img src="/hacking/hopy/generations.webp" width="2000" height="980" alt="Line chart of the mean placement of generations 2 to 11 against Master+ lobbies, under the held-out judge. On the validation panel the placement falls from 4.42 for generation 2 to 3.18 for generation 11, Hopy; generations 10 and 11 trained with combat judges learned after the balance patch. On the final panel, played once by generations 2 to 5, it falls from 4.60 to 3.94. Dashed lines mark the average player of the lobby: 4.50 on the validation panel, 4.59 on the final panel."></picture></a></figure>

| Generation | Runs in the mean | Games per update | Combat judges in training | Validation panel | Final panel |
|---|---|---|---|---|---|
| 1 | 7 | 256 | before the patch | | |
| 2 | 7 | 256 | before the patch | 4.42 | 4.60 |
| 3 | 7 | 1,024 | before the patch | 4.05 | 4.15 |
| 4 | 4 | 1,024 | before the patch | 3.94 | 4.11 |
| 5 | 2 | 2,048 | before the patch | 3.73 | 3.94 |
| 6 | 4 | 1,024 | before the patch | 3.65 | |
| 7 | 3 | 2,048 | before the patch | 3.47 | |
| 8 | 2 | 2,048 | before the patch | | |
| 9 | 2 | 2,048 | before the patch | 3.40 | |
| 10 | 2 | 2,048 | after the patch | 3.35 | |
| **11, Hopy** | 2 | 2,048 | after the patch | **3.18** | |
| *Average player of the lobby* | | | | *4.50* | *4.59* |

Each generation starts from the mean of the one before and is anchored on it; generation 1 starts from the
human clone. The placements are those of the held-out judge, ± 0.06. Generation 1 predates that judge: under
its training judges it finished 5.01 on the validation panel, where generation 2 finished 4.57. Generation 8
was not scored.

On the same lobbies of the validation panel, generation 11 finishes 0.21 ± 0.08 place ahead of generation 9
and 0.29 ± 0.08 ahead of generation 7. Over the five panels of the table by rank, 5,120 lobbies in all, it
finishes 0.11 ± 0.03 ahead of generation 9, 0.20 ± 0.03 ahead of generation 7 and 0.41 ± 0.03 ahead of
generation 5, and it comes first 8.9 ± 0.8 points more often than generation 5.

The judges it trained under agree with the held-out judge: under them, generation 11 gains 0.25 ± 0.08 place
over generation 9 on the validation panel. The judges from before the patch see no gain: 0.01 ± 0.08. The
progress of generations 10 and 11 belongs to the game as it is played after the patch.

What a fresh panel would say of generation 11 is not known. The four generations played on both panels
finished 0.10 to 0.21 place higher on the final one, whose lobbies are a little stronger: an average player
finishes 4.59 there, against 4.50. For scale, in real Master+ games of the same period, Challenger players
finish 4.21 on average, Grandmasters 4.41 and Masters 4.47.

**How it plays.** Hopy wins early. Against Master+ players, its boards win 77% of their fights at stages 2
and 3 and 58% at stage 4. They are worth as much gold as the real boards they face, or more: 23 against 20 at
stage 3, 47 against 46 at stage 4. From stage 5 on it loses more fights than it wins: it wins 44% at stage 5
and 46% at stage 6. Its boards are then worth a little less than the opposing ones, 73 gold against 74 at
stage 5, and hold far fewer three-star champions: 0.2 per board against 1.2. Its late game is its weak side.

It plays one composition most of the time. The same trait, Choreographer, leads 59% of its final boards,
around six champions that each stand on 71% to 89% of them: K'Sante, Leona, Alune, Garen, Malzahar and Ahri.
Two of its final boards share 45% of their champions, against 11% for two real Master+ boards. Three
ensembles of judges, trained on different games played after the patch, agree that this board is strong, so
it is not the flaw of one judge. A bias common to the three, on a board that few real players field, remains
possible.

It also lines its champions up at the back: at stage 5, 13% of them stand in the front row, against 37% for
real players. The clone puts 34% in front, so the habit comes from reinforcement learning. It looked like a
possible exploit of the judges, so it was checked on 34,620 held-out real fights with the judges of the
time: they do not overrate real boards lined up that way. Whether the habit would pay in the real game is not
known.

## Limits

- **It is not the game.** There is no augment choice: the average effect of augments on gold, items and
  champions sits in the loot table, and their effect in fights is invisible, because the logs do not record
  them. There is no carousel. Economy traits are averages, not mechanics.
- **Opponents do not react.** They replay. They take their champions out of the shared pool, and that is
  all: they do not scout the agent, reposition against it or change plans because of it. Nobody contests the
  composition it plays most of the time.
- **Fights are predicted.** The combat judges name the winner of 85% of fights, and the first ensemble about
  86% of the 573 Master+ fights whose two boards are known exactly. Late fights are closer and harder to
  call: on Master+ fights from stage 5 on, with the opposing board seen as a snapshot, it was right 74.5% of
  the time. Its probabilities stayed right on average at every stage. The judges have not learned fine
  positioning: they only penalise unusual formations.
- **An agent can learn to please its judges.** Generation 5 had about 1.4 points of late-game win probability
  that only its training judges granted it, and the short generations trained under the old judges gained far
  more under them than under the held-out one. For generations 10 and 11 the two readings agree: on the
  validation panel, the gain seen by their training judges and the gain seen by the held-out judge differ by
  0.03 ± 0.11 place. But the held-out judge comes from the same recipe and the same patch as those training
  judges: it would not catch a flaw that all three share.
- **One set, one moment.** Every learned part comes from Set 19 games of December 2026. One balance patch
  made the first combat judges stale, and the next one will do the same to the current ones.

## Parting Thoughts

The agent matters less than the method. A game without an open engine can still be approached with
reinforcement learning when it leaves good logs: learn the judge from recorded fights, clone the humans, let
PPO improve the clone while anchored on it, and score everything against replays of real players, under
judges the agent never trained with. The price is that every result depends on the learned parts, and most
of the work went into checking them. The hole in the first combat model was not found by a score, which
looked like a success. It was found by reading what the agent did. The stale judges were found by a judge that
had been kept out of training.

The budget was small. The whole project, failed experiments included, cost about $44 of rented GPU
time, plus free Kaggle sessions. The panels were all scored on one 6-core machine. From the first commit to
the eleventh generation, the project took twelve days.

Hopy has never played on the game client, and nothing in the project can make it do so: there is no
bot and no overlay, and automated play is against the game's terms of service. Its use is offline study, the
way a chess engine is used to review games. The code and the weights are not public at this point.

The format of this page is inspired by the [Jaxcalibur write-up](https://jaxcalibur.github.io/).

<p class="fineprint">This project is not endorsed by Riot Games and does not reflect the views or opinions of Riot Games or of
anyone officially involved in producing or managing Riot Games properties. Teamfight Tactics is a trademark
of Riot Games, Inc.</p>

<p class="signature">Made by <a href="https://github.com/jsthope">jsthope</a></p>
