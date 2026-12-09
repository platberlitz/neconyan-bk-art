# Boxes & Kitties House Style Sheet

Status: Revision 2, the style every asset in art pack 1.0.0 was made to. The machine copy is `house-style-sheet.json` beside this file.

## The anchor

Beau's original portrait is the style anchor. It is never redrawn, filtered or re-encoded. It is attached to every Beau picture, with its face and outfit crops. Bella's approved A3 anchor (candidate D) is her original and is attached to every later Bella picture. The GM originals are attached only to pictures of Beau and Bella (their rows and the two key art pictures that show them). Every other person, scene, cover and plate carries the house style through the written prompt alone: in A5 an attached Beau gave every man his face. A generated Beau is never used as a reference.

- Reference id: `beau-reference`
- Checksum (sha256): `711337ce3d91c3d0d300c00a26acb769319b1943858ab89312d636517b7c2807`

## House look

Polished anime: mature proportions, clean tapered ink, soft cel shading with painterly blending, warm light, real fabric.

- **Line weight.** Warm dark-brown ink, never pure black. Tapered strokes: heavier on outer contours and under the jaw, light on inner folds and hair strands. No uniform marker lines.
- **Shading.** Two-tone cel shadow with a soft painterly blend at the edge, roughly 70 per cent cel and 30 per cent soft. One rim light from the key side.
- **Eyes.** Heavy upper lash line, defined lower lid, iris with a darker top band, one large glossy highlight and one small secondary highlight. Hazel-green for Beau and Bella.
- **Hair.** Chunky grouped strands with a few fine flyaways; one loose forelock for Beau and Bella. Highlights follow the curve of the head, no flat stripes.
- **Skin.** Warm skin with soft blush on cheeks and nose; shadows go warm, never grey.
- **Fabric.** Fabric texture stays visible: the waistcoat has a fine crosshatch, shirts take soft warm creases, gloves stay bright white with cool grey folds.
- **Lighting.** One clear key light, usually warm; a cooler fill; a thin rim light to lift figures off the backdrop. No flat even lighting in scenes.
- **Colour.** Muted warm base, one accent per picture. Saturated colour is reserved for the focal point. Each genre palette below sets the accent.
- **Finish.** Clean, finished illustration. No sketch lines, no chromatic aberration, no film grain, no lens flare unless the genre asks for it.
- **Avoid.** photorealism, 3D render look, chibi proportions, heavy outlines, text or lettering, watermarks, gore.

## Prompt wording

Every requirement goes in the positive prompt, because some models drop the negative field.

**stylePeople**

```
polished anime illustration in the house style, clean confident tapered linework in warm dark brown ink, soft cel shading with gentle painterly blending, glossy eye highlights, warm skin rendering, detailed fabric texture, mature proportions
```

**styleScene**

```
polished anime background painting in the house style, clean architectural linework, soft painterly cel shading, one clear light source, atmospheric depth, rich but controlled colour
```

**styleTextOnly**

```
No reference picture is attached: the house style comes from this description alone.
```

**originalDesign**

```
a distinct original design with its own face, hair and build
```

**opaqueProps**

```
every prop solid and opaque with crisp edges, no glow, no smoke, no mist, no steam, no holograms, no see-through effects around the figure
```

**beauCanon**

```
dark chocolate-brown hair swept back with one loose forelock over his right brow, hazel-green eyes, a light blush, ivory shirt, black textured crosshatch waistcoat, black satin bow tie sitting slightly crooked, one white glove on his right hand only, his left hand bare
```

**bellaCanon**

```
dark chocolate hair in a high ponytail with one loose forelock, hazel-green eyes, level brows, ivory shirt, charcoal-black waistcoat, symmetrical black ribbon tie tied neatly, one white glove on her right hand only, her left hand bare
```

**gmKeyExact**

```
Fill the whole background with flat pure magenta, hex #FF00FF (red 255, green 0, blue 255), and take no background colour from any reference picture
```

**bellaReadable**

```
Make the new expression unmistakable at small portrait size while she stays composed and dignified, never goofy
```

