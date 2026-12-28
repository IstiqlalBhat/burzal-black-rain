# Credits

## Third-party code (Unity project `unity/Burzal`)
- **URP Volumetric Fog** (`com.cqf.urpvolumetricfog` 0.5.91) (c) 2024-2026 Cristian Qiu - https://github.com/CristianQiu/Unity-URP-Volumetric-Light - MIT licence. Added as a git package (`Packages/manifest.json`); provides the volumetric haze and sun shafts on the PC tier. (Since look pass C its renderer feature is deactivated; haze and sun shafts come from the project's own BurzalAtmosphere pass. The package is still installed.)
- **Unity Shader Graph samples** (`com.unity.shadergraph` 17.2.0, "Production Ready Shaders" / common sample textures) (c) Unity Technologies ApS - Unity Companion License (https://unity.com/legal/licenses/unity-companion-license). Four textures copied to `Assets/Burzal/Art/Water/` for the stream (pass 17): `T_Water_Ripple_N.png` (`puddle_norm.png`, the ripple normal map of Unity's own WaterStream sample), `T_Water_Foam.png` (`foam_detail_tiling.png`), `T_Water_Caustics.png` (`water_caustics.png`), `T_Water_PhaseNoise.tga` (`SmallNoiseMask.tga`).
- **Steam Audio 4.8.1** (Valve Corporation) - Apache License 2.0 - https://github.com/ValveSoftware/steam-audio - Provides binaural rendering for Headphones 3D. The Unity plugin in `unity/Burzal/Assets/Plugins/SteamAudio/` includes libraries for Windows x64, Android ARM and iOS, along with `LICENSE.md` and `THIRDPARTY.md`.
- **NVIDIA Reflex** (Reflex SDK, PC Latency stats) and **NVAPI** R620 (c) 2024 NVIDIA Corporation & affiliates - NVIDIA SDK licence / MIT licence - https://github.com/NVIDIA-RTX/REFLEX, https://github.com/NVIDIA/nvapi - the menu's NVIDIA REFLEX LOW LATENCY option (GeForce graphics cards, Windows). NVAPI is linked into `HPRtx.dll`.
- **AMD FidelityFX Super Resolution 2** (c) Advanced Micro Devices, Inc. - MIT licence - through Unity's built-in AMD module (`com.unity.modules.amd`) - the menu's AMD FSR 2 option (Windows PCs, every graphics card).
- **Opus (libopus 1.5.2)** Copyright 2001-2023 Xiph.Org, Skype Limited, Octasic, Jean-Marc Valin, Timothy B. Terriberry, CSIRO, Gregory Maxwell, Mark Borgerding, Erik de Castro Lopo, Mozilla, Amazon - BSD 3-Clause licence (below) - https://opus-codec.org - the voice call's codec, built from Xiph.Org's release for Windows x64 and Android arm64 as `hpopus` (`unity/Burzal/Assets/Plugins/HPOpus/`, licence beside it: `COPYING.txt`). Opus is subject to the royalty-free patent licences listed at https://opus-codec.org/license/.
- **Concentus 2.2.2** Copyright Logan Stromberg and Skype Limited, Xiph.Org Foundation, CSIRO, Microsoft Corporation, Jean-Marc Valin, Gregory Maxwell, Mark Borgerding, Timothy B. Terriberry - BSD 3-Clause licence (below) - https://github.com/lostromb/concentus - the C# port of Opus: the voice call's fallback codec and its resampler (`unity/Burzal/Assets/Plugins/Concentus/`, licence beside it: `LICENSE.txt`).
- **Mono.Nat 3.0.4** Copyright (C) 2006 Alan McGovern, (C) 2007 Ben Motmans, (C) 2013 Nicholas Terry - MIT licence (below) - https://github.com/mono/Mono.Nat (NuGet package `Mono.Nat` 3.0.4, `lib/netstandard2.0`) - the HOST page's optional ROUTER PORT (UPnP / NAT-PMP port forwarding, off by default) (`unity/Burzal/Assets/Plugins/MonoNat/`, licence beside it: `LICENSE.md`).
- NVIDIA, GeForce and Reflex are trademarks and/or registered trademarks of NVIDIA Corporation. AMD and FidelityFX are trademarks of Advanced Micro Devices, Inc.

### The BSD 3-Clause licence of Opus and Concentus
Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:
- Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
- Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.
- Neither the name of Internet Society, IETF or IETF Trust, nor the names of specific contributors, may be used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

### The MIT licence of Mono.Nat
Copyright (C) 2006 Alan McGovern, Copyright (C) 2007 Ben Motmans, Copyright (C) 2013 Nicholas Terry

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## Poly Haven models (https://polyhaven.com) - all CC0
| Used for | Poly Haven id | Authors |
|---|---|---|
| Fir trees | `fir_tree_01` | Rob Tuytel, Rico Cilliers |
| Pine trees | `pine_tree_01` | Rob Tuytel, Rico Cilliers |
| Supply crate (`SM_Crate_Supply`) | `wooden_military_crate` | Prabhjinder Singh |
| Barrels (`SM_Barrel_01`, `SM_Barrel_02`) | `Barrel_01`, `Barrel_02` | Jorge Camacho |
| Wooden crate (`SM_Wooden_Crate_01`) | `wooden_crate_01` | James Ray Cock |
| Tyre (`SM_Old_Tyre`) | `old_tyre` | MP |
| Concrete barrier (`SM_Concrete_Road_Barrier`) | `concrete_road_barrier` | Amal Kumar |
| Covered car (`SM_Covered_Car`) | `covered_car` | MP |
| Lookout platform (`SM_Lookout_Platform`, assembled from pier pieces) | `modular_wooden_pier` | Rico Cilliers |
| Fern | `fern_02` | Rob Tuytel, Rico Cilliers |
| Grass | `grass_medium_02` | Rico Cilliers |
| Nettle | `nettle_plant` | Rob Tuytel, Rico Cilliers |
| Weed | `weed_plant_02` | Rob Tuytel, Rico Cilliers |
| Chain-link fence (`SM_Chainlink_Fence`, `SM_Chainlink_Corner_Post`, assembled from kit pieces) | `modular_chainlink_fence` | James Ray Cock, Amal Kumar |
| Tree stumps (`SM_Tree_Stump_A`, `SM_Tree_Stump_B`) | `tree_stump_01`, `tree_stump_02` | Rob Tuytel |
| Dead trunk (`SM_Dead_Trunk`) | `dead_tree_trunk_02` | Jenelle van Heerden, Rico Cilliers |
| Wooden crate (`SM_Wooden_Crate_02`) | `wooden_crate_02` | James Ray Cock, Jurita Burger |
| Jerrycan (`SM_Jerrycan`) | `metal_jerrycan` | Sean Buckley |
| Generator (`SM_Generator`) | `portable_generator` | James Ray Cock |
| Mud ground texture | `brown_mud_leaves_01` (texture) | Rob Tuytel |
| KUNG post interior: barrel stove (`SM_Kung_Post` furniture atlas) | `barrel_stove` | MP |
| KUNG post interior: table | `WoodenTable_03` | Gabriel Radić |
| KUNG post interior: bench | `painted_wooden_bench` | Kirill Sannikov |
| KUNG post interior: cabinet | `painted_wooden_cabinet` | Kirill Sannikov |
| KUNG post interior: chair (lying) | `painted_wooden_chair_01` | Kuutti Siitonen |
| KUNG post interior: radio set | `vintage_radio_transceiver` | Mateusz Sadek |
| KUNG post interior: clipboard | `clipboard` | ProgrammerOnCoffee |
| KUNG post interior: binder | `binder_notebook` | DaDrood |
| KUNG post interior: rubber boots | `rubber_boots` | L |
| KUNG post interior: rusted can | `can_rusted` | Rahul Chaudhary |
| KUNG post exterior decay (pass 29 round 2): rust spots with their runs | `green_metal_rust` (texture) | Rob Tuytel |
| KUNG post exterior decay: rust under flaked paint and along the bottom edge | `rust_coarse_01` (texture) | Dimitrios Savva, Rico Cilliers |
| Pitted metal on the wrecks, command post, containers and roadside barriers | `rust_coarse_01` (albedo, normal and roughness) | Dimitrios Savva, Rico Cilliers |
| KUNG post exterior decay: lichen crusts | `lichen_rock` (texture) | Rico Cilliers |
| KUNG post exterior decay: moss cushions at the berm line | `mossy_rock` (texture) | Rob Tuytel |
| Terrain layer: forest floor, needle litter | `forrest_ground_03` (texture) | Rob Tuytel |
| Terrain layer: moss ground with twigs | `forest_leaves_02` (texture) | Rob Tuytel |
| Terrain layer: churned mud | `brown_mud_03` (texture) | Rob Tuytel |
| Terrain layer: stones in earth, stream bed | `brown_mud_rocks_01` (texture) | Rob Tuytel |
| Terrain sward overlay: grassy forest ground under and around the grass (pass 21) | `forrest_ground_01` (texture) | Rob Tuytel |
| Weathered wood on the crossing props (`SM_Guard_Hut`, `SM_Bridge_Abutment`, `SM_Bridge_Debris`, `SM_Border_Sign`, barrier posts) | `rough_wood` (texture) | Rob Tuytel |
| Rust on the vehicles and crossing props (`SM_Boom_Barrier`, `SM_Boom_Barrier_Down`, hut roof, straps and bolts) | `rust_coarse_01` (texture) | Dimitrios Savva, Rico Cilliers |
| Forest kit boulders | `boulder_01`, `namaqualand_boulder_03`, `namaqualand_boulder_06`, `rock_moss_set_01` | Rico Cilliers; Jenelle van Heerden, Dario Barresi; Greg Zaal, Jenelle van Heerden; Kless Gyzen |
| Forest kit small mossy rocks (`SM_Rock_Mossy_A..C`) | `rock_moss_set_02` | Kless Gyzen |
| Stones in the riverbed and along the road (`stone_river_a` and `stone_river_b`) | `rock_07`, `rock_09` | Jenelle van Heerden |
| Stones in the riverbed and along the road (`stone_river_c`) | `stone_01` | Dario Barresi, Rico Cilliers |
| Stones in the riverbed and along the road (`stone_river_d`) | [`namaqualand_rocks_01`](https://polyhaven.com/a/namaqualand_rocks_01) | Greg Zaal, Jenelle van Heerden |
| Bedrock outcrops (`SM_Outcrop_Wall_A`, `SM_Outcrop_Wall_B`, `SM_Outcrop_Ledge`, `SM_Outcrop_Hump`) | `namaqualand_cliff_02`, `rock_face_01`, `namaqualand_cliff_01`, `namaqualand_boulder_05` | Dario Barresi, Rico Cilliers; Dario Barresi; Jenelle van Heerden, Rico Cilliers; Jenelle van Heerden, Dario Barresi |
| Rock detail normal / roughness (`RockDetail_shared`) | `dark_rock_02` (texture) | Amal Kumar |
| Lichen overlay on the kit boulders | `mossy_rock` (texture) | Rob Tuytel |
| Young firs and fir boughs (`SM_YoungFir_A..C`, `SM_FirBough_A..C`) | `fir_sapling_medium` | Rob Tuytel, Rico Cilliers |
| Dead branches, stubs, fallen branches, twig clusters (`SM_DeadBranch_*`, `SM_BranchStub_*`, `SM_FallenBranch_*`, `SM_TwigCluster_*`) | `dry_branches_medium_01` | Rico Cilliers |
| Exposed roots (`SM_Root_A..C`) | `single_root`, `pine_roots` | Jenelle van Heerden; Rob Tuytel |
| Bark scatters (`SM_BarkScatter_A/B`) | `bark_debris_01` | Greg Zaal, Jenelle van Heerden |
| Shrubs and seedling (`SM_Shrub_A..C`, `SM_Seedling_A`) | `shrub_02`, `shrub_03` | Rico Cilliers |
| Ferns of the forest kit (`SM_Fern_D`, `SM_Fern_Tall`) | `fern_02` | Rob Tuytel, Rico Cilliers |
| Grass tussocks (`SM_Tussock_A/B`) | `grass_medium_01` | Rob Tuytel, Rico Cilliers |
| Moss clumps (`SM_MossClump_A/B`) | `moss_01` | Rob Tuytel |

The moss cap on the kit boulders and the moss-clump cushion use the scanned moss ground "Ground037" from ambientCG (https://ambientcg.com, CC0), already in `art/landscape/sky_ground/moss_carpet`.

The crossing props themselves (`SM_Log_Pile_A/B`, `SM_Boom_Barrier`, `SM_Boom_Barrier_Down`, `SM_Border_Sign`, `SM_Bridge_Abutment`, `SM_Bridge_Debris`, `SM_Guard_Hut`) are modelled for this project in Blender by script; the sign text is our own.

## Meshy
- First-person arms and the three drones: generated with Meshy.

## Sketchfab models (CC-BY 4.0)
- "SLR AR-15" by AlexFinsher - https://sketchfab.com/3d-models/slr-ar-15-429b6ef8516b46dca8992e78c4bf7a55 - the first-person rifle (split into upper, lower and magazine; its flip-up iron sights and red-dot sight removed; all manufacturer markings removed from the base colour, normal, roughness and occlusion maps; surface textures regenerated from the author's maps: darker finish, edge wear, dust, moisture). Since pass 27 the same meshes and textures are also the world model every fighter carries in third person (decimated LODs of 9.0k / 4.9k / 1.9k triangles, its own magazine for the reload).
- "M4 - FPS Weapon Animations Pack (v.1)" by BarcodeGames - https://sketchfab.com/3d-models/m4-fps-weapon-animations-pack-v1-662fc74dda2646cfb48fc610705768ef - the first-person arms rig and its animations (idle, reload, empty reload, draw, holster); the pack's own rifle is hidden. Weapon v3: the hand mesh is subdivided and displaced on the same skeleton, re-mapped into one atlas and re-textured (glove fabric, strap patch, skin, hair); the pack's glove and hand maps are the starting point.
- "Vortex Optics Spitfire 3x Prism" by dries.puype - https://sketchfab.com/3d-models/vortex-optics-spitfire-3x-prism-dd953cb17e2d4c8bad2c7af561c4dbce - the rifle scope (retaining cord, dust cap, lens stack and inner tube removed; scaled onto the rail; manufacturer and model markings removed from the base colour and normal maps; finish regenerated; our own glass and reticle).
- "Realistic Grass Pack For Games Free!" by Nicholas-3D - https://sketchfab.com/3d-models/realistic-grass-pack-for-games-free-9b958d613e9a44dbba580748e7a1789c - the grass clumps of the Gunfight map (eight of the nine clump meshes with their base colour and normal maps; meshes re-baked with wind / shading vertex data and scaled, textures unchanged). The model page carries a NoAI notice: it is used only as a game asset, never as training or generation input.
- "Realtime Grass" by mfhscoobydoo - https://sketchfab.com/3d-models/realtime-grass-07d38555cae844f7abdeace9d19c4777 - its top-down grass texture as the terrain layer under the grass drifts (darkened and toned; a height mask derived from it).
- Licence: https://creativecommons.org/licenses/by/4.0/
- Markings: removed in weapon v3 (SLR, SLR Rifleworks emblem, Radian Raptor + patent numbers, Daniel Defense, DD, Lancer, L5-AWM on the rifle; Vortex, Spitfire 3x and the Vortex emblem on the scope; the Trijicon MRO sight is no longer used). Generic marks kept: selector pictograms, calibre, round counts, dial numerals. The older rigs (`FP_Rig`, `FP_Rig_V2`) still use the unmodified textures and must not ship.
- "Wooden Fence Pack" by Kuutti Siitonen - https://sketchfab.com/3d-models/d1a3b375cbb247d39cab85fea4c17ac8 - plank fence panels and metal frame (`SM_Fence_Panel_Large`, `SM_Fence_Panel_Small`, `SM_Fence_Frame`; split into three props, scaled 1.3x).
- "Sandbag Barrier" by G4AGamingLabs - https://sketchfab.com/3d-models/593800671c8e45eca93b8b7c765c0f77 - sandbag wall (`SM_Sandbag_Wall`; triangle count reduced).
- "Sandbags Corner" by G4AGamingLabs - https://sketchfab.com/3d-models/6de05c8525cd4498b4f7f31e7a7c132a - sandbag corner (`SM_Sandbag_Corner`; triangle count reduced, scaled 1.7x).
- "5.56 Bullet & Casing Textured Free" by AMMediaGames - https://sketchfab.com/3d-models/a7300b610d38492b9f5af9243bdb2a58 - ejected cartridge casing (`SM_Casing_556`; casing only, reduced, textures 512 px).
- "Old decayed van wreck with garbage" by Оrрндп ЯТG (orphanrtg) - https://sketchfab.com/3d-models/4bdaf5ebd80644cf91960d398ffaf0f8 - rusted pickup wreck (`SM_Wreck_Pickup`; triangle count reduced, texture 2048 px).
- "Abandoned Car - Fiat 132" by ROH3D - https://sketchfab.com/3d-models/40ecf745664846bba3f7331b11cd99f8 - rusted sedan wreck (`SM_Wreck_Sedan`; scaled to metres, textures 2048 px).
- "Gaz" by lelkinbrain - https://sketchfab.com/3d-models/393730a2af3d408c86cd7fa967dda242 - flatbed truck (`SM_Truck_Flatbed`; parts joined into one object).
- "Abandoned soviet military body-van KUNG" by Mikhail Volkov (https://sketchfab.com/mgv) - https://sketchfab.com/3d-models/abandoned-soviet-military-body-van-kung-ed8dd9fe963347b1bedf3a46fc3aa42c - licensed under CC-BY 4.0. The enterable post building on both banks (`SM_Kung_Post`). Changes: the scanned ground cut away, a new box shell fitted onto the scan and the scan's colour, relief and occlusion baked onto it, scaled 1.08x, the photo's lighting removed, the paint shifted to faded olive green (its weathering kept), the wide rear door leaf opened, a side door and two windows cut, an interior, floor, stove pipe and sleepers added, weathering (moss, needles, rain streaks) baked in, reduced levels of detail.
- "U469" by buh (https://sketchfab.com/buh-late) - https://sketchfab.com/3d-models/u469-b5a9f983a5a143f2a6994e083ef2b867 - licensed under CC-BY 4.0. The UAZ-469 wreck in the roadside ditch on both banks (`SM_Wreck_UAZ`). Changes: glass and canvas top removed (bows and rags left), tyres flattened, rust, moss, needle litter and rain streaks baked over the author's maps into a new texture atlas, reduced levels of detail. The game adds loose needles and twigs on the bonnet, layered corrosion and damp paint reflections.
- "Salvaged rusty car [GAZ 21 | Raw scan]" by LeroyCake (https://sketchfab.com/leroycake) - https://sketchfab.com/3d-models/salvaged-rusty-car-gaz-21-raw-scan-786308c0c13643708e4bf26f30e91deb - licensed under CC-BY 4.0. The stripped GAZ-21 at the log landing on both banks (`SM_Wreck_GAZ21`). Changes: scaled to metres, the scanned ground and the surfaces spun across the window openings removed, spray-paint graffiti and leaves painted out, the photo's lighting removed, a floor pan and seat frames added, weathering baked in, reduced levels of detail. The game adds steering and wiper parts, lamp housings, loose debris on the bonnet, layered corrosion and damp paint reflections.

## ambientCG materials (https://ambientcg.com) - all CC0
| Used for | ambientCG id |
|---|---|
| Glove fabric weave (first-person arms atlas, weapon v3) | `Fabric061` |
| Glove leather grain (first-person arms atlas, weapon v3) | `Leather039` |
| Dust break-up on the rifle and scope textures (weapon v3) | `SurfaceImperfections014` |
| KUNG post: weave of the rotted camouflage-net rags (interior atlas, pass 29 round 2) | `Fabric061` |
| KUNG post: paint-flake break-up and water smudges (exterior decay, pass 29 round 2) | `SurfaceImperfections011` |

## Audio (round 2: 991 sounds, all from lossless recordings)

### Sonniss #GameAudioGDC bundles
Licence: Sonniss GDC bundle licence (royalty-free, commercial use incl. games, no attribution required;
the sounds may not be redistributed as sound effects). Source: https://sonniss.com/gameaudiogdc

Every shipped sound is cut from lossless (24-bit, 48 / 96 kHz) recordings of these 121 libraries:

- 344 Audio - Nuts And Bolts
- 344 Audio - Ultimate Chess SFX
- 3maze -  The Closet
- Airborne Sound - Office
- Alexander Kopeikin - Black Metal
- Alexander Kopeikin - Rocks
- Articulated Sounds - Human Male Breathe
- Articulated Sounds - Rustle Tones
- Articulated Sounds - Winter Forest Ambience
- Audiobeast - The London Warehouse Firearms Library
- Bart Kamski - Clicks & Switches
- BlueZone - Heavy Metal Impact Sound Effects
- Bluezone - Splash
- BlueZone - Wood Sound Effects
- Bluezone Corporation - Metal Debris
- BluezoneCorp - Forest Textures
- BluezoneCorp - Stone Impact
- Borg Sound - Bag Foley
- Coll Anderson - Battle Crowd
- Coll Anderson - Guns
- Coll Anderson - Metal Plate
- Detunized - AroundBridges
- Discover Oregon - Forest Meadow Birds
- Discover Oregon - Wind and Storms
- Double Trouble Audio - Flowing Water
- Double Trouble Audio - Junk and Debris
- Double Trouble Audio - Wood Impacts and Debris
- Dramatic Cat - SVD Dragunov
- Eiravaein Sound - Gravitas
- Eiravaein Sound - Latchlocker
- Fascinated Sound - Scene Shop Tool Box
- FLYSOUND - Mosin Nagant
- Fox Audio Post-Production - Countryside – Nature & Field
- Gamemaster Audio -  Bullet Impact Sounds
- Gamemaster Audio - Footstep and Foley Sounds
- Gamemaster Audio - Silenced Gun Sounds
- HERZ - Baltic quad surroundings
- InMotionAudio - Submerge
- InMotionAudio - Wood
- InspectorJ - UI - Mechanical
- InspectorJ - Wooden Fence Destruction
- Ivo Vicic - Mountain rivers and streams
- Ivo Vicic - Wind
- Ivo Vicic - Winter textures vol.1
- Jake Fielding - Sounds of Spain
- JC Audio - Breathing In Hell
- Joshua Reinhardt - Ultimate Bare Feet Expansion
- Joshua Reinhardt - Ultimate Cloth and Prop Collection
- Justsoundeffects - Forest Ambiences
- Justsoundeffects - Forests of Norway
- Justsoundeffects - Streams and Rivers
- Levan Nadashvili - Civilian Footsteps
- Levan Nadashvili - Soldier Footsteps
- Mattia Cellotto - Rocks Momentum
- Mechanical Wave - Foley Session 01
- Mechanical Wave - Rock Brick and Dirt
- Mechanical Wave - Toys
- Mindful Audio - Woodland Atmosphere
- Nick McMahan - Cascadia Flowing Water
- Olivier Girardot - Guns & Explosions
- Olivier Girardot - Hand Guns Sound Effects Pack
- Olivier Girardot - Natural Disasters
- PMSFX - Bullet Bys &Impacts
- PMSFX - Lethal Blow
- PMSFX - Rocky Impacts
- PMSFX - STEPS Dirt & Gravel
- PMSFX - STEPS Dry Grass & Shrubs
- Pole Position - Colt M1911A1 semi-automatic pistol
- Pole Position - Lynx 50 Cal Sniper Rifle
- Pole Position - Mauser Karabiner 98 kurz K98k bolt-action rifle
- Pole Position - Mosin-Nagant M38 bolt-action rifle
- Pole Position - Springfield 1903A3 bolt-action rifle
- Pole Position - The Indoor Gun Acoustics 2 Library
- Pole Position - The Metal Hit Sweeteners Library
- Pole Position - The Outdoor Gun Acoustics Library
- Pole Position - The Warfare 2 Library
- Pole Position - The Warfare Library
- Pole Position - Winter Forest Stream
- Pole Position Production -  Heckler & Koch HK416 5.56mm
- Pole Position Production -  Heckler & Koch MG4 5.56mm
- Pole Position Production - Enfield L86 LSW 5.56mm
- Pole Position Production - FAMAS G2 5.56mm
- Pole Position Production - Heckler & Koch G36C 5.56mm
- Pole Position Production - IMI Tavor TAR-21 5.56mm
- Pole Position Production - L110A2 LMG 5.56mm belt fed (FN MINIMI)
- Pole Position Production - M1918 Browning Automatic Rifle .30cal
- Pole Position Production - Remington 700 7.62x51mm
- Pole Position Production - The Grunts Library
- Pole Position Production - Various Gun Foley & Handling
- Red Libraries - Bodyfall
- Robert Cordova - Base
- Rock The Speakerbox - Hero
- RYK-Sounds - Footstep
- SculpTunes – Cartridges & Casings Shell
- ShapingWaves -  STETHOSCOPE
- SHhh! Listen SFX Libraries - Optometrist Equipment
- Sonic Bat - Videogame Foley Essentials Vol. II
- Sonocaine - The Rustle
- Sound Spark LLC – FOREST AMBIENCE 1 CENTRAL FLORIDA
- SoundBits - Drag & Slide
- Soundbox Library - Mountain Streams & Rivers Collection
- SoundMorph - INTERVENTION
- Soundrangers - Foley Elements Foliage
- Soundrangers - Foley Elements Rocks, Dirt And Stone
- Soundrangers - Hydrology Bubbles and Splashes
- Soundrangers - Hydrology Streams, Rivers And Lakes
- Sounds Visual - Footsteps on Leaves
- Spectravelers - Summer Mountains
- Stuart Duffield - Bullet SFX
- Studio 23 - Ultimate Footstep Collection
- Systematic-Sound - Sound Themes - Modern Cloth Foley 01
- Systematic-Sound - Sounds Of Nature – Flowing Water 01
- The Sound Pack Tree - Footstep Loops
- TheWorkRoom Audio Post - Cloths & Sponges Foley
- Tovusound - Edward – Foleyart Collection Add-On Extended Footsteps
- Watson Wu - Battle Rifles & Pistols
- Wav Junction Sound Effects - Footsteps
- Wav Junction Sound Effects - Rocks
- Wav Junction Sound Effects - Shotguns
- Wav Junction Sound Effects - Water
- Wav Junction Sound Effects - Zippers, Buckles & Clothing

### Freesound

None any more: round 2 replaced every Freesound preview (lossy) with lossless Sonniss recordings. No attribution lines are required.

### Black Rain remaster (2026-12-27)

The impacts, casings, foliage, stream, forest beds and most infected voices were rebuilt. New sources:

### The Free Firearm Sound Library (CC0)

Ben Jaszczak, Brian Nelson, Kevin Heras and Matthew Nanney / Still North Media. https://opengameart.org/content/the-free-firearm-sound-library
Raw 192 kHz multi-microphone recordings: AR-15 5.56x45, Tikka T3 .30-06, Savage 10 and M1917. CC0: no credit required, given with thanks.

### Sonniss #GameAudioGDC (royalty-free, commercial use; not to be redistributed as sound effects)

Added to the list of libraries in this document: BlueZone - Heavy Metal Impact Sound Effects; Gamemaster Audio - Bullet Impact Sounds; Gamemaster Audio - Guns, Bullets and Explosions; Justsoundeffects - Forests of Norway; PMSFX - Bullet Bys & Impacts; Pole Position - The Metal Hit Sweeteners Library; Pole Position - Winter Forest Stream; Alexander Kopeikin - Black Metal; Coll Anderson - Metal Plate; Coll Anderson - Monster Zombie Vocal; Double Trouble Audio - Flowing Water; Justsoundeffects - Steampunk Gadgets; Mindful Audio - Woodland Atmosphere; Olivier Girardot - Hand Guns Sound Effects Pack; Soundbox Library - Mountain Streams & Rivers Collection; Spectravelers - Summer Mountains; Systematic-Sound - Sounds Of Nature - Flowing Water 01; Wav Junction Sound Effects - Rivers & Streams; InMotionAudio - Submerge; Mechanical Wave - Torturing Metal; RDGSFX002 - Creatures; RDGSFX008 - The Metal Shelf; Sounds Great - Orc Creature Library; Sound Spark LLC - Metal Hits, Scrapes and Squeaks; SoundBits - Just Impacts - Extension II; SoundBits - The Blacksmith; Sonocaine - The Rustle; Sound Ex Machina - Water Flow; SoundHolder - Water Flow; Soundopolis - Natures Fury: Wind 01; The Sound Keeper - New Zealand North Island Ambience; Pole Position - The Indoor Gun Acoustics Library; Pole Position - The Indoor Gun Acoustics 2 Library; Pole Position - The Outdoor Gun Acoustics Library; 344 Audio - Flesh, Bones & Gore; DsoundE - House of Horrors - Complete Pack; SoundHolder -  Bunkers; Joshua Reinhardt - Ultimate Bare Feet Expansion; SoundBits - Unsettling Creaks and Squeaks – Extension I; SoundBits - Unsettling Creaks and Squeaks; Creative Audio Pool - MOTHERLAND ETHIOPIA; Gregor Quendel - Designed Plastic; Pole Position - Hammerli 280 22LR; Levan Nadashvili - Civilian Footsteps; MatiasMacSD - INFECTED ZONE; Articulated Sounds - Rustle Tones.

### Generated with ElevenLabs Sound Effects

Some impacts, water contacts, casings, small foley and infected voices were generated with ElevenLabs (paid Starter plan, which allows commercial use) and then edited. No Sonniss recording was given to ElevenLabs.

### Own

- Synthesized for Burzal (UI stingers only): ui_match_end_00.wav, ui_round_lose_00.wav, ui_round_start_00.wav, ui_round_win_00.wav.
## Made in the project (no third-party source) - weapon v5 gun feel
- Bullet-hole / impact atlas (`Generated/Gunplay/Feel/T_Impacts_*`: bark, sawn wood, metal hole and dent, plastic, concrete, rock, forest floor, moss, mud, gravel, sandbag), impact dust / smoke / chip / splinter / needle textures and the three muzzle-flash shapes: generated procedurally by `GunfightFeel.cs`.
- Sounds `Audio/gen_*.wav` (casing tinks on hard / wood / soft ground, casing into water, bolt-lock click, body hit): synthesized by `GunfightFeel.cs`; `gen_shot_0..2` are pre-mixes of the project's own `dry_shot_mech / crack / body`.

## Bolt-action rifle (pass 18) - CC-BY 4.0, Sketchfab
- "FN SPR A3G" by 8sianDude (https://sketchfab.com/haoliu95) - https://sketchfab.com/3d-models/fn-spr-a3g-9931c4b26dab4a878cdff7989731d25b - licensed under CC-BY 4.0 (http://creativecommons.org/licenses/by/4.0/). The bolt-action rifle, its scope and their texture sets are based on this work. Changes: re-scaled to a 7.62x51 cartridge, split into moving parts (bolt, bolt body, trigger, turrets), manufacturer marks and the serial number removed from every map, stock recoloured (olive to black, pebbled finish added), scope turned into a fixed-power one (objective bell slimmed, zoom lever and numerals removed, even anodised finish), detachable magazine replaced by a hinged floorplate, new texture packing, a reduced LOD.
- Made in the project (no third-party source): floorplate bottom metal, follower, sunshade, flip caps, lens discs, bipod, sling and swivels, the 7.62x51 round and fired case, the "Kit" trim atlas, the 11 first-person clips (keyed by script in Unity).

## Movement, animation, death (pass 22)
### Motion capture (operator locomotion: walk, jog, sprint, sidestep, backward, turn in place, ready idle)
- **CMU Graphics Lab Motion Capture Database** - mocap.cs.cmu.edu. "This data is free for use in research and commercial projects
  worldwide." Acknowledgment asked for by CMU: *The data used in this project was obtained from mocap.cs.cmu.edu. The database was
  created with funding from NSF EIA-0196217.*
  Used in the 2010 MotionBuilder-friendly BVH conversion by Bruce Hahne (cgspeed.com; "no additional restrictions"), fetched from the
  mirror https://github.com/una-dinosauria/cmu-mocap. Trials in the game: 127_07, 127_08 (run), 35_17, 09_01 (run/jog), 91_17 (quick
  walk), 139_14 (sneak sideways), 69_16, 69_18 (turn in place); 78_30 (defensive side to side) is imported but no longer played (Phase 2).
- **100STYLE dataset** - Ian Mason, Sebastian Starke, Taku Komura: "Real-Time Style Modelling of Human Locomotion via Feature-Wise
  Transformations and Local Motion Phases", 2022. https://doi.org/10.5281/zenodo.8127870 - **CC BY 4.0** (credit required).
  Styles used: Swat (backward walk, backward run, forward walk, idle). Changes made: single strides cut out, re-targeted to the
  operator through Unity's Humanoid system, played in place.

### Already credited elsewhere (unchanged, still in use)
- Animation takes from "Game Ready Military Character" by Pure Gamer Studios (Sketchfab) - licensed under CC-BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Changes: motion only, retargeted and edited.
- Animation takes from "Modern Army Soldier with +24 pro Animations" by abdlilah ben - https://sketchfab.com/3d-models/modern-army-soldier-with-24-pro-animations-37566d930fa7404f87847b7fca8dca97 - licensed under CC-BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Changes: motion only, retargeted and edited.

### Made in the project (no outside source)
- Blood decal atlas, blood mist / droplet particle textures, the ragdoll set-up, all code.

## The soldier (pass 27: the body of every fighter - the bot, the player's own body and hit volume)
### Model
- **Meshy** generation "G1" (face + helmet); the 1.27 M-triangle source is kept untouched in `art/source/`. Made in the project from it: the clean deforming mesh
  (LOD0 36.5 k tris, LOD1-3 15 k / 8 k / 3 k), the baked PBR sets (body 2K, gear), the gloves and knee pads, the two colourways, the rig.
### Motion capture (locomotion: low-ready walk / jog / sprint / back, aimed walk and run in four directions, crouched walk and run in four
### directions, idles, crawl; stance changes and starts / stops / pivots imported for later use)
- **ACCAD Open Motion Project** - The Ohio State University, Advanced Computing Center for the Arts and Design,
  https://accad.osu.edu/research/motion-lab/system-data - "Open Motion Project by ACCAD/The Ohio State University is licensed under a
  Creative Commons Attribution 3.0 Unported License" (https://creativecommons.org/licenses/by/3.0/). Sets: Male 1, Male 2 (BVH).
  Changes: takes cut, cleaned (loops closed, strides scaled, feet planted, legs mirrored), retargeted, re-timed; played through Unity's
  Humanoid system.
- **100STYLE dataset** (see pass 22 above, CC BY 4.0): styles Swat (aimed walk / run in four directions, idle) and Crouched (crouched walk /
  run in four directions, made a lower combat crouch). Changes: as ACCAD.
- **CMU Graphics Lab Motion Capture Database** (see pass 22 above): the turns in place (69_16, 69_18) still play on the soldier.

## Typefaces (pass 26 UI: embedded as TextMesh Pro SDF atlases; the TTF files ship with the game)

All three families are licensed under the **SIL Open Font License 1.1** (OFL): free to use, embed and bundle with commercial
software; the font files may not be sold on their own; the licence text travels with them.
Rendering glyphs into an atlas does not modify the fonts. No Reserved Font Name is used by the game.

| Family | Files used | Copyright | Source (fetched 2026-11-14, `burzal-asset-fetch/0.1`) |
|---|---|---|---|
| Barlow Condensed | BarlowCondensed-Medium, -SemiBold, -Bold (Light, Regular, ExtraBold fetched, unused) | Copyright 2017 The Barlow Project Authors (https://github.com/jpt/barlow); designer Jeremy Tribby | https://github.com/google/fonts/tree/main/ofl/barlowcondensed |
| Barlow Semi Condensed | BarlowSemiCondensed-Regular (Medium, SemiBold fetched) | Copyright 2017 The Barlow Project Authors | https://github.com/google/fonts/tree/main/ofl/barlowsemicondensed |
| IBM Plex Mono | IBMPlexMono-Medium (Regular, SemiBold fetched) | Copyright 2017 IBM Corp., Reserved Font Name "Plex"; designer Mike Abbink with Bold Monday | https://github.com/google/fonts/tree/main/ofl/ibmplexmono |

## Icons, maps, UI shader (pass 26)

- Icons: drawn for Burzal in this pass (vector primitives, SDF atlas built in code). Own work.
- Survey maps (contours, the crossing): generated from `HPTopo` in code. Own work.
- `Burzal/UI SDF` shader: own work; its masking / gamma lines follow Unity's built-in UI-Default and TextMesh Pro's mobile SDF shader
  (Unity Companion License, part of the engine packages in use).

## Soldier motion capture from Mixamo (pass 38: the body of every fighter - the bot, the player's own body, a remote opponent)

- **Mixamo** (Adobe, https://www.mixamo.com), downloaded 2026-11-16 (Y Bot
  skeleton, FBX for Unity, without skin, 30 fps, no keyframe reduction, root motion kept). Mixamo's terms allow the animations to be used
  in games and other projects, commercial included, with no credit required; the **raw files may not be redistributed** on their own -
  they stay in `art/source/mixamo/` and `unity/Burzal/Assets/Burzal/Art/Mixamo38/Raw/` (both git-ignored); the game uses the clips
  imported, retargeted to SK_Soldier27 through the humanoid avatar and re-timed (`Generated/Mixamo38/Clips/*.anim`).
- Used: the **Pro Rifle Pack** (49: rifle idles standing / kneeling, aimed and low; walk, run, sprint and crouched walk in eight
  directions; turns in place 90 deg standing and kneeling; jump up / loop / down; six deaths), the **Basic Shooter Pack** (the standing
  reload) and single takes: turns in place 45 / 180 deg standing and kneeling, starts and stops with a rifle, the rifle kneel family
  (stand <-> kneel <-> prone), prone idle / crawl forward and back / turns / reload / firing / death, crouched reload, hard landing,
  vault over an obstacle (one hand), step over, running slide, rifle hit reactions and small hit reactions by side, running death.
  Downloaded, not used yet: the Shooter Pack, crouch to prone (aimed), prone to crouch, kneel idle, aim to kneel, rifle down / up to
  aim, walking / running reloads, crouched fire, prone hit, rifle idle looking around, walk-then-turn, running jump.
- Changes: retargeted (humanoid), root motion read for speeds and turns and discarded at run time, clips mirrored for missing sides
  (death from the left, stops on the right foot), re-timed to the game's stance table and the M4's reload beats, IK for the hands on the
  rifle and the feet on the ground.

## Black Rain: the infected (motion capture and sound credits)
     unity/Burzal/Assets/Burzal/Sound/BlackRain/LICENSES.md, tools/black_rain/work/newkinds/motion/LICENSES.md -->
- Motion capture: CMU Graphics Lab Motion Capture Database (mocap.cs.cmu.edu), created with funding from NSF EIA-0196217; BVH conversion by Bruce Hahne (cgspeed). Used, retargeted and edited, in the new infected kinds' clips.
- The infected's sounds (CC-BY 3.0 sources; every other source is CC0 or the game's own, listed in `unity/Burzal/Assets/Burzal/Sound/BlackRain/LICENSES.md`):
  - "Horror Sound Effects Library" by Little Robot Sound Factory (https://opengameart.org/content/horror-sound-effects-library), licensed CC-BY 3.0 (https://creativecommons.org/licenses/by/3.0/); modified (cut, pitched, filtered, layered, level-matched). Author's requested credit: Attribute Little Robot Sound Factory, and provide this link where possible: www.littlerobotsoundfactory.com
  - "Footsteps on different surfaces" by congusbongus (https://opengameart.org/content/footsteps-on-different-surfaces), licensed CC-BY 3.0 (https://creativecommons.org/licenses/by/3.0/); modified (cut, pitched, filtered, layered, level-matched). Contains "footstep-grass.wav" by swuing (https://freesound.org/people/swuing/sounds/38874/), CC-BY 3.0 (https://creativecommons.org/licenses/by/3.0/).
