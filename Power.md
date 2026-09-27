# Power

![A Solar Park cabled to Home](https://raw.githubusercontent.com/Neil2222/rebirth/master/docs/screenshots/hud.jpg)

Inside one station, power reaches every block without wiring. **Power Pylons** join stations together into one
network, so a single power plant can feed all your sites.

## Cables

- Two pylons within **90 m** of each other (on different stations) get a cable.
- A pylon also reaches **stations without a pylon** within 90 m, so you can plug in sites you built before.
- Cables are strung shortest first, one per pair of stations that aren't joined yet, so there is no spaghetti.
- Only anchored stations join a network. Ships and bots keep their own power.
- A lone **Power Pylon** station is a stepping stone to carry power further.

## Sharing

Everything that is cabled together counts as one grid. Generators go first, batteries cover the rest and soak up
what is left over, and every station gets the same share of what it asked for. In the Nexus a station shows
"Cabled to N other stations" with what the whole network makes, uses and has stored.

## Power plants

![A Stone Plant: a drill, storage, two burners and a pylon](https://raw.githubusercontent.com/Neil2222/rebirth/master/docs/screenshots/power.jpg)

| Plant | Makes | Needs |
|---|---|---|
| Solar Panel | 0.16 MW in full sun | its bright face towards the sun |
| Stone Burner | 0.8 MW, day and night | stone, brought by tubes or storage (up to 2 kg/s under full load) |
| Wind Turbine | up to 0.6 MW | a planet with air: output × the planet's air |
| Geothermal Tap | 1.5 MW (×1.5 in an Ember Box) | to stand on a planet |

The Nexus has a preset for each: **Solar Park**, **Stone Plant**, **Wind Farm** and **Geothermal Plant**, plus a
lone **Power Pylon**. See [[Designs]].