**dieNumerals**

```
Every visible face of the d20 shows a crisp, legible dark brown Arabic numeral such as 20, 14, 8, 2 and 12; no blank faces
```

**dieNoText**

```
no text other than the numerals on the die faces, no watermark, no logo, no signature, no border
```

**backdropMagenta**

```
full figure on a perfectly flat, evenly lit, pure magenta studio backdrop, no floor shadow, no gradient, nothing touching the frame edge
```

**backdropGreen**

```
full figure on a perfectly flat, evenly lit, pure green studio backdrop, no floor shadow, no gradient, nothing touching the frame edge
```

**editKeep**

```
Edit the attached anchor picture. Keep the same person, face, hair, outfit, line weight, shading and colours exactly. Change only the expression and pose.
```

**backgroundTemplate**

```
[style scene], [genre prompt fragments], [location, 25 words max], [time of day], [mood] mood, wide establishing shot, main subject centred, keep the outer thirds simple and uncluttered, no people, no text, no watermark
```

**spriteTemplate**

```
[style text-only line] [style people], [look, 25 words max], [original design line], full body, standing, facing the viewer, centred, [opaque props line], full figure on a perfectly flat, evenly lit, pure [key colour] studio backdrop, no floor shadow, no gradient, nothing touching the frame edge, [keep-out line], single character only, no text
```

**styleCreature**

```
polished anime illustration in the house style, clean confident tapered linework in warm dark brown ink, soft cel shading with gentle painterly blending, detailed scale, fur, feather, stone or metal texture, believable weight and anatomy
```

**originalCreature**

```
a distinct original creature design with its own silhouette
```

**opaquePropsCreature**

```
every part solid and opaque with crisp edges, no glow, no smoke, no mist, no steam, no holograms, no see-through effects around the subject
```

**formCreature**

```
a non-human creature with animal anatomy throughout, the whole animal in view from head to tail
```

**formSwarm**

```
a non-human swarm that reads as one compact group silhouette, every small body solid and touching the next
```

**formConstruct**

```
a non-human construct of solid material with no living body inside, the whole construct in view
```

**creatureSpriteTemplate**

```
[style text-only line] [style creature], [look, 25 words max], [form line], [original creature line], full body, [pose], centred, [opaque parts line], clear silhouette on a perfectly flat, evenly lit, pure [key colour] studio backdrop, no floor shadow, no gradient, nothing touching the frame edge, keep [key colour] out of the [form] entirely, including the rim light, one creature, one tight group or one construct only, no text
```

## Creatures, swarms and constructs

Sprites that are not people use the creature template above, with no face, build or person wording, so the model draws an animal, a pack or an empty machine rather than a person dressed as one. Every such row is listed here with its form.

- `boss-sw-storm-bear`: creature, reared up on its hind legs, huge forepaws raised.
- `sp-ch-thing`: creature, stooped tall body on long jointed limbs, a smooth blank head.
- `sp-cm-angry-goose`: creature, wings spread wide, neck stretched forward.
- `sp-cp-drone-swarm`: swarm, the drones hovering in one tight vertical stack.
- `sp-df-corpse-rat-swarm`: swarm, seen from a low three-quarter angle, the mound wider than it is tall, rats spilling over its edges, scaly grey tails.
- `sp-gh-gargoyle`: construct, squatting low like a carved roof beast, grotesque beast head with stone fangs, three-quarter view.
- `sp-gh-suit-of-armour`: construct, upright, gauntlets gripping the halberd, the closed helm shows nothing but black shadow.
- `sp-hf-wyvern-whelp`: creature, lean reptile body leaning forward, horned reptile head on a long neck, three-quarter view.
- `sp-pa-ash-hound`: creature, three-quarter side view on all four legs.
- `sp-sk-brass-spider`: construct, reared up on its back legs, eight brass legs spread.
- `sp-sk-clockwork-sentry`: construct, rigid upright machine posture, a riveted brass dome head with solid brass eye plates.
- `sp-so-security-android`: construct, upright machine posture, rifle held across the chest, a smooth blank head with no features.
- `sp-so-void-mite`: creature, reared up on its back legs, front legs raised, insect anatomy.
- `sp-sw-grizzly`: creature, reared up on its hind legs, front paws raised.
- `sp-sw-hollow-stag`: creature, reared up on its hind legs, forelegs hanging, deer anatomy.
- `sp-sw-wolf-pack`: swarm, three-quarter side view, all three wolves on four legs, bodies overlapping.
- `sp-uf-pixie-swarm`: swarm, the pixies packed into one vertical column.
- `sp-ww-bone-coyote`: creature, three-quarter side view on all four legs.
- `sp-ww-mine-horror`: construct, a hulking upright bulk of stone and beams, pickaxe arms lowered.

