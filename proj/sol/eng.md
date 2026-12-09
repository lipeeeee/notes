# proj setup 

- post-processing fns should have alot of args for multiple usages in multiple configs

- put dataset computation in fn's so older models wont be computing synergy for hours,

- we should do 5050 split on blue/red wins
    - we should also check that the same draft on different sides evaluates into somewhat equal position

- some preferences should be added direcctly to the model (such as color consistency) along with the computed preference value of it

- i might be able to hard-encode synergy pairings, this can also help in sol's personality

- CUDA=1 flag override and ideal_checkpoint storage in sol_i.py
    - think current proj setup needs a bit of refactoring
    - import_sol_iteration? only if project becomes too messy, this is a bloated abstraction

- sol architecture must be aware of different heads, some things might break if we expect only 1 head or use the wrong head, should be speced

- can we learn preference weights? instead of having a 1 value that is always computed. but then it gets weird because we need to do EV for preference...

we need to store the embedding "version" for each checkpoint.. aswell as some other data like the version of the oracle data it should probably be documented somewhere
    - yes, same for champion_identity, these stuff needs to be encoded, wait, or even stored in checkpoint

- benchmarks! should be able to benchmark multiple heads

- we should be thinking about tests? probably not because of the nature of the project

- self-play reinforcement learning with preference as "absolute" value? idk i think it will just optimize to match preference picks
    - this is a good idea but we need to test it if it actually correlates to wins in oracle and check some drafts by hand

# math & drafting
- encode relationships i think are mathematically true about drafting and encode them into model (e.g synergy)
    - "strong inductive bias can actually hurt performance if your assumptions are wrong. That's why the goal isn't to add as much structure as possible, but to add useful structure."

- can "bruteforce" search after a certain number of picks have been selected, but before that idk what we should do
- for each complete draft, 14400(5! * 5!) role combinations NEED to be computed (its basically free with batched gpu run)

# champ embeddings
- v2: synergy calcs(carefull because this might put too much emphasis on meta drafts...)

# role embeddings
- v2: from here picks should already be embedded

# refining
- post game stats can be used to improve understanding.. by creating heads that attempt to predict post game stats,grad descent will impact the weights of the eval head

# pick order
- pick order with `pick1` until `pick5` should be interpreted for some special head? or it can be important for eval learning

# bans
- probably are worthless for eval learning but need to be kept in mind; however for agentic drafting it needs that

# utils
- there should be some flag where we fetch new patch data(mainly used for champs) on `utils.py`

# fitting / data loading & gpu performance speed
- Entire selected dataset on GPU	==== Avoids repeated input transfers BUT takes some gpu memory
- Dataset in RAM, batches to GPU	==== Avoids disk reads during training BUT CPU-GPU copy kernels can suck
- Dataset on disk, batches through RAM to GPU ==== Small memory footprint BUT loading may become the bottleneck

# iterations
diff layers, diff input data, diff output data, diff hyperparams(dotdict impl)

definition + hyperparams configs

# performance
PROFILE=1 flag and find some way to profile performance

# web server
should be printing more useful info into stdout

# oracle's elixir struct

165 unique columns

| Group | Fields |
|---|---|
| Match and source (10) | `gameid`, `datacompleteness`, `url`, `league`, `year`, `split`, `playoffs`, `date`, `game`, `patch` |
| Participant identity (7) | `participantid`, `side`, `position`, `playername`, `playerid`, `teamname`, `teamid` |
| Draft (12) | `firstPick`, `champion`, `ban1`, `ban2`, `ban3`, `ban4`, `ban5`, `pick1`, `pick2`, `pick3`, `pick4`, `pick5` |
| Result and combat (17) | `gamelength`, `result`, `kills`, `deaths`, `assists`, `teamkills`, `teamdeaths`, `doublekills`, `triplekills`, `quadrakills`, `pentakills`, `firstblood`, `firstbloodkill`, `firstbloodassist`, `firstbloodvictim`, `team kpm`, `ckpm` |
| Dragons (14) | `firstdragon`, `dragons`, `opp_dragons`, `elementaldrakes`, `opp_elementaldrakes`, `infernals`, `mountains`, `clouds`, `oceans`, `chemtechs`, `hextechs`, `dragons (type unknown)`, `elders`, `opp_elders` |
| Heralds and grubs (5) | `firstherald`, `heralds`, `opp_heralds`, `void_grubs`, `opp_void_grubs` |
| Baron and Atakhan (5) | `firstbaron`, `barons`, `opp_barons`, `atakhans`, `opp_atakhans` |
| Towers and inhibitors (9) | `firsttower`, `towers`, `opp_towers`, `firstmidtower`, `firsttothreetowers`, `turretplates`, `opp_turretplates`, `inhibitors`, `opp_inhibitors` |
| Damage (6) | `damagetochampions`, `dpm`, `damageshare`, `damagetakenperminute`, `damagemitigatedperminute`, `damagetotowers` |
| Vision (7) | `wardsplaced`, `wpm`, `wardskilled`, `wcpm`, `controlwardsbought`, `visionscore`, `vspm` |
| Gold and farming (13) | `totalgold`, `earnedgold`, `earned gpm`, `earnedgoldshare`, `goldspent`, `gspd`, `gpr`, `total cs`, `minionkills`, `monsterkills`, `monsterkillsownjungle`, `monsterkillsenemyjungle`, `cspm` |


| Measurement | 10 min | 15 min | 20 min | 25 min |
|---|---|---|---|---|
| Gold | `goldat10` | `goldat15` | `goldat20` | `goldat25` |
| XP | `xpat10` | `xpat15` | `xpat20` | `xpat25` |
| CS | `csat10` | `csat15` | `csat20` | `csat25` |
| Opponent gold | `opp_goldat10` | `opp_goldat15` | `opp_goldat20` | `opp_goldat25` |
| Opponent XP | `opp_xpat10` | `opp_xpat15` | `opp_xpat20` | `opp_xpat25` |
| Opponent CS | `opp_csat10` | `opp_csat15` | `opp_csat20` | `opp_csat25` |
| Gold difference | `golddiffat10` | `golddiffat15` | `golddiffat20` | `golddiffat25` |
| XP difference | `xpdiffat10` | `xpdiffat15` | `xpdiffat20` | `xpdiffat25` |
| CS difference | `csdiffat10` | `csdiffat15` | `csdiffat20` | `csdiffat25` |
| Kills | `killsat10` | `killsat15` | `killsat20` | `killsat25` |
| Assists | `assistsat10` | `assistsat15` | `assistsat20` | `assistsat25` |
| Deaths | `deathsat10` | `deathsat15` | `deathsat20` | `deathsat25` |
| Opponent kills | `opp_killsat10` | `opp_killsat15` | `opp_killsat20` | `opp_killsat25` |
| Opponent assists | `opp_assistsat10` | `opp_assistsat15` | `opp_assistsat20` | `opp_assistsat25` |
| Opponent deaths | `opp_deathsat10` | `opp_deathsat15` | `opp_deathsat20` | `opp_deathsat25` |

each game has: **12 rows**: ten players (`participantid` 1–10) and two teams (`100` and `200`). `(gameid, participantid)` is unique. Empty cells represent missing values.
