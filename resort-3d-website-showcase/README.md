<div align="center">

<img src="screenshots/01-hero.jpg" alt="The first screen: twin glass towers at dusk on a golf course, with a lit city behind them" width="100%">

# PREMIER REAL ESTATE

### Turn the building. Open a floor. Step inside.

A 3D website for two residence towers. You pick a floor, the storeys above lift away, and you walk through the rooms in 360 degrees, from afternoon light to night.

**[Prompts](prompts.md)** &nbsp;·&nbsp; **[Pseudocode](pseudocode.md)** &nbsp;·&nbsp; **[How we made it](how-we-made.md)** &nbsp;·&nbsp; **[Screenshots](screenshots)**

</div>

---

## What is in here

| File | What you get |
|---|---|
| 🧩 **[prompts.md](prompts.md)** | 20 short prompts for an AI coding agent, one for each part, in the order to paste them |
| ⚙️ **[pseudocode.md](pseudocode.md)** | The logic behind 17 moving parts, in plain steps |
| 📖 **[how-we-made.md](how-we-made.md)** | The whole story: decisions, design, pictures, speed, phones, testing |
| 🖼️ **[screenshots](screenshots)** | All 17 pictures in full size |

> **The source code is private and is not in this repo.** Everything here is for building your own version.

---

## The visit in one line

<div align="center">

**The logo draws itself** &nbsp;→&nbsp; **Turn the towers** &nbsp;→&nbsp; **Change the hour** &nbsp;→&nbsp; **Pick a floor** &nbsp;→&nbsp; **The building opens** &nbsp;→&nbsp; **Walk through the rooms** &nbsp;→&nbsp; **Arrival court** &nbsp;→&nbsp; **Book a viewing**

<table>
<tr>
<td align="center" width="280"><h2>33</h2>residences to open</td>
<td align="center" width="280"><h2>9</h2>rooms in 360°</td>
<td align="center" width="280"><h2>4</h2>times of day</td>
</tr>
<tr>
<td align="center"><h2>18</h2>golf holes around it</td>
<td align="center"><h2>420</h2>buildings on the horizon</td>
<td align="center"><h2>16</h2>jets in the fountain</td>
</tr>
</table>

</div>

---

## Take the tour

### 1. The logo builds a house

<img src="screenshots/02-preloader.jpg" alt="Four moments of the preloader: a falling gold tile becomes a window, then a house, then the logo" width="100%">

A gold tile falls and splits into a window, and the house is painted round it. When the site is ready, the white page folds up into the nav bar and the logo lands in it.

