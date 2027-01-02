# Connor Ryan

I'm a mathematician turned software engineer. I focus on backend systems, reinforcement learning and applied optimization.

You can try most of my projects in your browser at [connorryan.dev](https://connorryan.dev), or read the debugging write-ups in my [engineering notes](https://connorryan.dev/notes/).

## CoffeeShop

[CoffeeShop](https://github.com/ConnorMRyan/CoffeeShop) is my framework for AI agents that learn from each other's experience. The first results are mixed:

- **Sharing can pass on a skill.** In a small maze, agents went from 0% to 98% by copying one that knew the way, but only when they copied strongly.
- **In Overcooked, it depends on the kitchen.** Where neither cook can score alone, sharing beat learning from their own experience, 59 points to 33. In an easier kitchen, their own experience won, 135 to 66.
- **In Crafter, a small survival game, it matters whom you copy.** Agents that copied everyone scored 3.7. Agents that copied only a peer who had earned their trust scored 5.2, against 5.0 for agents that relearned only from their own experience. That last gap is small enough to be luck.
- **One bad agent can spoil it.** Trusting others only when copying them pays off held up best.
- **Learning when to listen has a narrow payoff.** Agents that set their own openness to advice beat a fixed setting only when a bad agent turned up late. Otherwise, a fixed setting did as well or better.

[Watch the demo](https://connorryan.dev/coffeeshop/) or [read the paper draft](https://github.com/ConnorMRyan/CoffeeShop/blob/master/COFFEESHOP.MD).

## RL benchmarks and environments

- **Kilnrun** ([live demo](https://connorryan.dev/kilnrun/)): a fast, frozen-rule single-room RL benchmark evaluated across 1,000 unseen rooms *(source not public)*
- **Isaac-RL** ([live demo](https://connorryan.dev/isaac-rl/)): an asset-free JAX multi-room dungeon simulator built to test exploration, controller swaps (`0/32` to `25/32` boss wins), and cross-engine transfer *(source not public)*

## More projects

- [PokeMaven](https://github.com/ConnorMRyan/PokeMaven): a turn-based battle engine in Java that I started in 2020 ([play the browser version](https://connorryan.dev/nigirimon/))
- [Epsilon](https://github.com/ConnorMRyan/Epsilon_Systems): a redistricting simulator that draws voting maps seven ways ([live demo](https://connorryan.dev/redistricting/))
- [ProjectNadir](https://github.com/ConnorMRyan/ProjectNadir): a Python benchmark for optimizers ([live demo](https://connorryan.dev/nadir/))
- [BluePrints](https://github.com/ConnorMRyan/BluePrints): turns PDF floor plans into geometry you can measure ([live demo](https://connorryan.dev/blueprints/))
- [ZetaStar](https://github.com/ConnorMRyan/ZetaStar): a StarCraft II bot that beat the VeryHard AI ([live demo](https://connorryan.dev/zetastar/))
- [DOOOM](https://github.com/ConnorMRyan/DOOOM): a first-person shooter with no game engine or image files ([live demo](https://connorryan.dev/dooom/))
