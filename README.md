# Triplex Acies

A top-down Roman-era tactical battle simulator in a single HTML file. Command a legion in its triple line against a Gallic host on a procedurally generated battlefield.

**Play:** open `index.html` in a browser. No build step or dependencies.

- Every soldier is simulated as a dot; zoom out and each cohort becomes a rectangle (☒ heavy infantry, ⊡ light infantry, ⧄ cavalry).
- Stop-start play: give orders while stopped, press **Space** to run. Optional pulse mode stops on its own every 10 or 20 seconds.
- Hills, woods and rivers with fords affect movement, melee, missiles, charges and stamina.
- The Gallic AI picks a plan from the terrain: hold a hill, wait behind a river, cross at an undefended ford, or advance and charge.
- Each field comes from a seed shown in the top bar and stored in the URL after `#`.

Controls are listed in the in-game Controls panel.
