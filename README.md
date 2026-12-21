# A protocol for showers on a shared hot-water line

Several showers share one hot-water line. When one person turns their tap, the pressure, and a few
seconds later the temperature, changes for everyone else. They all adjust, which changes it again, and
everybody ends up chasing everybody. You can't talk, temperature reaches you with a ~5 s delay, people
come and go, and the right tap setting depends on how many people are showering right now (N).

This repo is a simulator and an interactive page that compare several ways out of that trap, from
"just nudge the cold tap slowly" to a relay protocol that signals with pressure blinks and counts N.

**Live demo:** https://komapc.github.io/shower-protocol/

![The interactive page: three stalls, temperature and pressure over time, convergence table](docs/demo.gif)

The story of how it was built (with Claude, and why a dumb rule turned out to be almost as good) is in
[ARTICLE.md](ARTICLE.md). The full technical write-up, with every table and known limitation, is in
Russian: [README.ru.md](README.ru.md). The interactive page is in English and Russian (`?lang=en` / `?lang=ru`). How each strategy works, step by step:
[algorithms.html](https://komapc.github.io/shower-protocol/algorithms.html).

## Strategies

| Strategy | What people do |
|---|---|
| `naive` | Everyone tweaks the hot tap every second. Never converges with two or more people. |
| `patient` | Hot tap on a shared mark, small cold-tap moves, wait out the water delay between them. ~35 s. |
| `simple` | Hot tap on the mark. About once a second (±30 % random jitter) move the cold tap by a small fraction of the error, at most 3 % of its range; ignore errors under 0.3 °C. No signals, no N. |
| `prop` | `simple` with one change: the step is a share of the tap's *current* opening (1 % of it per °C of error per second), not a constant. |
| `follow` | Hot tap on the mark. When the pressure changes by some factor, change the cold tap by the same factor. Then wait for the water, fix 60 % of the remaining error, repeat. No signals, no N. |
| `sheet` | Five rules on the wall plus a clock: when the pressure jumps, blink at *stall number × S* seconds, count the blinks, set the cold tap from a table for that N, then nudge. |
| `relay` | Pressure signals (a *blink* = close the hot tap for T), a relay roll call (No. k blinks as soon as it hears No. k−1), a jump to a personal table setting for the new N, then Newton corrections. Handles merged syncs, draws lots for duplicate numbers, jam signal as a fallback. Close to Ethernet's CSMA/CD and the "beeping model". |

## Results

`node tools/compare.js`, 100 seeds per row, water delay L = 5 s, an arrival or departure every 45 s.
Median time to converge / share of events that didn't converge before the next one.
P is how long a pressure change takes to reach you.

| | simple | prop | follow | sheet | relay |
|---|---|---|---|---|---|
| P = 0.5 s, N = 2 / 4 / 6 | 33 / 32 / 32 s; 0 / 0 / **27 %** | 22 / 22 / 23 s; 0 % | 14 / 14 / 20 s; 0 % | 23 / 29 / 29 s; 0 % | 10 / 15 / 19 s; 0 % |
| P = 2 s, N = 2 / 4 / 6 | same (doesn't use pressure) | same | 16 / 16 / 16 s; 0 % | 34 / 36 / 36 s; **26 / 48 / 65 %** | 13 / 21 / 24 s; 0 % |
| P = 2 s, events every 90 s | 33 / 32 / 34 s; 0 % | 22 / 22 / 23 s; 0 % | 16 / 16 / 16 s; 0 % | 36 / 36 / 43 s; 0 % | 13 / 20 / 24 s; 0 % |
| water delay L = 3 / 8 / 12 s (N = 4) | 33 / 40 / — s; 0 / **76 / 100 %** | 24 / 39 / — s; 0 / **81 / 100 %** | 10 / 20 / 28 s; 0 / 0 / 1 % | 0 / 4 / 46 % | 13 / 21 / 29 s; 0 % |
| six people, two / three arrive at once | 18 / 22 % | 0 % | 0 % | 0 % | 0 / 1 % |
| discomfort, six people, P = 0.5 s (°C·s each) | 234 | 201 | **115** | 241 | 185 |

The relay is the fastest with fast pressure and two people, but read the caveat below: several of its parts read the
simulator's true state instead of what a person could feel. `follow` is about as fast with six people, faster when
pressure is slow, and has the least discomfort, without any signals. `prop` is the simplest rule that handles six
people; like `simple`, it breaks on long pipes. Only `sheet` and `relay` tell people N.

**Why `simple` fails with six people.** Not because everybody moves at once: with the coupling through the cold line
removed (`Rc = 0`) it fails even more often, 44 %. With six people the hot pressure is low, so the cold tap is open
about half as far as with two, and the same constant step is too coarse. Scaling the step with the opening (`prop`)
brings 27 % down to 0 %.

**Where `follow` breaks.**

- It has to sense *by what factor* the pressure changed. With a 20 % error (`followSense: 0.2`) six people still
  converge at L = 5 s, in 27 s instead of 20; at L = 12 s, 73 % of events don't.
- With perception noise of 0.2 of a blink (N = 6, P = 1 s) 6 % of events don't converge.
- It assumes the cold line is much stiffer than the hot one. With strong cold coupling (`Rc = 2`, N = 4) 80 % of
  events don't converge within 45 s, against 40 % for `simple` and 0 % for `prop`.
- It assumes cold taps don't change the hot pressure. In this model they don't; in real plumbing they might.

- Its settle times come in rounds of about L + 1 s, one per correction, so the median can jump by a whole round
  between similar configurations. The 90th percentile is 21 s at P = 0.5 s for N = 2 / 4 / 6, and 30 s at L = 8 s.

`node tools/sweep.js follow` runs all of these, with p90.

## Where the agents know more than they could

These parts of `relay` read the true state, so their numbers are assumptions, not results: the early
jump takes N from the people present; the blink threshold, and at a departure the size of one blink,
use the true head count; everyone shares one identical perception of pressure; "hearing" another
person's sync comes from the simulator's roll-call state; the Newton step takes its slope from the true
state of all taps. The honest parts: counting blinks from felt pressure (on arrival and on departure),
double-sync detection by dip area and the lot drawing, the jam signal, collision detection by
temperature, and detecting an arrival mid-roll-call. 
`follow` has assumptions of its own. A newcomer's first setting uses the *absolute* felt pressure times a personal
constant that is off by up to ±6 %, like a card by the tap indexed by pressure; only later moves use the ratio alone. People share one perception of pressure (`followSense` adds a separate error for each) and know
both delays and both supply temperatures. `propK` = 0.01 was tuned on this same model.

Details in
[README.ru.md](README.ru.md#допущения-модели-где-агенты-знают-больше-чем-могли-бы).

## Files

| File | What it is |
|---|---|
| `sim.js` | the simulator (`ShowerSim.simulate(opts)`), runs in the browser and in node |
| `index.html` | interactive page: sliders, temperature and pressure charts, a comparison table |
| `algorithms.html` | the strategies step by step, with timing diagrams drawn from `sim.js` ([live](https://komapc.github.io/shower-protocol/algorithms.html)) |
| `tools/compare.js` | final comparison of simple / prop / follow / sheet / relay, checking everyone's N before each event |
| `tools/strategies.js` | naive / patient / simple / prop / follow / relay on a few configurations |
| `tools/sweep.js` | batch runs without a GUI: strategies, delay, interval, ablations, pairs, tempo, merges, triples, noise, simple, follow, sheet |
| `tools/pair-sweep.js` | "two arrive almost together" over N, P and the gap between them |

## Running

```bash
npm run serve          # then open http://localhost:8000
npm run strategies
npm run sweep          # all quick sets; or: node tools/sweep.js strategies,tempo 100
node tools/compare.js relay N=6,P=0.5,gap=45
```

No dependencies, just node and a browser.

## License

MIT, see [LICENSE](LICENSE).
