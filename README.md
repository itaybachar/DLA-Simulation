# DLA Simulation

Diffusion-limited aggregation on a square lattice, in the browser. A seed sits
at the centre; random walkers are released from a circle around it and stick
where they touch what has already grown. What comes out is the branching,
self-similar shape you get in viscous fingering, mineral dendrites and
electrodeposition — a Hele-Shaw cell being the case this was written for.

![A DLA cluster grown from a single red seed: green lattice squares branching
outward in a dendritic pattern, inside the circular release
boundary](docs/screenshot.png)

p5.js from a CDN and three files of plain JavaScript. No build, no
dependencies to install.

## Run it

Open `index.html`. That's it — or serve the folder if you'd rather:

```powershell
python -m http.server 8080
```

## What you can change

| Control | Does |
|---|---|
| **Speed** | p5 frame rate, 1–300. Low to watch a walker wander, high to get a cluster. |
| **A**, **B**, **L** | The sticking-probability parameters (defaults 1.0, 0.5, 9.0). |
| **Start / Pause / Reset** | |

The running **fractal dimension** is printed as it grows — `log(N) / log(R)`
over the walker count and the cluster's largest radius. Treat it as a rough
gauge: 2D DLA is known to sit near 1.71, while this one-point mass–radius
estimate reads high on a small cluster (around 2.0 on a full run here). A
proper figure wants a log–log fit of mass against radius over many shells,
which this doesn't do.

## How it works

**The walk.** A walker starts on the release circle and takes unit steps in
one of four directions at random. Each step asks the cluster what happened:
it stuck, it should keep going, it stepped onto the cluster and must back up,
or it wandered outside the boundary — in which case it restarts from its
release point, up to 50 times before it is abandoned.

**Where walkers are released.** `getClosestPoints` walks the lattice points
nearest the boundary circle for one quadrant, and the other three are that
list mirrored. Walkers are released from each in turn, so the cluster is fed
evenly from all sides rather than from random angles.

**The boundary grows with the cluster.** It starts at radius 10 and gains 2
whenever a walker sticks at 90% of the current radius. The run ends when
something sticks at 98% — the cluster has reached its container.

**Sticking is probabilistic, not automatic.** Touching the cluster only gives
a walker a chance to stick, from `FindProb` — the idea being that a point with
few occupied neighbours (a tip) is likelier to catch than one in a crowded
crevice, which is what makes the branches branch. Probability is floored at
0.01 so a walker can never get permanently stuck in a dead end.

**No enclosed holes.** Before sticking, `hasHoles` walks the eight cells
around the candidate and counts occupied↔empty flips. More than three means
sticking there would seal off a pocket, so the walker is sent on instead.

**`TupleSet`** holds the cluster as a `Map` of x to a `Set` of y, so "is
`(x,y)` occupied?" is a hash lookup rather than a scan. Every step of every
walker asks that question five times, so it is the one thing that had to be
fast.

## Known issue

`FindProb` doesn't do what the paragraph above says it does. The neighbour
count is meant to scan a 9×9 box around the candidate:

```js
for (var i = x - 4; i <= x + 4; i++)
    for (var j = y - 4; j <= y + 4; j++)
        if (seed.walkers.has([x + 1, y]))   // ← should be [i, j]
            Ni += 1;
```

As written the test ignores `i` and `j`, so `Ni` is 0 or 81 depending on one
neighbour, and the sticking rule collapses to "about 6% unless the cell to the
right is occupied, in which case always". That still grows a plausible-looking
cluster, which is why it went unnoticed — but A, B and L have far less effect
than they should.
