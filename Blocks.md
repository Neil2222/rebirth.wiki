# Blocks

![Every machine has its own silhouette](https://raw.githubusercontent.com/Neil2222/rebirth/master/docs/screenshots/machines.jpg)

Costs are in ingots, for building by hand or printing at a fabricator. Building by bot costs 2.5× as much
(less with the *Bot craftsmanship* upgrade). The categories match the Forge; the design kinds in brackets are
where the parts are shown by default.

## Frame (Ship, Station, Body, Bot)

| Block | What it does | Cost (by hand) | Numbers | Mass |
|---|---|---|---|---|
| Light Armor Block | Cheap, light building block for shapes and frames. | 60 Iron Ingot |  | 0.4 t |
| Heavy Armor Block | Tough and heavy. For hulls that take knocks. | 400 Iron Ingot |  | 3.3 t |

Both armor blocks come in seven **shapes**: cube, slope, corner, inner corner, half, rounded edge and pillar.
Press **G** to switch shape (in the Forge, or with the block in your hand). A shape weighs and costs in
proportion to how much of the cell it fills (a slope is half a cube), and it collides as its shape, so you
can walk up a slope. Only a full side hides the face of the block next to it.

Machines have their own silhouette (a solar panel on a post, round battery cells, a tank with a chimney, a
lying drill tower...) but still take exactly one cell.

## Brain (Ship, Station, Body, Bot)

| Block | What it does | Cost (by hand) | Numbers | Mass |
|---|---|---|---|---|
| Control Core | The brain and seat. In a body it is the head; in a ship, where you sit. It faces its blue window forward. | 150 Iron Ingot, 50 Silicon Wafer |  | 1.2 t |
| Bot Core | A bot's brain with its own small hover drive and a 200 kg hold. Every bot needs one. | 120 Iron Ingot, 20 Silicon Wafer | 200 kg storage | 0.3 t |

## Movement (Ship, Body, Bot)

| Block | What it does | Cost (by hand) | Numbers | Mass |
|---|---|---|---|---|
| Ion Thruster | Pushes the opposite way from its flame. Point flames down to lift, backwards to fly forward. | 200 Iron Ingot, 80 Nickel Ingot | uses 3.4 MW, 250 kN thrust | 0.7 t |
| Gyroscope | Turns the design. Ships need one to steer; bodies use them as shoulders. | 250 Iron Ingot, 30 Nickel Ingot | uses 0.03 MW | 1.4 t |

## Power (Ship, Station, Body, Bot)

| Block | What it does | Cost (by hand) | Numbers | Mass |
|---|---|---|---|---|
| Battery | Stores power for when the sun isn't shining. Thrusters drink a lot of it. | 100 Iron Ingot, 40 Nickel Ingot, 20 Silicon Wafer | stores 3 MWh | 1.5 t |
| Solar Panel | Makes power from the sun on its bright face. Point that face at the sky. | 60 Iron Ingot, 30 Silicon Wafer | makes up to 0.16 MW | 0.4 t |

## Power plants (Station)

| Block | What it does | Cost (by hand) | Numbers | Mass |
|---|---|---|---|---|
| Power Pylon | Joins this station's power with every station that has a pylon within 90 m (and stations without one). | 80 Iron Ingot, 10 Nickel Ingot | reach 90 m | 0.5 t |
| Stone Burner | Burns stone into power, day and night. The network brings it stone from storage. | 200 Iron Ingot, 30 Nickel Ingot | makes 0.8 MW, eats up to 2 kg stone/s | 2.2 t |
| Wind Turbine | Makes power from a planet's wind: nothing on a dead world, full power once the air is back. | 150 Iron Ingot, 30 Nickel Ingot, 10 Silicon Wafer | makes up to 0.6 MW × the planet's air | 0.9 t |
| Geothermal Tap | Draws a planet's inner heat: lots of power, but only standing on a planet. Stronger in an Ember Box. | 700 Iron Ingot, 150 Nickel Ingot, 60 Silicon Wafer | makes 1.5 MW (2.25 MW in an Ember Box) | 4.0 t |

See [[Power]] for how networks work.

## Storage & tubes (Ship, Station, Bot)

| Block | What it does | Cost (by hand) | Numbers | Mass |
|---|---|---|---|---|
| Cargo Container | Shared storage for the whole design. On a bot: how much it can carry. | 150 Iron Ingot | 15000 kg storage | 0.9 t |
| Tube | Links machines and storage so ore and ingots travel between them as pods. | 20 Iron Ingot |  | 0.2 t |

## Production (Station, Ship)

| Block | What it does | Cost (by hand) | Numbers | Mass |
|---|---|---|---|---|
| Auto Drill | Drills the rock in front of its head and sends out ore. Point the head at the ground. | 250 Iron Ingot, 40 Nickel Ingot | uses 0.8 MW, 400 kg output | 1.8 t |
| Refinery | Turns ore into ingots. Must touch storage or tubes. | 600 Iron Ingot, 60 Nickel Ingot, 60 Silicon Wafer | uses 0.56 MW, 400 kg input, 400 kg output | 3 t |
| Fabricator | Prints designs (bots, ships) from ingots, out of its front face. | 500 Iron Ingot, 100 Nickel Ingot, 80 Silicon Wafer | uses 1.5 MW, 100000 kg input | 2.5 t |

## Nexus (Station)

| Block | What it does | Cost (by hand) | Numbers | Mass |
|---|---|---|---|---|
| Uplink | Lets the Nexus reach 170 m around it: bots can build there. | 200 Iron Ingot, 30 Nickel Ingot, 80 Silicon Wafer |  | 0.8 t |
| Firewall | Chases viruses out of machines within 170 m by itself. Needs power. | 300 Iron Ingot, 60 Nickel Ingot, 200 Silicon Wafer | uses 0.3 MW | 1.6 t |

## Life (Station)

| Block | What it does | Cost (by hand) | Numbers | Mass |
|---|---|---|---|---|
| Air Processor | Turns stone into air for the planet it stands on. | 300 Iron Ingot, 40 Nickel Ingot, 60 Silicon Wafer | uses 0.8 MW, 400 kg input | 2.2 t |
| Hydrator | Melts ice into the planet's seas. | 250 Iron Ingot, 60 Nickel Ingot, 40 Silicon Wafer | uses 0.6 MW, 400 kg input | 2 t |
| Seed Garden | Grows soil once air and water are at 30%. | 150 Iron Ingot, 80 Silicon Wafer | uses 0.4 MW, 200 kg input | 1.5 t |
| Incubator | Wakes families from DNA once the planet is habitable. | 300 Iron Ingot, 80 Nickel Ingot, 150 Silicon Wafer | uses 0.5 MW | 1.8 t |

## The way out (Station)

| Block | What it does | Cost (by hand) | Numbers | Mass |
|---|---|---|---|---|
| Breach Lance | Gathers Resonance into a ball of light that breaks the Box open. | 2500 Iron Ingot, 600 Nickel Ingot, 900 Silicon Wafer |  | 8 t |

Numbers are generated from the game code.