## Flat backdrops and cut-outs

- Magenta `#FF00FF`: Default for every sprite, including Beau and Bella (hazel-green eyes, near-black uniform, ivory shirt).
- Green `#00FF00`: Only when the figure itself carries pink, magenta or violet (neon cyberpunk, fae).
- Pick the key colour farther from every colour in the figure. Never trust native alpha from any model: every model returns an opaque picture and the backdrop is removed in Stage 3.

Stage 1 (base pictures): opaque pictures get Sunburst and Flare, two candidates each, four in all. Pictures that are cut out later (archetypes, companions, bosses, emblems) get four Sunburst candidates, because Flare ignored the key backdrop on 2 of 4 sprites in A5. The person picks one. Stage 2 (edits): Nanobanana 3, falling back to Nano Banana Pro, with Nano Banana 2 for simple edits; up to 14 reference pictures. Every Beau picture, his neutral anchor included, is a Stage 2 edit from his original portrait and its crops. Stage 3 (cut-out): any native alpha is flattened onto the key colour, a key mask clears the backdrop and every pocket the figure encloses (arm loops, ponytail gaps), the app softens the edge and removes key spill, then the edge check runs and the sprite is packed as WebP.

No GM portrait is attached to any non-GM picture. Archetypes, companions and bosses get the house style from the written prompt, are told to be an original design, and carry only solid, opaque props with crisp edges: no glow, smoke, mist, steam, holograms or see-through effects.

Edge check pass marks:

- Opaque pixels on the left, right or top border: 2 per cent at most.
- Key colour left in a 3 px ring round the figure: 0.5 per cent at most.
- Figure coverage: 12 to 85 per cent of the frame.
- Largest connected figure area: at least 90 per cent of the figure.
- Key colour anywhere inside the figure (pockets the backdrop cut cannot reach): 0.05 per cent of the figure at most.
- Key colour is measured against the backdrop the picture actually has, so an off-key rose or lime backdrop is still caught.
- Sprites touch the bottom edge after anchoring.

## Phone-safe framing

Checked on a phone (393x852 screen, stage plate 393x236) and a desktop (1280x900 screen, stage plate 916x388).

- Backgrounds, covers, ending plates and key art: main subject inside the central 40 per cent of the width and 60 per cent of the height (safe box 0.3, 0.15, 0.4, 0.6).
- Keep the outer thirds simple: sprites stand there and the GM chip sits bottom right.
- At least 90 per cent of the safe box must stay visible on the phone and the desktop stage plate after the cover crop centred on the focus point.
- Nothing essential in the lower fifth: the scrim, caption tab and GM crest sit there.
- Battle backdrops keep the focus above 0.55 of the height so the medallion row never covers it.
- Sprites: full figure, head near 0.2 of the height, nothing touching the frame edge, feet visible so the cut-out can be bottom-anchored at 86 per cent of the stage height.

## Expressions

neutral, pleased, smug, flustered, worried, shocked, wince, grim, laughing, thinking, proud, mourning.

- Beau: Big and readable: Beau over-commits to every face. Sweat drop and blush are his tells.
- Bella: Restrained: a millimetre of change reads as a lot. Never a sweat drop; a faint flush at most.
- Bundled in the core: neutral, pleased, worried, grim.

