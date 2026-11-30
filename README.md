# Distributed systems: three NetLogo models

Three small agent-based models that teach how computers keep copies of the same data in agreement: what is given up when the network splits (CAP), how a group agrees on one value (Paxos), and how it keeps a whole list in agreement (Raft).

Version v1.0.0 | GPL v3 or later | Author: Thomas Tuoti

**[Run it in your browser](https://well-noted.github.io/distributed-systems-abm/).** The page runs the three models in your browser with nothing to install; pick the model at the top. It also runs offline: download `distributed-systems-abm-v1.0.0.html` from the [release](https://github.com/well-noted/distributed-systems-abm/releases/tag/v1.0.0) and open the file.

**[Project page](https://well-noted.github.io/distributed-systems-abm/wiki/).** The three models, their pictures, the analysis notebooks and the data in one place, with the models running inside it.

![A partition and a heal under AP in the CAP model. The two sides drift to different colors (different values of x), then one color wins after healing. Seed 1, cut at tick 80, healed at tick 240. Rendered by NetLogo 7.0.4.](cap-theorem/info/partition-ap.gif)

*CAP: a partition and a heal under AP. The two sides drift to different colors (different values of x), then one color wins after healing. Seed 1, cut at tick 80, healed at tick 240. Rendered by NetLogo 7.0.4.*

![One round of Paxos with one proposer (seed 1). Blue prepares go down, turquoise promises come back, orange accepts go down, green accepteds go up and on to the learners. The ballot, 1A, rides on every dot.](paxos/info/round.gif)

*Paxos: one round with one proposer (seed 1). Blue prepares go down, turquoise promises come back, orange accepts go down, green accepteds go up and on to the learners. The ballot, 1A, rides on every dot.*

![An election and the first plans in the Raft model (seed 1). The first ring to run out turns its phone orange; it asks for votes, wins, and turns gold. Then plans go out as orange dots, and boxes fill in once a plan is on a majority of phones.](raft/info/election.gif)

*Raft: an election and the first plans (seed 1). The first ring to run out turns its phone orange; it asks for votes, wins, and turns gold. Then plans go out as orange dots, and boxes fill in once a plan is on a majority of phones.*

## The series

The three models are meant to be read in order, and each one answers a question the one before it leaves open. The story carries through: shops sharing a price list, then friends choosing a restaurant by message, then the same friends keeping a numbered list of plans.

| Model | Folder | The question it asks |
|---|---|---|
| The CAP theorem | [`cap-theorem/`](cap-theorem/) | When the network splits, a replica can refuse to answer or answer from a copy that may be out of date. What does each choice cost? |
| Paxos | [`paxos/`](paxos/) | How can a group agree on one value, safely, when messages get lost and machines crash? |
| Raft | [`raft/`](raft/) | How can a group keep a whole log in agreement, with one leader at a time? |

CAP is the trade-off: consistency or availability during a cut. Paxos shows how a majority can agree on a single value, which is what the consistent side of that trade-off needs. Raft keeps a whole ordered list of such decisions, using one elected leader per numbered term.

In all three, messages travel visibly along links, can be lost or delayed, and you can cut the network, so the same kinds of faults look alike in every model. Each model has switches that show the edges of its idea, and each Info reports its own numbers with the pass marks written down before the runs; read those there, not here.

## What is in the repository

- [`cap-theorem/`](cap-theorem/): the CAP model.

- [`paxos/`](paxos/): the Paxos model.

- [`raft/`](raft/): the Raft model.

Each folder holds one NetLogo model file, the pictures its Info tab uses (in its `info/` folder), and an analysis notebook (in `analysis/`) that recomputes the numbers in the Info from the shipped run data. The series is built to be taken in this order, though each model also stands alone.

## Run them

You need [NetLogo](https://ccl.northwestern.edu/netlogo/) 7.0.4 (free), or the [Logos app](https://github.com/well-noted/Logos). Open the model file in a folder (for example `cap-theorem/cap-theorem.nlogox`), press `setup`, then `go`. The models are plain NetLogo with no extensions and read no data files.

The Info tab inside each model file is the full guide for a newcomer: the story, how to use the model, things to try, the numbers it produced, and its references.

## Cite this series

```
Tuoti, T. (2026). Distributed systems: CAP, Paxos and Raft (version 1.0.0) [NetLogo models]. GitHub: https://github.com/well-noted/distributed-systems-abm
```

Each model's Info gives its own cite line.

## License

Copyright 2026 Thomas Tuoti. The models are free software: you can redistribute them and modify them under the terms of the GNU General Public License, version 3 or (at your option) any later version. They are distributed in the hope that they will be useful, but without any warranty.

## Contact and issues

Questions and problems: the [issue tracker](https://github.com/well-noted/distributed-systems-abm/issues).
