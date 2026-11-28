# House 3D model

An interactive 3D model of a 30 × 40 ft house and two renovation options, built with three.js.

**Live:** https://vrlegacy.github.io/house-3d-model/

## What's in it

- **Current home**: the existing single-storey house with a tiled roof.
- **Option A**: a renovation with a double-height living room under a glass skylight, Bedroom-2 built above Bedroom-1, and a straight sit-out.
- **Option B**: the same renovation with an L-shaped sit-out, one east-facing front window shaded by vertical fins, and a solid roof slab.
- **Interiors**: an L-sofa facing a TV wall in the living room, and two master bedrooms, each with a queen bed, a wall-to-wall wardrobe and loft storage.
- **Garden**: a 7.5 ft compound wall with screening trees and plants on the road side. Hover over a plant to see its common and scientific name.

## Realistic view

- **Sky**: a physical sky with ACES tone mapping and soft sun shadows. The scene is lit from the sky itself, so glass reflects it.
- **Time of day**: a slider runs from sunrise to night. The front of the house faces east, so the morning sun lights the façade.
- **Night**: room lights, street lights, lamps and warm windows switch on after dark.
- **Textures**: plaster, Mangalore roof tiles, wood, granite, pavers, concrete, grass and asphalt are generated in the browser and tile at real-world scale.
- **Street**: coconut palms and street lights line the road.

## Controls

| | |
|---|---|
| Rotate | Drag (full 360°) |
| Zoom | Pinch or two-finger scroll, toward the cursor. The + and − buttons also work. |
| Walk | Double-click the ground or a floor. This works like Apple Maps Look Around. |
| Street view | Drag to look around and pinch to zoom. ↑↓ step forward and back. Esc returns to the overview. |
| Go to | Sidebar buttons jump to each house or to an eye-level view of a room. |
| Walk as a person | A third-person character. WASD or arrows move, Shift runs and Space jumps. Walk into a wall to climb it, onto roofs and over the compound wall. Drag to look, scroll to zoom, Esc to exit. |
| Views | Ground floor only, see-through walls, and toggles for furniture and trees. |

## Next phase: playable game 🎮

The plan is to turn the village into a small life game for two people on one keyboard. It will be an original game in the open-world style, not a copy of any existing title.

- **Two players**: him on WASD + E, her on the arrow keys + Enter. A shared camera follows both.
- **Car**: drive it, carry a passenger, and drive down the road to go to work. Work passes time and earns ₹.
- **Scooty lessons**: she rides while he holds the scooty steady using a balance meter. Passing the lesson earns her a licence to ride freely.
- **Watering the garden**: plants dry out over the day and wilt if nobody waters them.
- **Watching TV**: sitting on the sofa together plays the TV and raises the mood meter.
- **Small fights**: playful arguments ("you forgot to water the plants!") that you make up by doing things together.
- **Day and night**: the game uses the time-of-day cycle that is already in the model.

## Tech

- **Code**: everything is in `index.html`. three.js 0.160 is loaded from unpkg.
- **Assets**: there are no image or model files. All geometry and textures are generated in code.