## Genres

### High fantasy

- Palette: meadow green `#6E9A4E`, sunlit gold `#E2B54A`, castle stone `#A8A097`, sky blue `#7FA8C9`, royal crimson `#9E2B2B`.
- Bright and generous. Greens and golds lead, crimson is saved for banners and royalty.
- Lighting: Golden late-afternoon sun, long soft shadows, clear air with a little warm haze.
- Motifs: heraldic banners, white stone keeps, thistle, crowns and circlets, standing stones.
- Atmosphere: Pollen motes and warm haze; skies stay open and hopeful even when the story is not. (tint hue 42, strength 0.35)
- Quick Image Gen style: `fantasy`. Prompt fragments: sunlit storybook kingdom; warm golden light; rolling green hills and white stone castles.
- Places: royal road, border bridge, throne hall, market square, forest shrine, mountain pass.
- Enemies: bandit knight (brute), goblin raider (minion), hedge witch (caster), wyvern whelp (skirmisher). Boss: thistle usurper.
- Companions: squire, court herbalist.

### Dark fantasy

- Palette: ash grey `#5B5752`, plague ochre `#B08A3E`, dried blood `#6B1E1E`, bruise violet `#4A3A55`, candle amber `#E0A050`.
- Muted and heavy. Ash and ochre carry the frame; amber candlelight is the only warmth.
- Lighting: Overcast daylight, pools of candle and brazier light, smoke softening the distance.
- Motifs: bells and bell ropes, plague masks, cathedral spires, iron chains, chalk marks on doors.
- Atmosphere: Smoke, drifting ash and low cloud. Light always has a visible source. (tint hue 18, strength 0.5)
- Quick Image Gen style: `darkfantasy`. Prompt fragments: grim plague-ridden medieval city; overcast sky and drifting smoke; muted ash and ochre palette.
- Places: bell tower, plague ward, walled gate, cathedral nave, gallows square, catacombs.
- Enemies: plague doctor (caster), flagellant (brute), bell wraith (skirmisher), corpse rat swarm (minion). Boss: bell ringer.
- Companions: grave nun, sellsword.

### Cosmic horror

- Palette: muted teal `#3E6B68`, sickly green `#8FA36A`, fog grey `#9AA3A0`, lantern yellow `#D9B45A`, deep sea navy `#1E2B36`.
- Cold teal and sickly green; lantern yellow is the only friendly colour and never fills the frame.
- Lighting: Fog-diffused grey light, lanterns and a single lighthouse beam; shadows soft and wet.
- Motifs: fog, lanterns, tide lines and salt crust, old books and charts, 1920s coastal architecture.
- Atmosphere: Fog everywhere, horizons lost. Something is always slightly too large in the distance. (tint hue 172, strength 0.6)
- Quick Image Gen style: `darkfantasy`. Prompt fragments: muted teal and sickly green palette; fog; lantern light; 1920s coastal town.
- Places: harbour, archive, marsh, cellar, lighthouse, ward.
- Enemies: cultist (minion), hollowed scholar (caster), thing in the walls (brute), drowned pilgrim (skirmisher). Boss: drowned keeper.
- Companions: sceptical doctor, archivist.

### Gothic horror

- Palette: moonlit blue `#3B4A6B`, wine red `#6E1F2E`, candle gold `#D8A85A`, mourning black `#1C1A1F`, lichen grey-green `#7C8670`.
- Moonlit blue against wine red. Candle gold picks out faces and frames.
- Lighting: Cold moonlight through tall windows meeting warm candelabra pools.
- Motifs: ancestral portraits, candelabra, wrought iron gates, dust sheets, family crypts.
- Atmosphere: Dust in the air, curtains moving without wind, the house watching. (tint hue 285, strength 0.4)
- Quick Image Gen style: `gothic`. Prompt fragments: decaying gothic manor; moonlight and candlelight; wine red and moonlit blue palette.
- Places: manor gate, portrait gallery, candlelit library, family crypt, conservatory, attic nursery.
- Enemies: portrait ghost (caster), gargoyle (brute), vampire courtier (skirmisher), suit of armour (minion). Boss: blackwater heir.
- Companions: medium, groundskeeper.

