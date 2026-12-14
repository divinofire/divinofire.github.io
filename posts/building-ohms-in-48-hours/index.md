---
layout: post
title: "From Idea to Demo in 48 Hours: How We Built OHMS"
date: 2026-12-07
description: "How our team designed, coded, 3D-printed and demoed a battery-powered office door sign that keeps itself up to date, in about 48 hours, for the Ashesi Dean of Engineering's Design Challenge 2026."
cover: cover.jpg
cover_alt: "Render of the yellow OHMS sign on a wall, with the Busy LED lit"
show_cover: false
tags: [Projects, Embedded systems]
---

**Team:** Enow Divine, [Goodness Adedeji](https://www.linkedin.com/in/goodnessadedeji/), [Dillys Naa Kai Annan](https://www.linkedin.com/in/dillys-annan)

![Render of the yellow OHMS sign on a wall, with the Busy LED lit](cover.jpg)
*The OHMS sign, rendered from the printed STL files.*

## Overview

OHMS (Office-Hours Monitoring System) is a door sign for a professor’s office that sets its own status. It was designed, coded, printed and demoed in about 48 hours for the Ashesi Dean of Engineering’s Design Challenge 2026 (Dec 4 to Dec 7, demo Dec 7 at 5:30 pm).

The challenge was set by the Dean of Engineering at Ashesi University, [Nathan Amanquah](https://www.linkedin.com/in/nathan-amanquah-33478323/). The brief asked for a status indicator for an engineering professor’s door that works reliably unattended, beats a paper sign, and reduces human intervention. Constraints:

- Base area under 150 cm² (ours: 160 × 70 mm = 112 cm²)
- Powered by at most 3 AA batteries
- Teams of up to 3, judged on working prototype, robustness, build quality, technical design, usability and wow factor

Judging continues after the demo, and the winner has not been announced. Every team’s device was powered on and left in an office, and will be checked every day until the last one runs out of power. This endurance test counts toward the result and shows which devices are the most energy efficient.

**Update:** OHMS came second. [See the end of this post](#update-we-came-second).

**What we built:** an ESP32 board in a 3D-printed yellow PLA case (160 × 70 × 35 mm) with four LEDs (Busy, Lunch, Available, Out), a front status button and buzzer that let a visitor hear the status, a side mode button for the professor, and 3 AA batteries as the only power. A Google Apps Script web app decides the status from a tap in the app, time blocks in its schedule, or Google and Outlook calendar events. The app is a web page with nothing to install, light and dark themes, and a demo mode with a simulated sign.

This guide records the method step by step, so another team can reuse it, including the mistakes and the fixes.

![The OHMS team holding the yellow sign](team-with-ohms.jpg)
*OHMS and its team: Enow Divine, Dillys Naa Kai Annan and Goodness
Adedeji.*

## The method in one view

The whole build followed one rule: make one small thing work, test it on the real board, then add the next. Each step left a version that ran.

1. **Idea and design.** Pick a concept that removes the human from the loop, sketch it, model the case, export print-ready STLs.
2. **Firmware in small steps.** Blink test, then buzzer and beep codes, then two buttons, each tested before moving on.
3. **Talk to the cloud.** Decide who calls whom, write the API spec, test against a local server, then switch to the live web app.
4. **Robustness and power.** Move network work off the main loop, add deep sleep, button wake-up and run modes.
5. **Print fast.** Tune the slicer until the print fits the time left, and check the G-code before committing the printer.
6. **Present.** Render the product, capture the app, build a short deck that leads into the live demo.

## Phase 1: Idea and design

We chose a sign that updates itself, because the brief rewarded less human intervention and unattended reliability. The first idea used e-paper; we simplified it to four labelled LEDs, which are cheaper, faster to build and readable from a distance.

- **Concept first, then form.** List where the status comes from (calendar, phone, button) and who needs it (sighted and blind visitors) before drawing anything.
- **Sketch, then iterate the shape.** A rounded cuboid went from 120 × 90 × 35 mm to 160 × 70 × 35 mm to look more like a door plate, with 3 mm walls.
- **Exploded view.** A base tray that stays on the door, a front cover held by four M3 screws into heat-set inserts, a lip joint for alignment, keyholes on the back for hanging.
- **Design for printing without supports.** 45° chamfers instead of rounded bottom edges, the cover printed face down, engraved labels shallow enough (0.6 mm) to bridge. Both parts printed without supports except the round side-button hole.
- **Check the mesh.** Both STLs were checked as closed solids before slicing, and the base and cover were checked not to overlap when assembled.

**Tip:** print a small part first (the button or the cover) to test hole sizes and insert fit before the long print.

## Phase 2: Firmware in small, tested steps

We wrote a full firmware first, then set it aside and rebuilt it one feature at a time on the real board. Each step was uploaded and checked before the next was added.

| Step | What was added | What we checked |
|----------|------------------------------------------------------------|--------------------------------------------------|
| 1        | LEDs cycle one by one, onboard LED blinks                  | Board uploads, each LED wired to the right pin   |
| 2        | Buzzer and four status sounds                              | Sounds are easy to tell apart with eyes closed   |
| 3        | Active buzzer beep codes, second button (ezButton library) | One press = one action                           |
| 4        | WiFi + HTTP request to a local test server                 | Board reaches the server, LED follows the reply  |
| 5        | HTTPS to the live Google Apps Script web app               | Reply parsed, redirects followed                 |
| 6        | Deep sleep, button wake-up                                 | LED stays lit while asleep, both buttons wake it |
| 7        | Run modes (ultra-fast demo, demo, normal)                  | One line switches behaviour                      |
| 8        | Ultra-save mode: WiFi off, LED blinks during sleep         | Longest battery life with buttons only           |

### Decisions that saved time later

- **Pins chosen for sleep from day one.** LEDs and buttons sit on RTC-capable pins (GPIO 25, 26, 27, 33, 32, 14), so the same wiring works for deep sleep and wake-up. Boot pins (0, 2, 5, 12, 15) and flash pins (6–11) were avoided.
- **Passive vs active buzzer.** We switched to an active buzzer mid-build, so status became a beep pattern instead of a melody: Busy 3 short, Lunch 2 short, Available 1 long, Out 2 long.
- **One table drives the code.** Each status (name, LED pin, beep code) is one line in a table; changing a pin or a beep never touches the logic.
- **Readable over clever.** Named helpers (showStatus, playBeepCode, goToNextStatus) so any team member could follow the code.

## Phase 3: Talking to the cloud

The sign asks the web app what to show; the web app never contacts the sign. We settled this before writing any network code.

![OHMS architecture: calendar and phone app feed the web app; the sign asks the web app and shows the reply](architecture.png)
*OHMS architecture: the calendar and the phone app feed the web app; the
sign asks it for the status on each wake and shows the reply on its LEDs
and buzzer.*

**Why pull, not push.** A sleeping ESP32 has its radio off and can’t be reached. Campus WiFi also blocks incoming connections to devices. Outgoing requests always work, and short check-ins keep the battery alive.

**One-line API.** The sign sends a GET request with a shared key, its WiFi signal strength, and any button change. The web app replies with one line of plain text, `busy 1796541720 300`: the status, the server time, and how many seconds until the next check-in. Plain text means no JSON library on the board, and the third field lets the server change the check-in rate without reflashing.

**Status priority on the server.** Highest first: a pick in the app, a shortcut link or the mode button; then a time block from the app’s schedule; then a Google or Outlook calendar event; then working hours (outside them: Out); otherwise Available.

![OHMS web app status screen on a phone](app-status.webp) ![OHMS web app calendars screen on a phone](app-calendars.webp)
*The web app on a phone: the status screen, and the calendars screen
with the rules that turn events into Lunch or Out.*
{: .pair}

**Test locally first.** A small Python server on a laptop (standard library only) copied the API, logged every request from the board, and offered a control page. That proved the board side before the real backend existed.

### What went wrong and how we fixed it

- **The board couldn’t reach the laptop.** The server worked on localhost but not from other devices. Cause: Windows Firewall. Fix: an inbound rule for port 8000. Test from a phone first: if a phone can open the page, the board can too.
- **The laptop’s IP changed** after reconnecting to WiFi. Always copy the address the server prints at start-up.
- **Switching to the live API** needed HTTPS (WiFiClientSecure) and following redirects, because Apps Script always answers with a redirect. We tested the live API with a handful of requests before flashing the board.

## Phase 4: Robustness and power

Once the sign worked, we made it keep working without anyone watching it, and on three AA batteries.

- **Buttons never freeze.** An HTTPS request to Google takes 2 to 4 seconds. We moved all network work into a FreeRTOS task on the ESP32’s second core, so the buttons keep responding during a request. A visitor pressing at the wrong moment still gets an answer.
- **No jumping back.** If the professor presses the mode button while a request is in flight, that request’s reply is ignored instead of reverting the LED.
- **Send after the presses stop.** A mode change is sent 0.7 to 1.5 s after the last press, so clicking through statuses sends only the final choice and no request interrupts the clicking. This also fixed LEDs that sometimes skipped a step.
- **Survive WiFi drops.** No WiFi or server error: keep the last status, retry later, send pending button changes when back online.
- **Deep sleep between check-ins.** The current LED is held lit with a pin hold. Status, unsent changes and the WiFi channel are kept in RTC memory, so reconnecting takes about 1 s instead of 3.
- **Buttons wake the board.** One button on ext0, the other on ext1, with the internal pull-ups kept on during sleep.

### Run modes, one line to switch

| Mode | WiFi | Sleeps | LED while asleep | Checks in |
|-----------------|----------|------------|----------------------|------------------------------|
| Ultra-fast demo | On       | No         | Always lit           | Every 2 s                    |
| Demo            | On       | Yes        | Lit                  | Every 20 s                   |
| Normal          | On       | Yes        | Lit                  | When the server says (5 min) |
| Ultra save      | Off      | Yes        | Blinks every 2 s     | Never: buttons only          |

In ultra-save mode the ESP32’s ULP coprocessor flashes the LED for 40 ms every 2 s while the main chip sleeps.

## Phase 5: Printing fast

The first slice took 7 h 30 min; the print we ran took 2 h 17 min for both parts (Creality Ender-3 S1 Pro, OrcaSlicer, PLA, 0.4 mm nozzle). The default profile was built for looks, not speed, and three things in it cost most of the time.

| Setting | Default profile | What we printed with |
|------------------------------------|---------------------|----------------------------|
| Layer height                       | 0.20 mm             | 0.32 mm (first layer 0.20) |
| Top / bottom layers                | 7 / 5               | 2 / 2                      |
| Wall loops                         | 2                   | 2                          |
| Infill                             | 15 %                | 8 % grid                   |
| Outer / inner wall speed           | 40 mm/s             | 150 / 150 mm/s             |
| Sparse / solid infill speed        | 60 mm/s             | 200 / 180 mm/s             |
| First layer speed                  | 15 mm/s             | 40 mm/s                    |
| Bridge speed (external / internal) | 25 / 37 mm/s        | 50 / 80 mm/s               |
| Printer max acceleration           | 500 mm/s²           | 1500 (travel 1500)         |
| PLA max flow                       | about 12 mm³/s      | 20 mm³/s at 225 °C         |
| Brim                               | On                  | Off (skirt only)           |
| Plastic used                       | 118 g               | 71 g                       |

### Lessons

- **Read the per-feature time table** in the slicer preview. It showed solid infill and slow first layers were the problem, not the walls.
- **The acceleration cap hides speed changes.** Raising speeds did almost nothing until the printer’s machine limit (500 mm/s²) was raised. The slicer’s warning about acceleration pointed straight at it.
- **Switching printer presets resets the process and can add a second filament.** Check both after any preset change.
- **Simulate the G-code before printing.** We parsed the file in Python and drew its layers: both parts present, inside the 220 × 220 mm bed, all holes there, correct temperatures. The mirrored text on the cover was expected, because it prints face down.
- **SD card:** FAT32, 32 GB or less, a short .gcode name in the root. Export G-code, not the plate .gcode.3mf.

![Four layers of the simulated G-code toolpaths](gcode-check.webp)
*The G-code check: toolpaths rebuilt from the file before printing. The
cover text appears mirrored because the cover prints face down.*

## Phase 6: Presenting

The presentation had a cover and three content pages, then handed over to the live demo.

1. Cover: OHMS, “An office door sign that keeps itself up to date”, the team.
2. Hardware: what is inside and what each part does, the case dimensions, and how it meets the brief.
3. Software: the status priority, the beep codes, deep sleep, wake-up, offline behaviour and why the sign pulls.
4. The app, and why this design: each design choice next to its reason.
- **Product renders from the real files.** The base and cover STLs were assembled in a three.js scene with the buttons, power switch and LEDs added, then rendered in yellow, the colour we printed, with one LED lit, so the pictures match the printed part.
- **App screenshots, captured clean.** A headless browser loaded the live web app at 3× resolution, with Google’s Apps Script banner hidden, then framed in a phone outline on a transparent background.
- **Live demo** in ultra-fast mode: change the status from the app, then press both buttons on the sign.

## Reflections

General advice for a similar build:

- **Protect the useful time.** The time was enough, but running several activities at once reduced the time that moved the build forward.
- **Solder power connections.** The ESP32 power failure most likely came from small voltage drops at loose female connectors.
- **Design for manufacture early.** A little more time on DFM and slicer settings cuts print time and print failures.
- **Draw the circuit with pin names,** so everyone knows what connects to what.
- **Keep it simple.**
- **Unit-test hardware** the way you would software.
- **Agree the API before the full build.** The more flexible side, usually the server, should take its specification from the less flexible one, usually the hardware client.
- **Plan a fallback** next to the main build when it costs little time or money.
- **Every team member matters,** and it shows at peak hours. Different backgrounds let the team see the project from different angles.
- **Expect plans to change.** Things rarely go exactly as planned; learn and adjust.

## Lessons and pitfalls

Every item below cost us time once. Use it as a checklist.

| Problem | Cause | Fix |
|-------------------------------------------|-------------------------------------------------------|-----------------------------------------------------------------------|
| Button fires randomly                     | GPIO 34–39 have no internal pull-up                   | Use another RTC pin (we moved to GPIO 14) or add a 10 kΩ pull-up      |
| Board can’t reach the laptop server       | Windows Firewall blocks port 8000                     | Add an inbound firewall rule; test from a phone first                 |
| Server address stops working              | Laptop got a new IP after reconnecting                | Copy the address the server prints each start                         |
| LED skips a status when clicking fast     | A network request blocked button reading              | Run requests in a background task; send only after presses stop       |
| Arduino IDE shows old code                | IDE 2.x doesn’t reload files changed on disk          | Ctrl+Shift+P, Reload Window; turn Auto Save off                       |
| Changes from the phone take 5 min         | Server tells the board to check in every 300 s        | Demo mode overrides the interval on the board                         |
| Print estimate 7 h 30 min                 | Default shells, speeds and 500 mm/s² acceleration cap | Fast-draft settings in Phase 5 (2 h 17 min)                           |
| Printer won’t read the card               | Wrong file type or long name                          | .gcode from Export G-code, short name, FAT32 card                     |
| Board can’t reach a server on campus WiFi | Many campus networks isolate devices                  | Phone hotspot for local tests; the cloud web app works on any network |

### Habits that worked

- Build in steps small enough to test in minutes, on the real hardware.
- Keep a demo mode and a real mode in the same code, switched by one line.
- Check generated files (STL, G-code) before spending printer time on them.

## Reusable assets

### Pin map (ESP32-WROOM dev kit)

| Pin | Part | Wiring |
|-----------|-------------------------|-------------------------------------------|
| GPIO 25   | Red LED, Busy           | Pin → 1 kΩ → LED → GND                    |
| GPIO 26   | Amber LED, Lunch        | Pin → 1 kΩ → LED → GND                    |
| GPIO 27   | Green LED, Available    | Pin → 1 kΩ → LED → GND                    |
| GPIO 33   | Blue LED, Out           | Pin → 1 kΩ → LED → GND                    |
| GPIO 32   | Status button (visitor) | Pin → button → GND, internal pull-up      |
| GPIO 14   | Mode button (professor) | Pin → button → GND, internal pull-up      |
| GPIO 18   | Active buzzer           | Pin → buzzer + ; buzzer − → GND           |
| 3V3 / GND | Power                   | 3 × AA → 3.3 V buck-boost → 3V3 (not VIN) |

**Beep codes:** Busy 3 short · Lunch 2 short · Available 1 long · Out 2 long.

**API request:** `GET <web app URL>?key=<KEY>&device=1&rssi=<dBm>[&set=<status>&mins=<n>]`

**API reply:** `<status> <unix time> <next check-in in s>`. A wrong key returns `denied`.

**Phone links:** `?key=<KEY>&set=busy&mins=60`, `&set=out&mins=eod`, `&set=auto`.

### Project files

| File | What it is |
|----------------------------|-----------------------------------------------------|
| ohms/ohms.ino              | ESP32 firmware, all four run modes                  |
| server/ohms_server.py      | Local test server with control page and request log |
| ohms_base, ohms_cover STLs | Print-ready case, no supports                       |
| orca presets               | OrcaSlicer printer, filament and process presets    |
| app screenshots            | Framed phone and desktop captures of the web app    |
| OHMS slides                | Demo presentation (Google Slides)                   |

These files are not public yet. If you would like any of them, [get in touch](/#contact).

## Closing

OHMS went from a one-page brief to a working, battery-powered door sign in about 48 hours, and it is now in the endurance test that will help decide the winner. The phases, pin map, API and print settings above are free for any team to reuse on their own build.

![Group photo of the challenge participants in a classroom](challenge-participants.jpg)
*Participants of the Ashesi Dean of Engineering’s Design Challenge
2026.*

## Update: we came second

*14 December 2026*

OHMS won second place in the Ashesi Dean of Engineering's Design Challenge 2026. In the endurance test, ours was one of the last two devices still running.
