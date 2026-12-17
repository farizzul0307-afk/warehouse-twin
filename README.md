# Warehouse Twin

A live, in-browser simulation of a robot-served warehouse. Orders arrive, each becomes a transfer task, and a robot finds the shortest route to the shelf (breadth-first search on a grid), picks the pallet and delivers it to a dock. Sliders set the number of robots, the order rate and the speed; the page shows orders completed, queue length, average cycle time, robot utilisation and throughput.

Open `docs/index.html`, or enable GitHub Pages for the `/docs` folder. No build step, no dependencies.

## Limits

- It is a teaching model. Everything is simulated; no real facility or company data is used.
- Robots wait for each other and squeeze past after a short jam so the simulation never freezes. A real system would use traffic rules and reservations.
- Order arrivals are random at a fixed average rate, and shelf choice is uniform, so real demand patterns (busy zones, peaks) are not modelled.
- It does not connect to SAP or any warehouse system.

MIT licence.