### Cyberpunk

- Palette: neon magenta `#FF2E88`, electric cyan `#22D3EE`, rain asphalt `#1F2430`, sodium orange `#F59E0B`, hologram violet `#8B5CF6`.
- Night city: magenta and cyan neon on wet asphalt. Every cyberpunk figure uses the green key because magenta lives inside them.
- Lighting: Neon signage, rain reflections, hard coloured rim lights from two sides.
- Motifs: holographic signs, rain and puddles, hanging cables, vending machines, megablock towers.
- Atmosphere: Rain haze and steam vents; the city glows but never feels warm. (tint hue 300, strength 0.45)
- Quick Image Gen style: `cyberpunk`. Prompt fragments: rain-soaked neon megacity; magenta and cyan neon reflections; dense futuristic streets.
- Places: night market, rain alley, corporate lobby, server vault, rooftop pad, ripperdoc clinic.
- Enemies: corp enforcer (brute), street samurai (skirmisher), netrunner (caster), drone swarm (minion). Boss: chrome executive.
- Companions: fixer, ripperdoc.
- Green backdrop for: corp enforcer, street samurai, netrunner, drone swarm, fixer, ripperdoc, chrome executive.

### Space opera

- Palette: deep space navy `#0F1A33`, starlight white `#E8EEF7`, hull grey `#8A94A6`, thruster blue `#4FA3FF`, alert amber `#F2A93B`.
- Navy and clean hull greys; thruster blue for technology, amber only for alerts.
- Lighting: Cool panel light inside the ship, starlight and nebula glow through viewports.
- Motifs: viewports onto nebulae, cryo pods, bridge consoles, bulkhead doors, hydroponic green.
- Atmosphere: Quiet hum of a ship too big for its crew. Space beyond the glass is beautiful and indifferent. (tint hue 220, strength 0.35)
- Quick Image Gen style: `cinematic`. Prompt fragments: vast colony starship; nebula glow through viewports; clean navy and hull grey palette.
- Places: cryo bay, command bridge, hydroponics deck, observation dome, cargo hold, airlock corridor.
- Enemies: security android (brute), boarding marine (skirmisher), ship mind avatar (caster), void mite (minion). Boss: rogue captain.
- Companions: ship medic, pilot.

### Post-apocalypse

- Palette: ash dust `#B7A994`, rust `#8C4A2F`, bleached sky `#D9D4C7`, scrub olive `#6F7046`, warning red `#B23A2A`.
- Sun-bleached and dusty. Rust and olive ground the frame; warning red marks danger only.
- Lighting: Hazy pale sun through falling ash, long dust-softened shadows.
- Motifs: dry wells, rusted vehicles, gas masks, broken wind turbines, scrap barricades.
- Atmosphere: Grey ash falling like slow snow; water is the most precious colour in the frame. (tint hue 30, strength 0.5)
- Quick Image Gen style: `cinematic`. Prompt fragments: ash-covered wasteland; pale hazy sun; dusty rust and olive palette.
- Places: ashfall road, dry well town, overpass ruin, scrap fort, dead orchard, dust flats.
- Enemies: raider (skirmisher), scrap brute (brute), ash hound (minion), ash preacher (caster). Boss: water baron.
- Companions: well digger, scavenger.

### Noir detective

- Palette: ink black `#141414`, rain silver `#A7AEB5`, venetian gold `#C9A24A`, smoke grey `#5E6266`, lipstick red `#A3202A`.
- Near monochrome. Gold lamplight and one red accent per frame at most.
- Lighting: Hard light through venetian blinds, streetlamps in rain, deep contrast.
- Motifs: venetian blinds, fedoras and trench coats, neon diner signs, rain on glass, typewriters.
- Atmosphere: 1940s city at night, cigarette smoke and rain; every room has a secret. (tint hue 210, strength 0.55)
- Quick Image Gen style: `filmnoir`. Prompt fragments: 1940s rain-soaked city; hard venetian blind shadows; near monochrome with gold lamplight.
- Places: detective office, rain street, jazz club, waterfront pier, police precinct, penthouse.
- Enemies: mob heavy (brute), hitman (skirmisher), crooked cop (minion), blackmailer (caster). Boss: crime boss.
- Companions: reporter, informant.

