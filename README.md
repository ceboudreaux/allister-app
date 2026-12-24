# allister.app

Icon-only games for 4-year-old Allister. Nothing on screen needs to be read; every control is a picture or an icon. Live at [allister.app](https://allister.app) (also [www.allister.app](https://www.allister.app)).

The whole app is one static page, `public/index.html` (HTML, CSS, and JavaScript together), served as static assets by the Cloudflare Worker `allister-letter-game`.

## Modes and URLs

Opening [allister.app](https://allister.app) shows the **start picker**: three big icon cards, one per game.

| Card | Game | Direct link |
| --- | --- | --- |
| Red "A" | 1. Letter Match | [allister.app](https://allister.app/) |
| Hands on a keyboard | 2. Two-Hand Typing Level | [allister.app](https://allister.app/) (pick the card) |
| Bigfoot with a pine tree | 3. Bigfoot Tracker | [allister.app/#bigfoot](https://allister.app/#bigfoot) ([`allister.app/bigfoot`](https://allister.app/bigfoot) redirects there) |

- **Home button:** The Two-Hand Typing Level shows a house icon in the top-left corner, and the Bigfoot Tracker has its own house icon at the left of its top bar. Both go back to the start picker. Letter Match has no Home button.
- **Settings gear:** A small gear in the top-right corner opens the icon-only settings menu on the picker, in Letter Match, and in the Typing Level. It is hidden in the Bigfoot Tracker.
- Controls are mouse/touch only and never take keyboard focus, so typing or pressing Space/Enter never triggers a button.

---

## 1. Letter Match

A shuffled letter keyboard game with a red theme. No reading is needed.

- **How it plays:** Each round shuffles the alphabet (A–Z) and picks 8 different letters. A big letter appears on the card, and Allister presses the matching key on the physical keyboard.
- **Correct key:** The card glows, a buddy appears with a short animation, a happy chime plays, and sparkles burst. The buddies cycle in order: robot, dinosaur, rocket. After about 1 second the next letter appears. A row of dots at the top fills in as letters are matched.
- **Wrong key:** The card shakes and a gentle two-note "try again" sound plays. The letter stays until it is matched.
- **Pressed-key feedback (when the on-screen keyboard is on):** The key Allister actually pressed flashes bright white if correct, or gets a coral outline if wrong.
- **Finish:** After all 8 letters, a star and all three buddies (robot, dinosaur, rocket) appear with a fanfare and bursts. Press **Space** or **Enter**, or tap the replay button, to play again with a new shuffle.
- **Progress** is not saved; every round starts fresh.

### Settings menu

The gear opens an icon-only panel with two toggles. Tapping outside the panel closes it.

- **On-screen keyboard** (keyboard icon): shows a staggered QWERTY keyboard (QWERTYUIOP / ASDFGHJKL / ZXCVBNM) along the bottom. The current target letter's key glows gold and moves with each new letter. The on-screen keys are display-only; answers come from the physical keyboard. **Default: off.**
- **Celebrations** (party-popper icon): turns the success sound and celebration animations (card glow, buddies, sparkles, finale fanfare) on or off together. When off, a correct answer still moves on to the next letter, just quietly and faster (about 0.45 s instead of 1 s). The gentle "try again" sound is unchanged. **Default: on.** This setting also affects the Typing Level's celebrations.

An "on" toggle is lit cream with a gold glow; an "off" toggle is dimmed and crossed out. Both settings are saved in `localStorage` under **`allisterLetterSettings`** (`{ keyboard, celebrations }`) and persist across reloads.

---

## 2. Two-Hand Typing Level

Teaches touch typing with both hands, one lesson at a time. The QWERTY keyboard and a drawing of two hands are always shown in this level (whatever the Letter Match keyboard setting is).

- **Color-matched fingers and keys:** Each finger has its own color, and the target key and the finger that should press it light up in that color:
  - Left pinky: pink (Q, A, Z)
  - Left ring: orange (W, S, X)
  - Left middle: yellow (E, D, C)
  - Left index: green (R, F, V, T, G, B)
  - Right index: blue (Y, H, N, U, J, M)
  - Right middle: purple (I, K)
  - Right ring: teal (O, L)
  - Right pinky: tan (P)
- **Bump indicators:** Small bump marks are drawn on the F and J keys, like the bumps on a real keyboard, to show where the index fingers rest.
- **The semicolon is never used.**

### The 15 lessons

| # | New keys | # | New keys |
| --- | --- | --- | --- |
| 1 | Home position: F and J shown together | 9 | E, I |
| 2 | F, J | 10 | W, O |
| 3 | D, K | 11 | Q, P |
| 4 | S, L | 12 | V, N |
| 5 | A | 13 | B, M |
| 6 | G, H | 14 | C |
| 7 | R, U | 15 | X, Z |
| 8 | T, Y | | |

- **Lesson 1 (home position):** F and J are shown side by side, each in its finger's color; the one to press is lit. Both index fingers are highlighted. This lesson always counts as passed.
- **Other lessons:** Each round is 8 letters. Each new key appears 3 times near the start (alternating when there are two new keys), and about 60% of the round uses the new keys; the rest reviews keys from earlier lessons.
- **Wrong key:** The card shakes, the "try again" sound plays, and the correct finger pulses as a hint. The missed letter is put back into the round 3 or 4 letters later.
- **End of a lesson:** Stars are awarded by how many letters were right on the first try: 3 stars for 87.5% or more (7 of 8), 2 stars for 62.5% or more (5 of 8), otherwise 1 star. A lesson is **passed** when at least 5 of its 8 letters were right on the first try.
- **Moving on:** The next-lesson button (play triangle) unlocks when the lesson is passed, after the third failed try in a row (the first try plus two repeats), or when replaying a lesson that was already unlocked. The replay button repeats the same lesson. The last lesson has no next button.
- **Progress row:** 15 lesson dots at the top show which lessons are passed and which one is current.
- **Saved progress:** `localStorage` key **`allisterTypingProgress`** (`{ unlocked, current, passed }`). Reopening the level resumes the saved current lesson.

---

## 3. Bigfoot Tracker

An icon-only forest map where Bigfoot wanders, hides, and sneaks, while the family and their home-security gadgets try to find him. Finding Bigfoot is the main challenge: he is concealed by default and a sighting has to be earned slowly by exploring, following clues, and watching with flashlights or the motion floodlights. Everything is drawn on one canvas.

### Map and landmarks

The world is 1000 × 640 units, scaled to fit the screen, with forest filling any extra space around it.

- **Two-story house** in the middle, with a smoking chimney, glowing windows, and a front door. Behind it (above it on screen) is a **fenced backyard** with rails, posts, and a small open gate.
- **Cave** in the northwest woods.
- **Five forest groves** (Cave Woods, North Ridge, Creekside Grove, Mossy Pines, Southern Thicket) with open meadows and a few lone trees between them.
- **Mossy boulders** (four), **hollow logs** (two), and **berry bushes** (two, on the east side), plus mushrooms and wildflowers. Trees, mushrooms, wildflowers, boulders, and logs stay on dry land, clear of the river water and its wet banks (including the forest in the margins beyond the map); reeds, cattails, and river stones stay along the banks.
- **River** (creek) meandering across the lower part of the map and continuing past both side edges of the screen on every screen size. It is drawn as natural, variable-width water: wider pools and bends, narrower riffles, and slightly irregular shorelines, layered from mossy wet banks to sandy, pebbly shallows to a deeper, darker channel that swings to the outside of the bends. Gentle current streaks drift with the flow, and river stones, reeds, cattails, and shore grass line the banks. It is crossed by a **rustic wooden footbridge** with side rails, set square across the water on stone abutments at each bank.
- **Four motion-activated floodlights** mounted on the house, one on each side: North (aimed up into the backyard and north woods), East (aimed right into the east woods), South (aimed down toward the bridge and river), and West (aimed left toward the west woods and cave). Each is a small twin-head lamp with a motion-sensor eye and a compass badge (N, E, S, W). See "Motion floodlights" below.
- There are **no fireflies**, and there are no speed buttons or distance meter.

### Controls and hover captions

Every button shows a short hover caption for adults (for example "Ping Bigfoot"). Captions shift so they stay on screen at the edges.

**Top bar**

| Control | Caption | What it does |
| --- | --- | --- |
| House icon (left) | Home | Back to the start picker. |
| Time-of-Day Sky Meter | Time of day (click to change) | Shows the sun or moon moving left to right across the sky as the day passes. Click or tap anywhere on it to jump to that time of day. |
| Status indicators (right) | none | Display only: a shield icon (dimmed when the house shield is off) and four floodlight dots N, E, S, W (blue when armed, dimmed when off, glowing warm amber while that floodlight is triggered; pulsing when Bigfoot set it off). |

**Bottom dock**

| Control | Caption | What it does |
| --- | --- | --- |
| Ping | Ping Bigfoot | If Bigfoot is in view, he waves and quietly slips back into cover. If he is hidden, Ping does not reveal where he is; it only makes the cover he is hiding behind rustle (or wobble, for a log) if it is a tree, berry bush, or log (or ripples the water if he is drinking). |
| Radar | Toggle radar | Turns the rotating green radar sweep around the house on or off (on by default). When the sweep crosses a moving Bigfoot inside its range, it gives only a brief, soft glimpse of him (about 2.5 seconds, fading), as a hint to go and investigate. |
| Shield | Toggle house shield | Turns the dashed green shield ring around the house on or off (on by default). |
| Lights | House security lights | Turns the house security lights on or off (on by default); they light up the house and backyard at night. |
| Cookie | Plant cookie trap | Plants a cookie on a plate just southeast of the house, or removes it. |
| Pizza | Offer pizza | Puts a steaming pepperoni pizza slice on a plate on the grass southwest of the house, or removes it (#11). Can be out at the same time as the cookie. |
| N / S / E / W | North motion floodlight / South motion floodlight / East motion floodlight / West motion floodlight | Arms or disarms that motion-activated floodlight (all armed by default). The button shows a floodlight icon with its compass badge, and lights up warm amber while that floodlight is on. |
| Mom, Dad, Allister, Tabby cat | e.g. "Mom — come outside", "Mom — select", "Mom — go inside", "Mom — come back outside" | Family buttons; see below. They start dimmed because everyone starts inside the house. |

**Tapping the map**

- **Bigfoot:** same as Ping (only works as a tap on him while he is visible; tapping the spot where a hidden Bigfoot is only makes his cover rustle or wobble, and only if it is a tree, berry bush, or log).
- **A family member or the tabby:** selects them.
- **A floodlight fixture on the house:** arms or disarms it.
- **The planted cookie:** removes it.
- **The offered pizza:** removes it.
- **The house:** sends the selected family member (or tabby) back inside if they are outside; otherwise it toggles the house shield.
- **Anywhere else:** walks the selected family member (or a player-controlled tabby) there.
- **Keyboard:** Arrow keys or WASD walk the selected family member. Number keys **1**, **2**, **3**, **4** press the Mom, Dad, Allister, and Tabby buttons.

### Family and the tabby cat

- **Who they are:** Mom has long brunette hair and a yellow shirt/dress. Dad has dark hair, a little beard, and a blue shirt, and is a bit taller. Allister is smaller, wears a red shirt, an explorer hat, and a backpack, and carries a yellow flashlight. The tabby is a gray striped cat with green eyes.
- **Starting inside:** Mom, Dad, Allister, and the tabby all start inside the house, and their buttons are dimmed.
- **Coming out:** Clicking a family button brings that character out of the front door; they fade in as they walk to their spot in front of the house and become selected (a pulsing ring at their feet).
- **Switching:** Clicking another family member who is already outside selects them instead.
- **Going back in:** Clicking the **selected** family member's button again, or clicking the **house** while they are selected, makes them walk back to the front door, fade out, and disappear inside. Clicking the button of someone who is walking back in brings them out again.
- **Moving:** Tap anywhere on the map to walk the selected character there (a marker in their shirt color shows the target), or hold the arrow keys / WASD.
- **Finding Bigfoot:** There is no celebration, score, or teleport any more. When Mom, Dad, Allister, or the tabby comes near Bigfoot in daylight (within about 140 units, or about 118 if he is tucked behind cover), he smoothly fades into view and usually pauses to look around curiously, turning toward whoever found him. After about 6 seconds he quietly slips away to nearby cover away from the family and fades out of sight, then the hide-and-seek can begin again. At night the family sees him when he is inside a flashlight beam, or very close (within about 58 units).
- **Tabby cat on its own:** The tabby can also wander out by itself from the front door. The first automatic visit can happen after 60 seconds; after any outing ends (the tabby goes back inside), the next automatic visit waits at least **300 seconds (5 minutes)**. On an automatic visit the tabby roams toward Bigfoot's area, stopping to sniff.
- **Tabby cat scared by Bigfoot:** If the tabby gets within 85 units of Bigfoot, it jumps in fright with its tail puffed up, shows a "!" and a sweat drop, and after about 1 second runs back into the house.
- **Tabby cat under player control:** The tabby button works like the family buttons, so the tabby can be brought out, selected, walked, and sent inside on demand, ignoring the 5-minute automatic cooldown. Tapping the map or pressing movement keys while an automatically visiting tabby is selected takes control of it. While the tabby is scared, movement input is ignored.

### Bigfoot's behavior

- **Pace:** Bigfoot always walks slowly (15 world units per second). He leaves subtle muddy footprints that fade over about 18 seconds, so kids can follow his trail.
- **Concealed by default:** Bigfoot is invisible (fully transparent) unless something reveals him, and there is no ring around him. The only exception is a very faint, fleeting shadow silhouette that can appear now and then while he walks across open ground in daylight. At night he is not lit by moonlight and his eyes do not glint unless he has been spotted.
- **What reveals him:** a family member or the tabby nearby in daylight; at night, a family flashlight beam, standing very close to him, or the house security lights (when he is near the lit house); a lit motion floodlight while he is standing in its beam; and briefly, the radar sweep. He fades in and out smoothly.
- **Clues:** muddy footprints; if he is hiding behind a tree or berry bush, its leaves rustle gently every few seconds (a hollow log wobbles gently in place instead; boulders and the cave never move); concentric ripples spread on the river while he drinks, even if he is concealed; berries he drops while snacking stay faintly visible; and a cookie or pizza draws him out of cover toward the yard, where someone watching nearby can catch a sighting.
- **Routes:** He follows closed loops of waypoints and chooses among **4 routes**: an outer loop past the cave, log, berries, and bridge; a loop that crosses the wooden bridge and wanders the south woods; a loop that visits the cave and naps under the pines; and a berry loop on the east side. Each time he completes a loop there is a 70% chance he switches to a different one. If he can't get closer to a waypoint for 6 seconds, he moves on to the next one.
- **Stops along the way:** At waypoints marked for it (once enough time has passed since the last activity), he:
  - **Naps** for 14–22 seconds, curled up with closed eyes, floating Z z z, a crescent moon, and twinkling stars.
  - **Snacks** on berries for 6–9 seconds, holding a berry and dropping a few.
  - **Drinks** at the creek for 6–9 seconds, crouching at the water's edge and scooping water with ripples and splashes.
  - **Looks around** for 4–6 seconds, turning his head. Sometimes (35% chance) he looks around at an ordinary waypoint too.
- **Waking up:** A napping Bigfoot is hidden like the rest of the time (no Z z z showing). If he is spotted while napping, he can be seen asleep; tapping a visible Bigfoot or pressing Ping makes him slip away into cover.
- **Starts and stops on his own:** While roaming, every 4–9 seconds he pauses. If cover is within 120 units he walks to it first, then pauses for 2.5–5.5 seconds; otherwise he pauses where he is for 2–5 seconds, glancing around.
- **Hiding and sneaking with cover:** He prefers to travel from cover to cover, hopping between trees, boulders, hollow logs, berry bushes, and the cave on the way to his next waypoint (trees are favored slightly). While pausing, looking around, or walking near cover, he crouches and tucks behind it so it partly hides him.
- **Avoiding security and people:** He is softly cautious around the detection fans of armed motion floodlights (a gentle nudge, so his routes, the river, and the cookie still bring him through them and the lights get to catch him), the house shield when it is on (plus 12 units), and **stationary** Mom, Dad, or Allister who are outside (within 86 units). He won't choose cover inside those zones. The tabby is not avoided this way.
- **Cookie trap:** About 4 seconds of walking after a cookie is planted, Bigfoot sneaks toward it at 1.4× his walking speed, crouched. He approaches from the side least guarded by armed floodlights or stationary family members, and ignores the house shield while sneaking.
  - **Caught:** While sneaking or sniffing, if the shield is on and he is within the shield plus 40 units, the shield flashes red and he flees back to where he started the sneak at 3.2× speed. Motion floodlights do not scare him off; if he sneaks through an armed floodlight's fan, it snaps on and lights him up instead.
  - **Not caught:** He sniffs the cookie for 2.2 seconds, then the cookie disappears and the cookie button turns off. He retreats to where he started the sneak at 1.6× speed and resumes his route.
- **Pizza (#11):** Pizza is Bigfoot's favorite, and he reacts differently to it than to a cookie.
  - **Pizza first:** If a pizza is out, he heads for the pizza before any cookie. He sets off after about 1.6 seconds of walking (a cookie takes about 4 seconds). If a pizza is offered while he is already sneaking toward a cookie, he switches to the pizza.
  - **Faster and eager:** He hurries to the pizza at 1.6× his cookie-sneak speed (about 2.2× his normal walk), upright rather than crouched, leaning forward with a bouncier stride.
  - **Bolder:** On the way to pizza he is much less wary of armed motion floodlight fans and stationary family members, and picks his approach side with little regard for who is guarding it, so pizza is a good way to tempt him into a floodlight beam or close to the family. The house shield still catches him if it is on; afterward he tries the pizza again after about 6 seconds, sooner than he retries a cookie.
  - **Eating and reset:** He gobbles the pizza for about 2.6 seconds with a happy munching arm and a few small falling crumbs (no celebration burst). Then the pizza disappears and the pizza button turns off, the same reset as the cookie. If a cookie is still out, he then calmly sneaks over to the cookie; otherwise he retreats to where he started and resumes his route.
  - The pizza slice sits on a white plate with rising steam wisps so it looks fresh and hot. Tapping the pizza on the map removes it.

### Motion floodlights (N / S / E / W)

The four N/S/E/W sensors are motion-activated floodlights mounted on the house (#7). Each one watches an outward fan in its own direction and reacts when something moves into it.

- **Disarmed (off):** the fixture sits dark on the house, with no detection fan. Tap its dock button, or the fixture on the house, to arm or disarm it.
- **Armed (standby):** the fixture shows a small green sensor eye, and a subtle dashed, translucent detection fan spreads outward from that side of the house.
- **Triggered by Bigfoot:** when Bigfoot moves into an armed fan, the floodlight snaps on and throws a wide, warm beam of light outward from the house. The lamp head glows with short light rays, a warm amber halo pulses around the fixture, and the matching dock button and top-right status dot light up amber. Bigfoot in the beam is smoothly revealed, in daylight and at night. At night and dusk the beam cuts through the darkness. He is not scared off by the light, so kids get to watch him caught in it.
- **Triggered by the family:** if Mom, Dad, Allister, or the tabby walks through an armed fan, the floodlight also turns on with a slightly softer warm-white beam, so kids can test the motion lights by walking outside.
- **Hold and cooldown:** the light stays on while there is motion in its fan, then holds for about 5.5 seconds after the motion stops or leaves, and dims smoothly back to standby.
- The separate **Lights** button still controls the steady house security lights, and the **Shield** button still controls the shield ring.

### Day/night cycle and lighting

- **Cycle:** One full cycle lasts **150 seconds**: day for the first 40%, dusk from 40% to 52%, night from 52% to 86%, dawn from 86% to 98%, then day again. The game starts in daytime.
- **Sky meter:** The orb slides from left to right and shows a sun during the day and a moon at night. Clicking or tapping the meter sets the time to that point in the cycle.
- **Night:** A warm tint appears at dusk, and the map darkens at night.
- **Lights at night:**
  - The house windows glow softly.
  - If the security lights are on, they light the area around the house and the backyard.
  - A triggered motion floodlight cuts a bright, warm beam through the darkness in its direction.
  - Mom, Dad, and Allister shine a flashlight beam in the direction they are walking or facing while outside.
  - The tabby's eyes glow green.
  - Bigfoot stays hidden in the dark unless a flashlight, the house security lights, or another reveal shows him; once spotted at night, his eyes glint yellow (not while napping).

### Saved data

The Bigfoot Tracker does not save anything in `localStorage`; it starts fresh each time it is opened.

### Older iPad Safari

The drawing uses a rounded-rectangle fallback for Safari/iPadOS older than 16.4, and button taps avoid `preventDefault` on touch so Safari still fires the click. If an iPad shows an old cached version, reload with a cache-busting query such as `allister.app/?v=9#bigfoot`.

---

## Maintaining the docs

When a substantial change is made to allister.app, update this README and the GitHub repository description to match.

## Run locally

Open `public/index.html` in a browser.

## Deploy

```bash
npx wrangler deploy
```

This deploys the Cloudflare Worker `allister-letter-game`, which serves the files in `public/` (mainly `public/index.html`) at [https://allister.app](https://allister.app) and [https://www.allister.app](https://www.allister.app).
