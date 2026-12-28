# Evrima Trailguide 1.30.1 — Wounds, stamina and aging

**[Download the Windows installer](https://github.com/roid-apps/Evrima-Trailguide/releases/download/v1.30.1/EvrimaTrailguide-Setup-1.30.1.exe)** · [ZIP bundle](https://github.com/roid-apps/Evrima-Trailguide/releases/download/v1.30.1/EvrimaTrailguide-1.30.1-Windows.zip) · [SHA-256 checksums](https://github.com/roid-apps/Evrima-Trailguide/releases/download/v1.30.1/SHA256SUMS.txt) · [Test report](https://github.com/roid-apps/Evrima-Trailguide/releases/download/v1.30.1/VALIDATION-v1.30.1.txt)

**See how much HP a hit and its wound can cost together.** Trailguide now updates bleeding as health drops, estimates how long you can sprint with low blood and compares Prime and non-Prime aging. Reviewed for [Evrima 0.22.198](https://store.steampowered.com/news/app/376210/view/762960796751758000), Steam build 27525491.

## One hit, one wound, HP left

A fully charged Ceratosaurus bite hits a sprinting Allosaurus at 45% health. In the example below, **345 direct damage** plus **134.54 HP from bleeding** leaves the target with **687.31 HP** after 75 seconds.

![Attack calculator showing a charged bite, bleed loss and remaining health](https://raw.githubusercontent.com/roid-apps/Evrima-Trailguide/v1.30.1/images/primal-1.30.1/wounded-bleed.png)

- **Wounds respond to falling HP.** Losing 10% of blood capacity costs 3.3% of maximum HP. Below half health, bleeding accelerates each second as HP falls. The rate rises by 25% at 30% HP and reaches the 50% increase at 10% HP.
- **Zero blood alone doesn’t kill.** Compare damage up to depletion with the possible total if the wound keeps ticking. These are alternative outcomes. The calculator stops counting damage at death and skips bleeding after a lethal hit.
- **Locked HP affects healing.** The details show how much of the wound damage could stay locked. That amount is already included in HP lost. Recovery separates healing from incoming wound damage and pauses time estimates during active bleeding.
- **Scenario settings** moved beside the combat tabs. The side-by-side comparison, attack calculator, movement breakdown and recovery examples use the updated wound calculations. Direct-hit counts still count direct damage alone.

## Stamina and aging in Growth Studio

With half your blood left, sprinting and supported attacks cost **1.5×** their usual stamina. At zero blood, costs double. Endurance shows sprint time, standing and resting recovery, and how many known costs your stamina can cover. A move may still need more stamina to start. Multichambered Lungs now describes the reduction in the standing recovery threshold correctly.

![Pachycephalosaurus stamina budget and attack costs at 50% blood](https://raw.githubusercontent.com/roid-apps/Evrima-Trailguide/v1.30.1/images/primal-1.30.1/endurance.png)

Open **Aging & fertility** at 100% growth. Enter the species’ default growth time without diet bonuses. Start a timer or enter elapsed minutes. Each species has its own clock for the current session.

| Path | Holds peak stats for | Declines over |
| --- | ---: | ---: |
| Prime | 30% of default growth time | 35% |
| Non-Prime | 25% | 25% |

The clock estimates when decline starts and when it finishes. Age affects fertility once decline is complete. Combat estimates still use pre-decline stats.

![Two aging timelines, 35 minutes after reaching full growth](https://raw.githubusercontent.com/roid-apps/Evrima-Trailguide/v1.30.1/images/primal-1.30.1/aging-clock.png)

## Health readings, Prime and mutations

- The main window, mini-map and combat calculator now check that the selected dinosaur, growth and visible weight agree. Stale readings, species changes, growth corrections and life reviews clear the old combat estimate. Above 75% growth or on unverified builds, live HP falls back to wound status.
- A head-fracture warning, even in a partial scan, stops the displayed Bite Force from replacing the calculator’s growth reference. The fallback excludes the fracture penalty.
- Hatching and an overlapping species credit count once. Finish Prime objectives by **75%** and check the fourth mutation slot at **100%**.
- Updated mutation guidance covers Entomb strength, duplicate inheritance and conditional effects. Photosynthetic Tissue and Nocturnal account for locked-health recovery at the applicable time of day.

## Species and hit areas

- Bites, lunges, crushes and pounces against Triceratops and Diabloceratops heads now show a reflection warning. The guide covers spar blocking, ceratopsian immunity and the Rex exception. Returned damage stays separate from incoming damage.
- Updated move notes cover Tyrannosaurus crush, Kentrosaurus stance, Maiasaura box and stomp, Austroraptor air kicks and Dilophosaurus calls. Some toe, brow, wattle and feather contacts changed in Evrima. Check exact hit areas in game.
- Adjusted [Herrerasaurus attack power](https://ecstasyevrima.com/dinosaurs/herrerasaurus) between juvenile and subadult growth. The [Baryonyx guide](https://ecstasyevrima.com/dinosaurs/baryonyx) identifies the reported defensive counter separately because its trigger is unverified. Added Elite Fish and high-fruit guidance.

## Gateway

Watch for route warnings around **Lagoon, Northern Jungle and West Rail patrol**. With the optional December layers installed, gold dashes mark alternate outlines. The reviewed layers include updated dome terrain and water, 1,147 resource observations, 18 coastal food areas and 13 spawn areas. Saved waypoint positions and zone IDs stay intact. Check drinking access and actual migration credit in game.

**The public installer includes August terrain.** The December map and surveys are separate local files. The screenshots use bundled assets and isolated sample runs.

![Gateway navigation and the bundled terrain badge](https://raw.githubusercontent.com/roid-apps/Evrima-Trailguide/v1.30.1/images/primal-1.30.1/primal-navigation.png)

## Install and verify

Back up your profile and close Trailguide before upgrading. Use the installer on Windows x64, Windows 10 build 19041 or newer. The ZIP contains the same unsigned installer, checksum, license and notices. The .NET runtime is included.

All **3,278 automated tests** passed with each map configuration. The two combat calculators agreed across **79,380 scenarios**. These checks cover the app’s estimates. Server settings, timing and unverified species data can change actual results.

[Open the guide and screenshot gallery](https://github.com/roid-apps/Evrima-Trailguide#readme) · [Report a problem](https://github.com/roid-apps/Evrima-Trailguide/issues)