### Weird west

- Palette: desert ochre `#C98B4B`, bone white `#E9DFC9`, gunmetal `#4A4F57`, sunset crimson `#B5402F`, sagebrush `#8A9670`.
- Sun-baked ochre by day, crimson sunsets, gunmetal nights with pale ghost-light accents.
- Lighting: Blood-orange sunset, oil lamps in carriages, pale ghost lights on the horizon.
- Motifs: steam locomotives, saloon doors, bleached skulls, telegraph poles, ghost lights.
- Atmosphere: Heat shimmer and dust devils; the dead do not stay quiet out here. (tint hue 25, strength 0.45)
- Quick Image Gen style: `darkfantasy`. Prompt fragments: haunted frontier desert; blood-orange sunset; ochre and gunmetal palette.
- Places: train carriage, desert station, ghost town, canyon trestle, saloon, chapel graveyard.
- Enemies: revenant gunslinger (skirmisher), bone coyote (minion), tonic preacher (caster), mine horror (brute). Boss: dead conductor.
- Companions: bounty hunter, telegraph operator.

### Pirate seas

- Palette: tropical teal `#1E8A8A`, sailcloth cream `#EADFC8`, tar black `#222222`, doubloon gold `#D4A437`, coral red `#D9583B`.
- Teal water and cream sails; gold and coral for treasure and flags.
- Lighting: Bright tropical sun with sparkling water, or green-grey storm light.
- Motifs: tall ships and rigging, treasure charts, cannons, lagoons, skull flags.
- Atmosphere: Salt spray and wind; the sea is a character and changes mood fast. (tint hue 190, strength 0.35)
- Quick Image Gen style: `fantasy`. Prompt fragments: age of sail pirate adventure; sparkling tropical sea; teal and sailcloth cream palette.
- Places: ship deck, captains cabin, smugglers cove, storm sea, port tavern, reef lagoon.
- Enemies: mutineer (minion), drowned bosun (brute), sea witch (caster), corsair (skirmisher). Boss: rival captain.
- Companions: navigator, ship cook.

### Steampunk

- Palette: brass `#B8862B`, copper `#B0603A`, soot `#2E2A26`, gaslight cream `#F1E3C0`, verdigris `#4E8C7A`.
- Brass and copper on soot; verdigris adds a cool counterpoint.
- Lighting: Gaslight, furnace glow and smoggy daylight through iron-framed glass.
- Motifs: gears and clockwork, airships, copper pipes, clock towers, pressure gauges.
- Atmosphere: Steam, smog and ticking; everything is riveted and slightly overbuilt. (tint hue 35, strength 0.4)
- Quick Image Gen style: `steampunk`. Prompt fragments: Victorian steampunk city; brass and copper machinery; gaslight and steam.
- Places: airship dock, clockwork workshop, foundry floor, chimney rooftops, exhibition hall, underground rail.
- Enemies: clockwork sentry (brute), sky pirate (skirmisher), mad inventor (caster), brass spider (minion). Boss: iron baron.
- Companions: airship mechanic, inventor.

### Urban fantasy