<sub>Build it: [prompt 2](prompts.md#2-preloader-the-house-that-draws-itself), [3](prompts.md#3-nav-bar-with-a-hanging-sign) · How it works: [pseudocode 1](pseudocode.md#1-the-white-page-becomes-the-bar)</sub>

<br>

### 2. Pick your hour

<img src="screenshots/03-golden-hour.jpg" alt="The towers from the side in golden evening light" width="100%">

<img src="screenshots/04-night.jpg" alt="The towers at night with the lit city behind them" width="100%">

One slider takes the whole place from 3:30 PM to 10 PM. Sky, sun, shadows, windows and garden lamps all follow the same clock.

The trees are flat pictures that are lit like real ones: each was photographed from eight sides and in six kinds of light.

<sub>Build it: [prompt 7](prompts.md#7-sky-and-time-of-day), [8](prompts.md#8-golf-course-and-city), [9](prompts.md#9-real-trees) · How it works: [pseudocode 6](pseudocode.md#6-one-clock-for-all-light), [7](pseudocode.md#7-a-golf-course-on-a-map), [8](pseudocode.md#8-trees-lit-from-six-sides)</sub>

<br>

### 3. Choose a floor

<img src="screenshots/05-choose-a-floor.jpg" alt="Floor 13B lit up, with a card that says The Tamarind, 344 square metres" width="100%">

<img src="screenshots/06-floor-list.jpg" alt="The list of residences with their size and status" width="100%">

Drag to turn the towers all the way round. Point at a floor and it lights up, or pick one from the list.

**There is a room behind every window.** No furniture is built there; the site works out what you would see and reads it from a small picture.

<sub>Build it: [prompt 5](prompts.md#5-the-twin-towers), [6](prompts.md#6-rooms-behind-the-glass), [10](prompts.md#10-turn-the-building-choose-a-floor) · How it works: [pseudocode 4](pseudocode.md#4-one-floor-repeated), [5](pseudocode.md#5-rooms-behind-flat-glass)</sub>

<br>

### 4. The building opens

<img src="screenshots/07-open-floor.jpg" alt="Residence 13B seen from above, fully furnished, with numbered rooms" width="100%">

<img src="screenshots/11-penthouse.jpg" alt="The penthouse from above, with its pool and round sofa" width="100%">

The storeys above lift away, the glass opens, walls grow and the furniture lands in a wave that starts at the lift door. The penthouse has its own floor plan.

<sub>Build it: [prompt 11](prompts.md#11-the-building-opens), [12](prompts.md#12-two-furnished-floors) · How it works: [pseudocode 9](pseudocode.md#9-opening-a-floor), [10](pseudocode.md#10-furniture-that-lands-in-a-wave)</sub>

<br>

### 5. Step inside

<img src="screenshots/08-living-room.jpg" alt="The living room with a round sunken lounge, a fire and the city outside" width="100%">

<img src="screenshots/09-kitchen.jpg" alt="The kitchen with a green stone island" width="100%">

<img src="screenshots/10-master-bedroom.jpg" alt="The master bedroom with a glowing stone wall behind the bed" width="100%">

The camera dives into the room and stops at eye height. Then drag to look round, scroll to come closer, and follow the small markers to the next room.

Each room was rendered beforehand with real light, at four times of day. That is why it looks like a photo and still runs on a phone.

<sub>Build it: [prompt 13](prompts.md#13-room-pictures-in-360-degrees), [14](prompts.md#14-looking-round-a-room), [15](prompts.md#15-walking-to-the-next-room) · How it works: [pseudocode 11](pseudocode.md#11-from-3d-into-the-picture), [12](pseudocode.md#12-looking-round-with-weight), [13](pseudocode.md#13-walking-between-two-pictures)</sub>

<br>

### 6. The penthouse

<img src="screenshots/12-grand-salon.jpg" alt="The grand salon with a curved sofa and a ring-shaped chandelier" width="100%">

<img src="screenshots/13-sky-spa.jpg" alt="The sky spa: a round pool in a timber deck above the golf course" width="100%">

A grand salon, a dining table for twelve, a master suite and a pool 80 metres above the fairways.

<sub>Build it: [prompt 12](prompts.md#12-two-furnished-floors) · How it works: [pseudocode 11](pseudocode.md#11-from-3d-into-the-picture)</sub>

<br>

### 7. Arrive

<img src="screenshots/14-fountain-court.jpg" alt="The fountain court in the evening with a white car in front" width="100%">

<img src="screenshots/15-entrance.jpg" alt="The entrance under a wide bronze canopy" width="100%">

A round fountain court, a glass lobby and a covered drive. The water is not simulated: every drop follows from the time alone.

<sub>Build it: [prompt 16](prompts.md#16-arrival-court) · How it works: [pseudocode 14](pseudocode.md#14-water-from-time-alone)</sub>

<br>

### 8. Book a viewing

<img src="screenshots/16-book-a-viewing.jpg" alt="The booking form titled Visit at the hour you choose" width="100%">

The residence you were looking at is already filled in. It is a concept, so nothing is sent anywhere.

<sub>Build it: [prompt 17](prompts.md#17-book-a-viewing)</sub>

<br>

### 9. On a phone

<img src="screenshots/17-phone.jpg" alt="Four phone screens: the towers, an open floor, the living room and the fountain" width="100%">

The same towers and the same rooms, with everything you tap within reach of a thumb.

<sub>Build it: [prompt 18](prompts.md#18-smooth-on-every-device) · How it works: [pseudocode 15](pseudocode.md#15-everything-ready-before-the-first-click), [16](pseudocode.md#16-sharp-at-rest-light-in-motion), [17](pseudocode.md#17-big-pictures-in-strips)</sub>

---

## Build your own

1. Read [how-we-made.md](how-we-made.md) for the ideas behind it.
2. Collect what an agent cannot make: skies, trees, some furniture and a logo. The list is in [prompts.md](prompts.md#what-you-need-to-bring).
3. Paste the [master brief](prompts.md#0-master-brief-paste-this-first) into your coding agent.
4. Go through the prompts one by one. Give the agent the matching screenshot, and the pseudocode for the hard parts.
5. Change the building, the rooms and the colours. Make it yours.

<div align="center">

**[Start with the prompts →](prompts.md)**

</div>