- Palette: city night blue `#1E2A4A`, streetlight amber `#F0A93C`, fae violet `#9B6BD6`, wet brick `#7A3E32`, glamour silver `#C9CED6`.
- Modern city blues and amber streetlight; fae violet marks the hidden world. Fae figures use the green key.
- Lighting: Streetlights, shop signs and soft violet glamour light from hidden things.
- Motifs: subway tiles, hidden markets, graffiti runes, fire escapes, iron horseshoes.
- Atmosphere: An ordinary modern city with a second city folded inside it. (tint hue 265, strength 0.35)
- Quick Image Gen style: `digitalart`. Prompt fragments: modern city with hidden magic; amber streetlight and violet glamour glow; night blue palette.
- Places: subway platform, goblin market, rooftop garden, occult bookshop, midnight laundrette, city park.
- Enemies: fae courtier (caster), werewolf bouncer (brute), vampire broker (skirmisher), pixie swarm (minion). Boss: unseelie landlord.
- Companions: witch barista, night cabbie.
- Green backdrop for: fae courtier, pixie swarm, unseelie landlord.

### Wuxia

- Palette: jade `#3E9C78`, ink black `#1D1D1D`, rice paper `#EFE6D2`, vermilion `#C8412D`, mist blue `#9DB4C0`.
- Jade and mist blue on rice paper; vermilion for lacquer, seals and blood-free action.
- Lighting: Morning mist with soft diffused sun, lantern-lit dusk in courtyards.
- Motifs: stone stairways, pagodas, bamboo, scrolls and seals, plum blossom.
- Atmosphere: Mist between mountains; movement suggested by fluttering sleeves and falling petals. (tint hue 150, strength 0.35)
- Quick Image Gen style: `anime`. Prompt fragments: misty wuxia mountains; jade and vermilion palette; ink wash atmosphere.
- Places: jade stair, bamboo grove, tea house, cliff monastery, river ferry, sect courtyard.
- Enemies: sect disciple (minion), masked assassin (skirmisher), poison master (caster), iron monk (brute). Boss: sect master.
- Companions: wandering swordswoman, apothecary.

### Survival wilderness

- Palette: pine green `#2F5D3A`, granite `#8C8C86`, glacier blue `#A9D3E0`, campfire orange `#E07B2E`, birch white `#E8E4DA`.
- Pine and granite with glacier blue; campfire orange is warmth and safety.
- Lighting: Cold dawn light, campfire pools at night, flat grey storm light.
- Motifs: pine forests, rivers and rapids, log cabins, snow and tracks, campfires.
- Atmosphere: Breath fogging in cold air; nature is beautiful and does not care. (tint hue 120, strength 0.3)
- Quick Image Gen style: `cinematic`. Prompt fragments: vast northern wilderness; cold clear light; pine green and granite palette.
- Places: crash site, river crossing, ranger cabin, snow pass, cave shelter, lake shore.
- Enemies: wolf pack (minion), grizzly (brute), poacher (skirmisher), hollow stag (caster). Boss: storm bear.
- Companions: park ranger, survivalist.

### Heist caper

- Palette: vault steel `#7D8794`, champagne gold `#D9B76A`, velvet black `#18161C`, laser red `#E23A3A`, museum marble `#E6E1D8`.
- Glamorous and clean: marble, steel and champagne gold; laser red is danger.
- Lighting: Gallery spotlights, laser grids and glamorous night-time city light.
- Motifs: vault doors, glass display cases, blueprints, chandeliers, laser grids.
- Atmosphere: Slick and stylish; every room is a puzzle with an exit. (tint hue 45, strength 0.3)
- Quick Image Gen style: `cinematic`. Prompt fragments: glamorous modern heist; spotlit marble and steel; champagne gold accents.
- Places: glass vault, gala ballroom, security room, rooftop entry, getaway garage, planning den.
- Enemies: security guard (minion), investigator (caster), bodyguard (brute), rival thief (skirmisher). Boss: collector.
- Companions: safecracker, hacker.

### Cosy mystery

- Palette: clotted cream `#F3EAD7`, sage `#9CAF88`, jam red `#B8443A`, honey `#E3B55A`, cottage brick `#A0624A`.
- Soft cream and sage with jam red and honey; never truly dark, even at night.
- Lighting: Soft English afternoon light, warm teatime lamps, gentle dusk.
- Motifs: village fetes, prize marrows, teapots and bunting, hedgerows, village halls.
- Atmosphere: Bunting, birdsong and a body in the marrow tent. Danger is polite and nothing is ever gory. (tint hue 95, strength 0.25)
- Quick Image Gen style: `pastel`. Prompt fragments: cosy English village; soft afternoon light; cream and sage palette with bunting.
- Places: wren cottage, marrow tent, village hall, vicarage garden, tea shop, churchyard.
- Enemies: rival gardener (skirmisher), nosy neighbour (minion), crooked solicitor (caster), angry goose (brute). Boss: fete chair.
- Companions: village constable, retired teacher.

## Battle supplement

- Companion portraits and boss sprites keep the head inside the top 45 per cent so the 64 px medallion crop reads.
- Silhouette first: each enemy and companion must read as a shape at 64 px.
- Combat poses may widen the figure (safe box 0.12 to 0.88) but still never touch the frame edge.
- No effects are painted into any picture: hit sparks, status and intent are UI overlays and Catline icons.
- No blood or wounds; struck poses show impact through posture only.
- Elites reuse their base archetype sprite with the elite frame; only bosses get their own picture.
- Backdrops carry arena tags (cover, high-ground, narrow, hazard-fire) for situational cards.

## Kittyless and Calico

- Kittyless: Only the mode emblem carries a cat. Every other stock picture is cat-free, so Kittyless needs one extra picture: emblem-mode-plain.
- Calico Dark: Deep warm table, light ink: pictures keep warm darks so they sit on the table without a halo.
- Calico Light: Cream paper pages: cut-outs are checked on light pages for magenta or green fringe.
- Accent Profiles: Ginger, Mint Glass (pale) and Plum Wine (dark) frames must all read against every picture; no picture relies on the frame colour.
- Mood frames: calm hairline, pleased accent ring, worried dashed, grim double ring, shocked notched. Ending seals: death black ribbon, broken torn ribbon.

## Catalogue at a glance

268 rows: 216 base pictures and 52 battle supplement pictures.

| Kind | Rows |
| --- | --- |
| gm-sprite | 24 |
| background | 96 |
| archetype-sprite | 64 |
| cover | 12 |
| ending-plate | 8 |
| emblem-art | 12 |
| companion-portrait | 32 |
| boss-sprite | 16 |
| gm-combat-pose | 4 |

Bundled core: 19 files, about 0.82 MB against a 1.2 MB budget (ceiling with per-file caps 1.17 MB). Sizes are measured from the A5 trial: scenes WebP quality 78, sprites quality 90.

## Decisions to confirm

- 8.8 says three threats and one ally per genre; 7.2.1, 14.6.1 and 8.20.6 say four enemy archetypes. The catalogue follows four enemies; allies arrive as the 32 companion portraits.
- Only the mode emblem carries a cat; empty states are cat-free so Kittyless needs no extra pictures beyond emblem-mode-plain.
- Core GM expressions picked as neutral, pleased, worried and grim.
- Core background families mapped to high fantasy, gothic horror, space opera, urban fantasy, survival, pirate seas, cosy mystery and post-apocalypse.
- The three emblems go through the Stage 3 cut-out as well as the 88 stock sprites.
- Landscape 1536x1024 generation works through the helper (A5, P4-03) when no reference is attached and the action is generate.
- Elites have no picture of their own; they reuse the base archetype sprite with an elite frame.
- No GM portrait is attached to any non-GM row: in A5 an attached Beau gave all seven other men his face. Their house style comes from the written prompt.
- Bella rows reference Bella's reference image, candidate D from A3, approved on 2026-12-09.
- Beau canon pinned from his original picture: dark chocolate-brown hair and a slightly crooked bow tie. The A6 brief asked for light-brown hair and a symmetrical bow tie, which the original does not show; confirm which wins.
- gm-beau-neutral is now a Stage 2 edit from his original portrait (A5 showed Stage 1 dropped his glove), so the base 216 split is 193 Stage 1 and 23 Stage 2 rather than 194 and 22.
- Cut-out rows use Sunburst only; Flare stays on opaque pictures (A5: Flare ignored the key backdrop on 2 of 4 sprites).
