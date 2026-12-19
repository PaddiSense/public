# PaddiSense PWM — What's New

## 2026.12.39

- **No false BLOW OUT RISK from your own screen.** Moving a door from PWM's screen no longer counts as water coming in; only a move by hand or from an unknown source does.
- **A failed depth probe no longer leaves the inlet stuck.** If a bay's probe fails while its board is online, the inlet does what that gate's No-WiFi setting says (close, open or hold) after the time you set on the gate page.
- **IRRIGATION BLOCKED tells you what the inlet is doing** and what it will do next.

## 2026.12.38

- **Fewer false BLOW OUT RISK alarms.** A small dip in the bay feeding yours no longer raises a blow-out alarm on its own while your bay is near its normal level and the shared gate is shut. The alarm now says what set it off.
- **A door that won't open always tells you.** If Pond wants a door open and it isn't opening, the alert reaches your ticked groups even while the pumps are off.
- **One alert retired.** "Channel unreadable" is gone from the alert list and the card; your other notification choices are unchanged.

## 2026.12.37

- **Bay 1 fills and stops on its own depth.** If the supply channel level can't be read, Pond no longer leaves bay 1's inlet as it is. It closes the inlet when the bay is over Max or full, and opens it when the bay needs water, saying the backflow check was skipped.
- **Notification groups save cleanly.** Saving a group's paddock choice no longer logs a mismatch.
- **Confirm remove fits.** The button for a bay removed in Farm shows its whole label on phones and iPads.

## 2026.12.36

- **The right pump, the right alarm.** When the pumps are off, Pond now checks the pump of the bay a door actually feeds before staying quiet — a lower bay on a different pump still alarms while its own pump runs.
- **Clearer step words.** A door that opened late now reads "sent, but the door hadn't confirmed it in time", not "NOT sent".

## 2026.12.35

- **Pond tells you why.** When Pond is not moving a bay, its card says why: still deciding, or what is holding each door — and when it last checked.
- **No board, plainly.** A gate with no board shows a clear amber label.
- **Fewer false blow-out alarms.** Water coming back through a bay's own open inlet is no longer called a blow-out.

## 2026.12.34

- **Hold here means here.** Tap Hold here while a door is moving and it stops where it is.
- **Know when a bay is full.** A new alert tells you when a bay reaches Optimal.
- **Choose your paddocks.** Each notification group can pick which paddocks each alert covers.

## 2026.12.33

- **Fewer, better alerts.** No slow-filling alerts while the pumps are off, the same alert won't repeat for 2 hours unless things get worse, and one odd reading won't set off a burst alarm.
- **Drains and refills.** A bay that drops below Min refills from above once its drain has settled.

## 2026.12.32

- **Your hand on the switch wins.** Close a gate with its board switch and PWM leaves it closed for the hand-hold time instead of reopening it.

## 2026.12.31

- **Licence on Home.** A Licence tile shows whether the box is licensed and takes you to the licence page.
- **Tidier screens.** Labels wrap cleanly and the water map says when a bay's water source isn't set.

## 2026.12.30

- **Draining doesn't fool Pond.** While a bay's drain is open, or just after it shuts, Pond doesn't treat the dip in that reading as "below Min".
- **Any Hold on a hungry bay warns.** Even a door held at the position Pond wants now tells you when its bay is below Min.

## 2026.12.29

- **No false "moved by hand" after a Wi-Fi drop.** If a board drops off Wi-Fi for a moment while a door is moving, PWM now knows the door was finishing its own move.

## 2026.12.28

- **A held door won't starve a bay quietly.** If a door you've put on Hold is keeping a bay below its Min, PWM now tells you, and says to turn Hold off so Pond can fill it.

## 2026.12.27

- **Licence page.** A licensed box shows a tick, and the owner can see the licence details and replace the licence from the same page.
- **Pond levels.** In Pond, Min and Optimal now stay at least 1 cm apart as you set them.

## 2026.12.26

- **Better on an iPad.** Paddock tabs are a sensible size, and a door's flush stages save as soon as you leave the box — no Save button to find.

## 2026.12.25

- **Hold leaves the door where it is.** Turning Hold on no longer moves the door — a closed door stays closed. Your own buttons and the slider still move it.
- **Shared doors are clearer.** A door between two bays only offers the next bay's depth sensor when the board has a second one; otherwise it tells you where that bay's depth is read.

## 2026.12.24

- **Tap a bay on the water map.** A panel opens with that bay's doors and checks; swipe or use the arrows to step through the bays in the order the water flows.
- **Bay info on your phone.** Each bay card now starts with a Bay info row, to rename the bay, see its plumbing or delete it.
- **Better on small screens.** The desktop pages' top bar and the paddock-setup map now fit a phone-width window.

## 2026.12.23

- **Flush controls on your phone.** Restart hold and Stop & reset flush, and the step-by-step view of each automation, are now on the phone too.
- **Removing an added Depth 2 asks first.** You'll see which board, and Cancel changes nothing.
- **Tidier Wi-Fi name fix.** The fix button has its own row and the saved message stays on the card.

## 2026.12.22

- **Fewer false alarms after a door moves.** While the water settles after a door moves, PWM waits; when the settle ends it judges the bay from the level it settled to. Water that comes in or goes out the wrong way during the settle is still told, once, when it ends.
- **Clearer activity log.** The supply-open alert and the Wi-Fi name fix now read in plain words.

## 2026.12.21

- **Behind-the-scenes checks.** Stronger internal tests; nothing changes on your screens.

## 2026.12.20

- **Door cards keep up.** PWM now listens only to its own boards, so a door you move by hand shows on its card straight away, even on a busy farm.

## 2026.12.19

- **No more phantom second depth sensor.** Boards that had a second depth added by mistake (and show LOOP FAULT) now say so on their card, with a button to remove it. Re-flash the board afterwards.
- **New alert: Supply open, not rising.** If a bay's supply has been open for 2 hours and the water isn't rising, you're told once, with the channel level, so you can check the supply.
- **Wi-Fi names with spaces and numbers work.** If your farm's Wi-Fi name picked up stray quote marks, the Firmware tab offers to fix it. Re-flash each board afterwards.

## 2026.12.18

- **Tidier door and bay settings.** Small layout and wording fixes on the Door Behaviour and bay settings screens.

## 2026.12.17

- **New: the Water map.** In the paddock editor, the Water map shows how water flows from each inlet through your bays and doors, checks the layout in plain words, and says what Pond and Flush will do. If something in the layout would stop automation, it tells you what and which door to change.
- **Two inlets can take turns or run at the same time** — set it on the Water map.

## 2026.12.16

- **Pond: a starved bay closes its drain even when the bay below can't be read.** It never opens a door onto a bay it can't read.
- **Moving a door slider now moves an open door straight away.** It no longer waits for the next pass. A closed door is never opened by the slider, and a door opened fully for bank safety stays fully open.
- **Fewer false water alarms right after a door moves.** The level is given time to settle before it's judged. A real recovery or leak is still reported once it has settled, and a fast blow-out is reported at once.

## 2026.12.15

- **Pond: a starved bay closes its drain.** A bay that hasn't reached Optimal for its Starvation time now shuts the door into the bay below, so it stops losing water.

## 2026.12.14

- **A door moving part-way says where it's going:** "Moving to 80%" instead of CLOSING in red when you set a door to a part-way stop.
- **Pond relief waits for the bay's own settle time** before opening or closing, instead of a fixed 2 or 5 minutes.
- **Falling water alerts:** after the first alert, each further alert waits for a bigger drop, so you get fewer repeats.
- **Depths:** the raw sensor reading is now kept beside the corrected depth.

## 2026.12.13

- **Door Behaviour, one place per bay:** each bay's supply and drain doors, their Flush opening stages, door 2's "Follows door 1 / Hand only" and "Door 2 in Pond", and each board's Wi-Fi drop are set together. Gate cards now point there.
- **No false "pump board lost" after PWM restarts:** PWM now waits up to 2 minutes to read a running pump's board before calling it lost.
- **No false "moved by hand" after PWM closes a door:** the last few seconds of a door's own close are no longer mistaken for someone moving it.
- **Wi-Fi** is spelled the same way everywhere on the board setup pages.

## 2026.12.12

- **Doors shared between paddocks:** the paddock below now owns the door, and the bays either side are treated as one chain.
- **Pond with a bottom bay offline:** if you accept that a bottom bay is offline, Pond keeps running the rest of the paddock.
- **Door 2 in Pond:** each door 2 can be set to "Close only" (the default) or "Open and close".
- **Flashing a board:** the flash page shows the exact Wi-Fi name the board will join, and warns you if the name looks wrong.
- **Logs:** every command PWM sends now leaves one line in the add-on log.

## 2026.12.11

- **Pond fixes from 2026.12.9.2 are included:** a covered bay that settles below Min refills during first fill, and a short dip no longer restarts the settle timer.
- **Automation page, per bay:** tap a Pond or Flush bay to see its depth, running timers, what it is waiting for and its doors.
- **Each depth says how fresh it is:** "steady" when the sensor is reporting and the water hasn't moved, or "read 6 mins ago".
- **When the automation ends:** Flush and Pond now have separate settings for what the doors do.
- **Manual switches:** a switch stuck on, or flicking on and off, is shown as MANUAL SWITCH FAULT instead of PWM fighting it.
- **Depth export:** download a season of bay depths, pumps and gates as a file.
- **Door history:** a door shows its last moves and whether each one was confirmed.
- **Desktop: no side menu.** Every page opens from the home tiles.
- **From Off, the mode button now asks "Start an automation on <paddock>?"** — then tap again for Pond.
- **Paddock Setup:** a card's long summary now wraps under its title, and the arrow always shows.
- **Paddock Setup:** "When the Automation Ends" is now called **End of Automation Action**, and its card shows just that title.

## 2026.12.10

- **Pond: Starvation time up to 8 days.** A bay's Starvation time can now be set anywhere from 1 hour to 8 days (it stopped at 2 days).

- **Pond: Optimal stays at least 1 cm above Min.** Raise Min close to Optimal and Optimal moves up with it; lower Optimal close to Min and Min moves down. If that would go past the Safety Limit (or below the lowest Min), nothing changes and the screen says why. Bays already set with Min = Optimal stay as they are until you next press Min or Optimal.
- **Pond bay colours:** red below Min, green between Min and Optimal, blue above Optimal.
- **Door buttons:** a gate with a name shows just its name.

## 2026.12.9

- Same as 2026.12.8.1 below: Bay Settings water depth numbers stay put after pressing + or −.

## 2026.12.8.1

- **Bay Settings water depth numbers stay put.** After pressing + or − on Min or Optimal, the new number now stays on screen (it used to jump back until the page was refreshed).

## 2026.12.8

This update brings together everything since 2026.12.5: **Pond** (three levels) and **Flush** (one level; the hold
pauses if a bay drops below it), plus the Bay Settings and phone layout changes listed below.

## 2026.12.7.3

- **Flush hold time fits on a phone.** It now sits under its + and − buttons on one line instead of wrapping.

## 2026.12.7.2

- **Flush hold time in hours and minutes** (for example "1 hr 25 mins"), without seconds.
- **Bigger + and − buttons** on the live depth, with "cm" under the number.
- **Timers on one line** in Bay Settings, and on a phone the cards no longer get narrower as they nest.

## 2026.12.7.1

- **Flush shows one level.** In Flush, Bay Settings → Water Depth has one setting, **Flush level**, instead of Min and
  Optimal.
- **Pump fuel ring is easier to read.** It shows whole hours left (for example "12 hrs", or "<1 hr" when it is nearly
  out) and the words stay inside the circle on a phone.

## 2026.12.7

- **Flush uses one level.** A Flush bay fills to its Flush level (its Min), settles, holds for its timer, then
  releases. Optimal only matters in Pond.
- **A dip pauses the hold.** If a bay drops below its Flush level during its hold, the timer pauses with the time it
  had left, and carries on once the bay is back at its level. It no longer starts the hold again or refills from the
  hold. Raising the Flush level during a hold pauses it the same way until the water reaches the new level.
- **You are told if a bay stays paused.** After 4 hours paused you get "Flush not progressing", naming the bay and the
  time it has left, then every 2 hours while the supply is open.
- The supply stays open during the hold, as before, so water keeps reaching the bays below.
- **Bay Settings is easier on a phone.** The − and + buttons sit on one line either side of the value, opening one
  card no longer makes the page jump, and the live depth no longer runs off a narrow screen.

## 2026.12.6

- **Each bay now has three levels: Min, Optimal and Safety Limit.** A bay starts refilling once it has stayed below
  Min, and stops once it has stayed at Optimal. Optimal starts at your Min, so nothing changes until you move it.
  Safety Limit is the old Max.
- **One settle time per bay.** "Sensor Settle Period" replaces the Flush settle, Resupply and Close supply times. Each
  bay starts on the longest of its Flush settle and Close supply. Set it per bay to suit how its water moves; a bay
  that used to wait longer below Min before refilling may now refill sooner.
- **Over the Safety Limit, PWM opens the bay's drain** in Flush as well as Pond, and closes it again once the bay is
  back below. A bay with no PWM drain door gets a message to let it out by hand.

## 2026.12.5

- **A pump that takes a while to stop now clears its own alarm.** Some pumps run their engine down for a minute after
  a stop. PWM still warns when one has not stopped after 15 seconds, and now, when it does read stopped, the warning on
  your phone is replaced by "confirmed late". The warning also says the pump may stop late.
- **Gates get the time they need.** PWM now waits for a gate's own travel time before saying it did not confirm, and
  says "not confirmed yet" rather than "not accepted".
- **The add-on's own login no longer uses admin/admin.** Signing in through Home Assistant is unchanged.

## 2026.12.4

- **A bay's level coming back after its drain closes is now called LEVEL RECOVERING, not BLOW OUT RISK.** The water at
  the bay's depth sensor refills from the rest of the bay once its drain shuts. It goes on the Alerts list at the same
  minute instead of buzzing your phone, and only while the level stays within 1 cm of where it was before the drain
  opened and no water could have come in. PWM keeps watching the bay and sends BLOW OUT RISK the moment that stops being
  true.
- **A door moved from PWM's own screen is now written in the Activity log as "moved by a person from PWM's screen"**,
  and the water check counts it as water that may have moved. It sends no notice.
- **A bay that keeps rising with every door shut is now told**: BAY RISING SLOWLY when it rises 2 cm over 2 hours while in Flush or Pond (once each time; or rain). Everyone who gets BLOW OUT RISK gets it; change it on the Notifications page.

## 2026.12.3.1

- Behind-the-scenes test fix: no change to how PWM works.

## 2026.12.3

- **Fewer false "sensor drift" alarms while water is moving.** PWM no longer treats a bay as still while one of its
  doors is open or moving, so a real rise in water level isn't mistaken for a faulty sensor.

## 2026.12.2

- **PWM never re-sends an old door command by mistake.** If PWM can't check its own record of recent door commands
  when deciding whether to try a command again, it now holds off and tells you, rather than risking sending an older
  open or close over a newer one.

## 2026.12.1

- **A door command missed while a board was offline is no longer lost.** If a board drops off for a moment just as PWM
  goes to open or close one of its doors, PWM now remembers it and checks again once the board is back, and only sends it
  if it is still needed and nobody has moved the door in the meantime. If PWM cannot tell where the door is, it says so
  and alerts you rather than guessing.

## 2026.11.80

- **No more false "DOOR MOVED BY HAND" right after Pond moves a door itself.** About a second after Pond opened or closed a
  door, PWM could send "DOOR MOVED BY HAND" for that door, because the door started moving before PWM had finished noting
  its own command. PWM now notes the command before it sends it, so its own moves never read as a hand move. A door
  really moved by hand still alerts.

- **The Notifications test buttons read in full on a phone.** "Test — normal alert" and its partner no longer get cut short on a narrow screen; the buttons wrap onto a second line instead.

- **Each pump card shows this run and this season.** You see hours run (measured), plus fuel and water used (worked out from the pump's fuel and flow rates). If a rate isn't set, the card tells you where to set it instead of showing 0.

- **Pond no longer closes the door between two bays too early.** That door now waits until the lower bay has had its full Close supply time, as you set it. It still closes straight away if the lower bay goes over its maximum.

## 2026.11.79

- Diagnostics & Logs has one picker: choose what you want to see (Pump, Channel, Gate, Alert or Movement), then which
  one, and its log shows below. Your choice is kept when you refresh.
- A channel shows its level from Home Assistant for the last 24 hours. A gate shows only that door's moves and who
  changed its bay's settings.

## 2026.11.78

- Pond's log now says each bay's own times. A bay set to close its supply after 30 min says "30 mins", not "15 min".
- A bay that fills slowly is no longer reported as NO FLOW or a "possible stuck sensor". A slow, steady rise over an
  hour counts as filling. "Stuck sensor" is now said only when the reading never changes; otherwise the alert says
  "no rise — water is not arriving".
- The trade-off: if a fill stops part-way (a door jams shut), NO FLOW can take up to about an hour longer to arrive.
  A door that never lets water in is reported as before.

## 2026.11.77

- Behind-the-scenes tidy-up on the Paddocks page. Nothing you see changes.

## 2026.11.76

- **The Alerts list on Diagnostics & Logs now shows each alert.** In 2026.11.75 every row of the new list showed as an
  empty line: the alerts were recorded, but the list could not draw them. Each row now shows the alert, its paddock, and
  "not sent" when it reached nobody; tap it for the full message. The list also sits in the same box as the Activity
  list below it.

## 2026.11.75

- **Every alert is now kept, and you can look at it again.** Diagnostics & Logs has a new **Alerts** list: every alert PWM
  tried to send in the last 24 hours, 7 days or 30 days, newest first, for any paddock and any alert, not just pumps. Tap
  one to see the full message, what it was about (the door, bay or pump), who it went to, and every time it was sent. An
  alert that reached nobody is listed too, with the reason (for example, no notification group is ticked for it). Alerts
  are kept for 90 days.
- **The two Pond alerts that looked the same on your phone now say different things.**
  - A door Pond wants open that has not opened: **POND: DOOR NOT OPEN**, "Check K12 B1 supply".
  - A supply channel sensor Pond cannot read: **POND: CHANNEL UNREADABLE**, "Check channel sensor K12 B1".
  - Every notification group that got the old alert gets both, and a group set to critical stays critical.

## 2026.11.74

- **Pond no longer sends "door or board not responding" for a door resting at its slider.** Since 2026.11.73, Pond opens a
  door only as far as its slider, but it still expected the door to be fully open. So it alerted every 30 minutes for each
  such door, and kept re-opening it. A door at its slider now counts as open.
- **Flush now alerts on a door stuck well below its slider.** Before, a door with a slider counted as open at any position, so
  a door stuck at 40% under a 95% slider was never reported. That was a real fault being hidden: Flush now re-opens it and
  tells you, as it does for a shut door. A door within 2% of its slider counts as there.

## 2026.11.73

- **Pond now opens a bay door only as far as its slider.** If a door's slider is set to 30%, Pond's automatic opens stop at
  30%, the same as Flush and the same as tapping Open yourself. Before, Pond opened the door fully. A door with no slider set
  still opens fully. Two safety opens still open the door fully, past the slider: Pond draining a bay that is over its
  maximum (bank protection), and an overflow.

## 2026.11.72

- **Includes everything in 2026.11.71** (below), which was not released on its own.
- **Pond bays on the map are coloured by their water level.** A bay below its minimum shows as low and above its maximum as high,
  the same as Flush. Before, a Pond bay waiting below its minimum could still show green.
- **A door named the same as its bay reads once.** "B-01 (B-01)" is now just "B-01". A door with its own name still shows the
  bay in brackets, for example "Top gate (B-01)".

## 2026.11.71

- **Arming takes over the doors.** If someone moved a door by hand in the last 10 minutes, arming that paddock's Flush or Pond now
  takes the doors straight away instead of waiting out the 10 minutes. Doors in other paddocks keep their hand hold, and a door
  moved by hand after arming is still left alone for 10 minutes.
- **A drain door that can't report its position** now counts as open once the bay's level is 5 cm below its minimum (or reads
  0 cm when the minimum is under 5 cm) for the bay's settle time. A little seepage no longer counts as the drain open.
- **A door that doesn't move** gets 10 tries and one alert for each new command, including part-open Flush stages.

## 2026.11.70

- **A bay fed from outside your farm** (for example a Murray Irrigation outlet, with no PaddiSense door) now runs its fill, hold and
  release from its depth sensor in Flush and Pond, and then hands over to the next bay. PWM sends nothing to a door that isn't
  there, and the false "board not responding" alarm is gone. If outside water puts it over its maximum, you get the normal
  over-maximum alert, saying the supply isn't a PaddiSense door so it must be closed by hand. Each alert group decides whether
  that alert is critical.
- **A last bay with a sensor but no door** sends no commands and no "check the board" alerts. When its hold is done, the Flush
  Complete alert says its water is held and to let it out by hand.
- **A drain door that can't report its position** counts as open once the bay's water level starts falling at its sensor. If the
  level never falls, the flush keeps waiting. A door that doesn't take a command is tried 10 times, then you get one alert.
- **No door button where there is no door:** a board with a sensor but no actuator no longer shows a door button on the map. Its
  depth still shows.
- **Gate setup:** the bay list only offers bays with a free door, grouped by paddock in bay order. Picking the bay a door drains
  from fills in the next bay down for you. A gate that would send water round in a circle is refused.
- **Alerts:** each ticked alert in a group now has two choices, Normal alert or Critical alert. Each group has two test buttons,
  "Test — normal alert" and "Test — critical alert", so you can hear exactly what a critical alert does on your phone. On Android,
  critical alerts now ring through silent mode and Do Not Disturb. After updating, refresh the Notifications page once.
- The activity log no longer fills with "activated the PWM licence" every few minutes.

## 2026.11.69

- Critical alerts are now set for each alert group. In the group editor every alert you tick has its own Critical switch, so the
  owner's group can get Blow Out Risk as a critical alert (it rings through silent and Do Not Disturb) while a support group gets it
  as a normal alert. Someone in both groups gets the alert once, as critical. Your current choices carry over to every group.
- A paddock whose bays are all fed by an outside water company (and has no drain gate) now says so on the map, instead of
  showing an empty list.

## 2026.11.68

- A bay whose supply comes from outside your farm (for example a water company's outlet, with no PaddiSense board) no longer shows a
  supply door on the map's door buttons. Its water depth still shows as before, read from the board on its drain door.

## 2026.11.67

- Level graphs for bays, channels and pumps now fit the readings of the period you pick (1 h, 6 h or 24 h), so a small rise or fall
  is easy to see. The graph always covers at least 2 cm. The Min and Max lines are no longer drawn on the graph.

## 2026.11.66

- Irrigation History now counts an irrigation only when a bay reaches its minimum level and holds it for that bay's settle time (set
  under Response times in paddock setup). Days on water start from that moment and end when the bay stays below its minimum for the
  same time. A bay with no minimum level set is listed as not counted. Past dates are worked out again under this rule.
- Gate setup: the "door 2" note for a gate shared by two bays now shows only when the two bays' door 1 is not shared as well.
- Status badges are easier to read in light and dark.

## 2026.11.65

- Behind the scenes: PWM's public health check now shows only whether it is running, its database and its version.

## 2026.11.64

- Pumps: if a pump was running when PWM lost its board, PWM now reminds you every 30 minutes while the board is still unreachable, because PWM cannot stop that pump until the board is back. It is a new alert on the Notifications page ("Pump board still unreachable — reminder"). Choose who gets it and whether it is critical there; it starts as not critical. Groups that already get "Pump board lost while running" get it too.
- Paddock Setup: each bay's card is now titled "Response times" (it holds the Flush settle as well as the Pond times).

## 2026.11.63

- Paddock Setup: under each bay's response times, the note that the door settle time applies to both Flush and Pond is back.

## 2026.11.62

- Paddock Setup: each bay has a new response time, **Flush: settle at min** — how long the bay must stay at its minimum before its flush hold starts (default 5 minutes). Raise it if a water bulge reaches the minimum early.
- Paddock Setup map: click a paddock whose automation is off to enable it right there, and its card scrolls into view in the list.
- The activity log now says which response time was changed, and from what to what.

## 2026.11.61

- Paddock edit: the Supply channel sensor picker and its reading now fit inside the panel.
- Paddock edit: each bay stands out as its own block, so you can see where one bay and its gates end and the next begins.

## 2026.11.60

- Ready for Farm's bay Merge: when two bays are merged in Farm, PWM moves the merged bay's gates and boards to the bay that is kept.

## 2026.11.59

- The bay's **Supply channel sensor** is now always shown on the bay page, with the reading it is using right now under it.
- The bay's own depth box is now called **Bay depth sensor**, and channel boards in its list are marked as channel boards.
- Safety: if a bay's depth is read from a channel or pump board, the bay's offset buttons no longer change that board's
  offset — set it on Channel Setup or Pump Setup instead.

## 2026.11.58

- New: a bay can be given its own **Supply channel sensor**. Open the bay, then "Supply channel sensor — pick it here", and choose any depth sensor on any board: a pump board, a channel board, or another bay's gate. Pond and Flush then judge the supply channel from that sensor. Use it when the bay's supply gate has no sensor of its own in the channel.

## 2026.11.57

- No change you will see. Behind the scenes, how long PWM has been running is now shared with Core over the box's private, signed connection (groundwork for taking it off the public health page).

## 2026.11.56

- Fix: Pond now fills a paddock whose depth sensor also stands in for the supply channel (one sensor for both). It opens below the minimum and closes when covered. Its line in Diagnostics says "backflow not checked", because there is no separate channel reading to compare.

## 2026.11.55

- Diagnostics: pump lines read in plain words, e.g. "Recycle Pump started by ADB". Tap "details" for "ADB switched on Recycle Pump from the PWM screen".
- Fix: a door tapped while its board is offline no longer keeps the automation off that door for 10 minutes.
- Fix: a paddock whose bays are all switched Off now reads Off.

## 2026.11.54

- Fix: a door you open or close from the map is now listed under its board in Diagnostics, and the 10-minute "a person just moved this door" hold now holds after PWM restarts.

## 2026.11.53

- Diagnostics: the licence and user-list check every 5 minutes no longer adds a line each time — only a real change does, and the repeats already there are cleared.
- Diagnostics: door lines read in plain words, e.g. "Bay Gate is closed (0 %)". "Moved at the board or from Home Assistant, not by PWM" means PWM did not send that move.
- Diagnostics: when a board loses Wi-Fi, its No-WiFi action is now listed once it is back: it closed or opened its door, or held it because the door is in Manual.
- New alert, "Door moved by hand": a door whose automation is running started moving without PWM asking. Tick it on the Notifications page.
- New alert, "Board acted on Wi-Fi loss": a board lost Wi-Fi and its No-WiFi action moved its door. A door in Manual always holds.

## 2026.11.52

- Paddock Setup: every paddock has an Edit button, even before it is switched on. Edit opens Gates & Boards first, with "+ Add gate" at the top, and each gate says "Tap to set its board".
- Flush: when a bay shows "Burst?" because of a door you know leaks, tap "Accept burst risk — this flush" on the map's Flush Timers. That bay gets no Blow out risk alert until the flush ends.
- New alert, "Bay reached its minimum level": once per fill, as the water comes up past the bay's minimum. Tick it on the Notifications page.
- New per-bay "Receive Calibration Alerts" on the map's Sensor Adjustment: an alert at every 1 cm in the 5 cm below the minimum while you set a sensor up. It stays on until you untick it. The "Calibration alerts" line on Notifications decides who gets them.

## 2026.11.51

- Greyed-out test buttons on a phone are easier to read.

## 2026.11.50

- Sliding a held door DOWN now moves the door down to where you let go (it could stay where it was).

## 2026.11.49

- Sliding a held door now stays where you leave it while the door moves (it used to jump back for a moment).
- The activity log no longer shows a gate's rules as computer text — it says e.g. "changed gate MC-02's rules".
- On an iPhone, the drop-down boxes on Diagnostics and other pages are full thumb size.

## 2026.11.48

- The map opens on the paddock you looked at last (or All), instead of always the first one.

## 2026.11.47

- Each pump card now shows **Run today** and **Pumped today** on the front, without opening it.
- Adding a new offtake rule to a gate no longer changes every row — new rows start sensibly (closed if everything else is open, otherwise open).
- The activity log names the person who made each change and says what changed in plain words; repeated lines are gone.
- The door popup reads e.g. "Open 85%", and "Held at …" while you slide a hold.
- On a phone, the device test buttons no longer cut their names off.

## 2026.11.46

- **Pond starts like Flush.** Tap onto Pond and the button shows "Automation starts in 30 s" straight away — tap again in that time to turn it Off before anything moves.
- On Paddock Setup the Automation switch and Edit button now sit one above the other, so "Automation: Enabled" is never cut off.
- The door popup now says e.g. "Stage 1 · 50% · 32 mins left" during a Flush stage (it showed "[object Object]").

## 2026.11.45

- A gate set up before the offtake table could not save new settings (an error about "Hold"). Fixed — its Hold rows save as they were.
- A door that is partly open no longer shows as 100% open for a moment on the map or the device page.
- The gate's activity line now says what its offtake rule decided (for example "0/3 open — its offtake rule says open") instead of "partial demand".

## 2026.11.44

- **Name your doors.** The Name you give a gate in the gate form now shows on its door button and popup, e.g. "Spur feed (B-04)".
- A door resting at a Flush stage now reads the same on every page (for example **OPEN 85%**), and the next tap goes up.
- **Overflow into a paddock.** A channel's overflow can now open a bay supply door fully (for example K12's) to let water into a paddock;
  when the channel is safe again the door goes back to where it was. A door you have held stays where you put it.
- **A held door still obeys your buttons.** Move it from 50% to 40% and it stays held at 40% — only the automation is kept out.
- Switching a paddock out of Flush now warns you if another paddock's flush is waiting on one of its bays to finish.
- The Pond button reads **Pond** while you have 10 seconds to change your mind.
- Coming back to PWM in the app signs you straight back in when you have nothing unsaved on screen.
- **Paddock Setup:** each paddock card has its own **Edit** button beside the automation switch; **When the Automation Ends** is three
  clear buttons.
- Times now read in hours and minutes (for example **4 hrs 40 mins**, not 4.7 h).

## 2026.11.42

- **Hold a door where you put it.** On a door's popup, turn on **Hold here**: the door goes to the slider % and stays there — Flush, Pond, gate Auto and the bay's mode leave it alone until you turn Hold off (handy for a bay door that also feeds a spur). The map shows "Held at 40% by <name>". The bay's other doors carry on as normal.
- In Flush, **Done** on the Flush Timers card now opens the next door through its stages (for example 40%, then 80%), the same as when the timer runs out.
- Door buttons with Flush stages now go **closed → 40% → 80% → OPEN**, with a tap while moving to hold and the next tap to close. After a hold, the next tap goes the right way even after the page reloads or from the other bay's button.
- A phone map that loses its connection mid-read now catches up within 15 seconds instead of showing an old door position.
- On the channel page, setting a gate to **Auto** now asks first. Switching to Manual is still one tap.
- On Paddock Setup, turning a paddock's automation on or off now asks first.
- On a phone, **Back** in Channel Setup and Pump Setup steps back one level (section → gate → channel) instead of leaving the page.
- The Pumps page remembers which pump card you had open.
- A channel board with no depth sensor no longer shows a depth badge on the map.
- Many small fixes from today's audit: number boxes that keep what you type, saves that keep you where you were, ± taps that add up into one change, and plain words when a board does not answer.

## 2026.11.41

- After you set **Flush**, the button now counts the 30 seconds to change your mind, then shows **Checking supply — 60 s** while PWM makes sure the supply stays above the top bay. If the supply is not there yet it says **Waiting for supply water**.
- **Paddock Setup** is tidier: Bay control, When the Automation Ends and each bay's response times are their own cards — open only the one you need. Saving keeps you where you were.
- **Device Setup** on a phone: you can now type a number into Reading every and Smoothing without the keyboard closing.
- On the channel page, a gate's ⚙ button now takes you straight to that gate on Channel Setup.
- The Activity list names the paddock and bay you know, such as "paddock 30 Bay 2", not an internal id.
- Two new pump alerts you can choose on the Notifications page: **Pump stopped by Low Supply protection**, and **Pump stopped — supply sensor wire fault**. Anyone who already got "Pump stopped — not by PWM" gets both.

## 2026.11.40

- New **Activity** list on the Diagnostics page: every change anyone makes in PWM, who made it, and what it changed from and to. For example, "Peter adjusted bay B-02's depth sensor offset from -36.2 cm to -37.2 cm".
- Door, gate and pump moves now read in plain words, such as "Flush closed RB-031 drain 1". Tap **details** on a row to see the technical record.
- Filter the list by type of change, by person, or by board.
- Activity is kept for one year.

## 2026.11.39

- If you open or close a gate or bay door and its board does not answer (for example its Wi-Fi just dropped), PWM now sends you an alert after 2 minutes if it has not moved, and sends your command once more when the board is back online. It never re-sends over a newer command or while the System is OFF.
- New alert: "Bay door did not move". Anyone who already gets "Channel gate did not move" gets it too.
- PWM now waits for its database when the box starts up, instead of stopping and restarting.
- The paddock history now shows which button turned a paddock Off.

## 2026.11.38

- Fix: when the farm Wi-Fi goes down, each channel gate's board now follows that gate's own mode — a gate in Auto acts, a gate in Manual stays where it is. On a board driving two gates the second gate is no longer missed.
- The paddock map now shows a bay's depth down to -20 cm (was -10 cm). The real reading is unchanged.
- Administrators can also see the farm's board hotspot password and board page login on the Devices page.

## 2026.11.37

- When the farm Wi-Fi goes down, a door that is not in Flush or Pond (or a channel gate not in Auto) now stays where it is. Each board needs flashing once for this.
- An electric pump whose board lost power now shows "Stopped" and why, instead of an unknown state. It does not restart by itself.
- Farm Owners: the Devices page shows the farm's board hotspot password and the board page login, for standing at a board with no Wi-Fi.
- In Flush, a door with an open limit set on its slider (say 5%) now opens only to that limit and stays there.
- In Flush, a door's button also offers its gate's stage positions (for example Close, Hold, 30%, Open). Picking one holds the door there for that stage's time, then the Flush carries on.
- A channel door whose board goes offline now shows where it was last seen, greyed out, and its depth box says Check Sensor — Board offline.

## 2026.11.36

- A channel gate in Auto that you move from its card now stays where you put it for 10 minutes before the automation can move it back.

## 2026.11.35

- A new paddock now closes its supply when the automation ends (you can still choose "Leave every door where it is" on Paddock Setup). Paddocks you already have keep their setting.
- After "Done — next bay" in Flush, the next bay's door no longer says "By hand".
- On a computer, the bar at the top of each page now shows the page's name.

## 2026.11.34

- Water Depth is shorter: each bay shows its Min, and Max as one line you tap to change.

## 2026.11.33

- No change you will see: internal checks updated for the plain-words messages in 2026.11.31.

## 2026.11.32

- A viewer is no longer offered "Override Supply" either, and every remaining message that could show the system's raw words now says why in plain words.

## 2026.11.31

- A channel gate you move by hand now stays where you put it for 10 minutes, then Auto takes it back. Overflow protection still acts at any time.
- Messages say why something was not done in plain words — never "Insufficient permissions" or "CSRF token required".
- A viewer is no longer offered the paddock mode change; the button says the role can view it, not change it.
- The depth graph shows "Min" and "Max" on their own lines, clear of the scale numbers.
- Tapping "Username" or "Password" on the sign-in page now puts you in that box.

## 2026.11.30

- Paddock Setup: a "water comes from" list you have open no longer closes on you while the page finishes loading.

## 2026.11.29

- **"Leave every door where it is" now really leaves them — the supply too.** A Flush on Leave never closes the paddock supply;
  pick **Close supply** if you want it shut at the end. The setting and the End of Flush card say so.
- **Starting a pump asks once.** Tap Start, answer Yes, and it starts — no second tap.
- **The automation question names the mode** — "start FLUSH?" or "turn POND OFF?".
- **One look for every + / − control**: + above, the number, − below. Water Depth now labels Min and Max.
- **Desktop pages sit in one centred column**, the same width on every page.
- Tidier pages: map labels no longer pile on each other, the depth graph's scale is whole numbers, the Irrigation History PDF
  lists newest first like the page, and a view-only login no longer sees buttons it cannot use.

## 2026.11.28

- **On duty** (Notifications page) now shows only you. Go off duty and back on for yourself; nobody can switch someone else off.

## 2026.11.27

- The door 2 rule (follows door 1 / Hand only) has moved off the door popup to **Paddock Setup**, on each bay's gate line, with its own Change button.
- **Irrigation History** can now be grouped **by date or by bay**. By bay lists B1 first, each bay's irrigations newest first, with its total time on water. The PDF and CSV follow the grouping you pick.
- Irrigation History fits a phone: the date boxes and download buttons no longer run off the edge, and the text is larger.
- The depth graph's numbers are larger and easier to read, and the axis labels no longer overlap or get cut off.

## 2026.11.26

- Settings you set once per paddock have moved to **Paddock Setup**: open the paddock to find "When the Automation Ends" and each bay's Pond times (Resupply, Close supply, Starvation, Settle after door closes).
- The map's Settings keeps what you change during a run: water depth, sensor offsets, Flush timers, and End of Flush (trigger bay and close delay).
## 2026.11.25

- The door window has one big door button that changes colour as you tap it: blue for Open, light blue for Hold, red for Close. It sends once you stop tapping.
- On every door, the first tap does the obvious thing: a closed door opens, an open door closes. Tap again for Hold, then the other way.
- Individual bay control is now set on Paddock Setup, not the operation page. Going back to whole paddock keeps any bays that are running.
- A flushing bay has a Done / Rearm button. Rearm sends the bay back to fill to its minimum and hold again — use it after fixing a depth reading that ended a bay too early. A finished bay can be rearmed too.

## 2026.11.24

- If the paddock above is in Pond, a flush below closes its inlet again at the end, so the ponded paddock keeps its water. While the paddock above is flushing, the inlet is left open as in 2026.11.23.
- In the door window, Close is red and Open is blue.

## 2026.11.23

- Tapping a door button no longer moves the door. It opens a small window with Open, Hold and Close, the door's state, and a slider for how far Open goes. The window stays open while the door moves; Back closes it without sending anything.
- The Flush / Pond button asks "Set automation on K13?" before it changes. After Yes it stays unlocked for 60 seconds.
- The Automation page shows who set a paddock to Flush or Pond, and when.
- A second door on a bay can be set to "Hand only", so Flush and Pond never open it with door 1 — for a door that runs to the main drain.
- A paddock fed through another paddock's drain never closes that door, whatever the "when it ends" setting is.
- End of Flush can be set while the paddock is Off, ready for the next flush.
- Long answers in a question box are no longer cut off.

## 2026.11.22

- A door shared by two paddocks that is part open now shows HOLD and its % on the phone. It could show a red CLOSED when the phone had missed the door moving.
- The "Override Supply" question has a Cancel button that leaves the flush waiting. Before, the only way out turned the flush Off.

## 2026.11.21

- No change you will see: a code check fix for the End of Flush bay list added in 2026.11.17.

## 2026.11.20

- Restarting a Wi-Fi access point from Core no longer sends "board offline" alerts for the boards on it while it comes back. If a board is still offline 2 minutes after the restart should have finished, you are told, and the alert says which planned restart it was.

## 2026.11.19

- Fewer alerts for a short Wi-Fi drop: a board or sensor must be offline 5 minutes before you are told, and several dropping together come as one notification.
- No "flush not progressing" while a bay is rising slowly, or while the pump feeding it is running and the channel is moving — the page says "filling slowly" instead.
- "No flow detected" waits an hour after a door opens, so water has time to arrive.

## 2026.11.18

- Pump Flow Rate is now per hour (ML/hr), and Water Pumped uses it as entered — a pump at 0.75 ML/hr for 215 hours shows 161 ML, not 6.7 ML.

## 2026.11.17

- When two paddocks are joined by a door, End of Flush lets you pick a bay in either paddock — e.g. K12's inlet can close when a K13 bay finishes. The page tells you if the other paddock is not flushing.

## 2026.11.16

- The Notifications page shows an Off duty end time in the same date format as every other page.

## 2026.11.15

- Maintenance: a shared logging component brought up to date. Nothing changes on your screens.

## 2026.11.14

- **"No response from the board" now says why it might be.** The Diagnostics command log shows how the board looked when it
  did not answer — online or offline, Wi-Fi strength, how long it has been up, its firmware and where the door was — and whether
  it answered a little later (it moved) or not at all.
- **A lost answer is easy to see.** When a board does not answer a command, a large orange warning appears at the top of the
  page instead of the small grey message. Tap ✕ to close it.

## 2026.11.13

- **No false "gate did not move" after a hand switch.** If someone moves a channel gate with the switch on its board, PWM no
  longer reports the command it had sent before as a gate that did not move.
- **Offtake checks read their boards reliably.** A gate's offtake rule no longer reports "cannot read" for bays whose boards are
  online.
- **Filter the diagnostics logs by board.** On the Diagnostics page, pick a board to see only its commands and the automation
  changes it takes part in.

## 2026.11.12

- **Pump hours "Today" are right.** A pump running overnight no longer puts last night's hours into Today; Today, Week, Month and
  YTD each count only the hours run inside them.
- **Service timers no longer gain hours.** A service item reset while the pump was running could later show more hours left than
  its interval. Each item now counts the hours the pump has run since you reset it, and resetting one item never changes another.

## 2026.11.11

- **Channel sensors are checked for lying too.** The overflow, pump-watch, downstream and pump demand-level sensors now get
  the same "unstable" and "drifting" checks the bay sensors have. While nothing on the farm is moving water, a channel
  reading that swings or creeps sends one alert to check that sensor. It only alerts; PWM keeps running.

- **No false "check the board" alert when the Wi-Fi blips.** If a board drops off the network for a moment during a Flush,
  PWM now waits up to 2 minutes for it to come back and sends the door its command then, instead of alerting straight away.
  A board that is still off the network after 2 minutes is alerted as before.
- **Off duty.** On the Notifications page, anyone can switch themselves off duty (a manager can switch anyone). Someone off
  duty gets no alerts at all until they are switched back on, or until the "back on at" time you can set. Nobody has to be
  taken out of a group.

## 2026.11.8

A security release on top of 2026.11.7. Everything in 2026.11.7 is unchanged.

- **Security fixes from an independent review.** One serious issue is fixed: a setting on a pump could have been used to remove
  files outside PWM's own boards. Several smaller hardening fixes are in too. Nothing to do on your side — update when it is offered.
- **A pump STOP always gets through.** Downloading a long Irrigation History report can no longer slow the controls down. If two
  reports are asked for at the same moment, the second one says so and asks you to try again.
- **Sign-in is fairer.** Wrong passwords typed somewhere else no longer lock you out of your own sign-in.

## 2026.11.7

A tidy-up release: every page was walked on a phone and checked by a second reviewer. Mostly wording, layout and alerts.

- **Questions are asked in PWM's own Yes / No box** instead of the browser's pop-up. For anything you can't undo, No is
  the default.
- **Alerts are calmer and clearer.**
  - Pond has its own alerts, separate from Flush. Check who receives them on the Notifications page; anyone who got the
    Flush ones gets the Pond ones too.
  - A bay riding its max is told once, not every few minutes. A board or sensor that drops in and out is one alert per outage.
  - "Not a fault" messages are no longer titled "Automation failure".
  - Doors are named the way you name them ("B2 supply").
  - One bay's alert no longer replaces another's on your phone.
- **When PWM gets no answer, it says so.** It no longer says "Error" for a change that may have gone through, and when PWM
  refuses something it says why, in plain words.
- **Pumps:** two pumps can't share one board, and a running pump can't be deleted or moved off its board. A new pump shows
  only what is needed until it is first saved.
- **The map** follows a mode changed on another phone. It no longer draws over the top bar, and messages no longer cover
  the door buttons.
- **Saving your phone's battery:** PWM stops checking for updates while the page is in the background, and catches up the
  moment you come back.
- **Farm:** if Farm can't be reached, PWM says so once and keeps showing your last synced bays. It no longer says "no bays".
- **Setup checks:** blank or duplicate names, negative numbers and similar mistakes are refused with a reason, instead of
  being saved or failing silently.

## 2026.11.6

- **Flush no longer shuts a running inlet when it starts.** If the paddock inlet is open and its supply reads above 0 during
  the 30 seconds, it stays open. Every other door still closes.
- **Override Supply:** if the inlet's supply sensor is offline or reads 0 or below, the Flush button on the map becomes
  "Override Supply". Press it to start the flush anyway — over max and the end-of-flush timer still work as normal.
- **Paddock Setup on a phone:** a long paddock name now sits above its Automation switch instead of being squeezed beside it.

## 2026.11.5

- **Fixed:** a board named with a leading zero in Home Assistant (RB-034) and without it in PWM (rb-34) now reads as the
  same board instead of showing offline.
- **New board:** each board type now shows the name the new board will get, and its friendly name starts as that name so
  the two match. (The name box had been stuck on "…".)
- **Change a board's type:** on the Devices page, a board's Board tab now has a Type picker (bay, channel gate or pump).
  Save, then flash the board. A board that is still assigned somewhere must be taken off there first. The board keeps its name.

## 2026.11.4

- **Fixed (important):** with a network integration such as UniFi Network in Home Assistant, the Devices page could still say
  "PWM can't read part of this board" for pump and channel boards. Every way PWM finds a board's readings now ignores devices
  and entities from other integrations.

## 2026.11.3

- **Fixed (important): adding a network integration such as UniFi Network to Home Assistant could make every board show
  offline and stop gate automation.** PWM now only ever treats an ESPHome device as a board, whatever else reports the same
  network address or name.
- **Overflow protection keeps working if PWM's database stops answering**, and the overflow alert still reaches your phone.

## 2026.11.2

- **Notifications are grouped.** Pumps, Pump maintenance, Channels, Paddocks — Flush, Paddocks — Pond, Boards & sensors and
  System each have their own heading. A farm with no pumps or no channels is not shown those alerts, and is not warned that
  nobody gets them.
- **Simple view now shows the paddocks only** — the Notifications tile is no longer in it.
- **Irrigation History lists your enabled paddocks.** Tick "Show all paddocks" to pick any paddock.
- Fixed: the Notifications page could fail to say which alerts reach nobody when a pump maintenance item had no group.

## 2026.11.1

- **Simple view for operators who only run paddocks.** The farm owner ticks "Simple view in PWM" for a person on Core's access
  page. That person sees Paddocks and Notifications only, with bigger buttons. The paddock settings (depth, sensor, timers)
  stay. A "Full view" link at the bottom of each page switches back.
- **Pumps and Channels are hidden on a farm that has none.** Pump and channel setup are always there.
- **Hold a door button for 2 seconds to open the % slider.** A short tap opens or closes the door as before, and a hold no
  longer also taps the door.
- **A door is not moved when one board answers for two board records.** The tap says which two records share the board.
  Stop always works.
- **Paddock Setup warns when two bays read the same depth board.**

## 2026.10.170

- **A channel gate now closes when the channel below it is full, whatever its upstream offtakes say.** Before, a gate with
  its upstream offtakes switched on never listened to the depth below it. The gate card says when the offtakes were overruled,
  and the gate stays closed until the channel below drops under its open level.

## 2026.10.169

- **Tapping Open on a door that is opening in stages opens it fully.** The stages are cleared, and the door stays open until it
  is closed or the bay is set to Flush again.
- **A paddock fed from the bay above it now gets its water.** When a paddock's inlet is the drain of a bay in the paddock
  above, Flush no longer compares the two bays' levels, which are measured from different floors. It opens the inlet.
- **Water Depth is one card per bay.** Each bay shows −1 / +1 above its Min, then Min and Max together, then −1 / +1 below
  for Max. The ±5 buttons are gone.
- **Flush always has a trigger bay.** The "none" choice is gone. The inlet closes after the trigger bay completes, plus the close
  delay.
- **New page: Irrigation History.** Pick a paddock and dates to see each time water covered its bays (depth above 0 cm for at
  least 30 minutes): when each bay went on and off water, the time on water, the peak depth, and whether it was a Flush, Pond
  or Manual watering. Download it as a PDF report or a CSV. It is on the home page and in the menu.
- **Channel and pump depths have a history graph.** Tap a channel gate's depth on Channels, or a pump's supply depth once its
  card is open, for the same 1 h / 6 h / 24 h graph the bays have.
- **Upstream Offtake reads on a phone.** Each combination is its own small card, with what this gate does on a row underneath.
- **The door buttons no longer say "tap twice to …".** A single tap's hint ("tap to open") stays.

## 2026.10.168

- **Flush and Pond start 30 seconds after you set them, and the button counts down.** Nothing moves for 30 seconds (it was 1
  minute), so a mis-tap can be changed. While it counts, the paddock's mode button says "Automation starts in 30 s", counting down.
- **The pump card shows the shutdown time left.** While a shutdown timer runs, the Timers button says "Shutdown in 01:23:45",
  counting down.
- **The Automation page shows each door's Flush stage**, as the door button does: "Supply · Stage 1 · 50% · 32 min left".

## 2026.10.167

- **The shutdown timer's + and − work on every pump.** On a pump that had no shutdown timer, + now sets one (and on a running
  pump it starts counting straight away and the pump board is told). − on a pump with no timer says so under the clock.
- **Upstream gates: Open, Close or Set to a percent.** Each combination row on a channel gate's Upstream Offtake now says
  Open, Close or Set to __% open. "Leave" is gone: a row you had set to Leave now reads "Hold where it is" — the gate stays
  where it is — until you choose Open, Close or a percent.
- **A pump stopped by its board restarting says so.** If a board restarts (for example during a firmware update) the pump
  stays stopped — PWM does not start it again — and the Pumps page says "Stopped — the board restarted". Before you update a
  board whose pump is running, the board page warns you: "Pump … is running — updating its board will stop it".
- **Pump boards: no more Wi-Fi action choice.** A pump board always stops the pump after its "No-WiFi Response Time"
  (0 = keep running) — the hold / close / open choice it showed did nothing, so it is gone after the board's next update.
  Gate and door boards are unchanged.
- **Pump Setup is tidier.** The Live Status card is gone (the Pumps page shows it), Live Settings is now **Pump Protection**,
  the sensor offsets have their own **Sensors** tile, and each service item is its own card.
- **The Low Supply minimum is described accurately.** A running pump stops 3 to 4 minutes after the water drops below it.
- **The board page's Firmware card lists every module** with its version, and says when one differs from this release.

- **Door buttons:** after you tap HOLD the button stays on HOLD while the door stops, instead of flicking back to Opening / Closing.
  The % on a moving door now starts when the door actually starts moving and follows the board.

- **Flush can open a door in steps.** On a gate's edit card, set Flush opening stages — for example 50 % for 60 minutes, then
  80 % for 30 minutes — and when Flush opens that door it goes there step by step before opening fully, so the bay does not
  scour. Leave it blank and the door opens fully straight away, as before. One stage is fine. The door's button shows
  "Stage 1 · 50% · 32 min left". Only Flush uses it; Pond and your own taps open the door straight away.

## 2026.10.166

- **Upstream gates: you decide each combination.** On a channel gate's Upstream Offtake, tick up to 4 gates or bays above it.
  PWM lists every open / closed combination of them, and for each you choose what the channel gate does — Open, Close or
  Leave it to the other rules. Your existing setting is shown as the table and keeps working exactly as before until you
  change a row.
- **Gates and sensors are named by their bay.** The Downstream Demand and Pump Watch sensor lists, and the gate rule lists,
  now say "K13 · B-01 supply" or "K13 · B-01 depth" instead of a board name like rb_011.
- **A deleted bay in a gate rule is explained.** If Farm replaces a bay that a channel gate's rule was watching, the gate's
  page now says that rule is not running and why, and offers a button to use the new bay. The alert says "Offtake bay
  deleted" instead of "Sensor offline".
- **A new board shows up straight away.** A board you add while PWM is running is recognised within seconds — no restart and no Discover needed.
- **A door you close right after stopping it** no longer says "No response" while it is about to move.

## 2026.10.165

- **Paddock Setup is clearer.** "Compare with Farm" shows what differs and changes nothing. Each "Fixed to match Farm" entry says when it happened. If PWM can't reach Farm when you choose a paddock, it says so and offers Retry.
- **New bays always get their own permanent id**, so a bay can never take over another bay's gates or board. Bays are drawn in Farm; PWM's old split-into-bays tool is gone.
- **The depth key** shows on the All tab only, so a single paddock has more room.
- **Pump Low Supply minimum** now steps 1 cm at a time (it stopped at 5 cm).
- Clearer words on the map, Automation, Notifications and Devices pages.

## 2026.10.164

- **Hold now always stops a bay door.** Tapping a moving door to HOLD it could be missed when the door's position had not caught up yet — the door kept going, or the next tap closed it instead. A HOLD tap now always stops a door that is moving, and the door buttons still work the same way otherwise.

## 2026.10.163

- **Paddocks always match Farm.** On some farms the Paddock Setup list and the map could point at the wrong paddock (enabling one
  paddock turned on its neighbour). PWM now links each paddock to Farm only by Farm's own permanent id — never by its name — and on
  the next Sync fixes any paddock that was crossed, keeping its bays, gates and settings. What it fixed is listed on Paddock Setup
  under "Fixed to match Farm". A paddock it cannot be sure about asks you which Farm paddock it is.
- **Door buttons say what a tap does.** Each door button keeps its state and colour, with a short line under it — "tap to open", "tap twice to open", "tap to stop".
- **A paddock's automation is a clear switch** on Paddock Setup: "Automation: Enabled / Disabled".
- **The map's depth key** now reads below min / in band / above max, grey for not live, red "--" for check the sensor.
- **Pump alerts:** on a new farm "Pump did not start" and "Pump NOT stopped" are critical by default; an existing farm keeps the setting it already had.
- **Maintenance alerts** arrive once a day at pump start, and only to the group that ticked them.
- Tidier pages: titles on every setup page, the Water Chain findings on the phone, consistent buttons and spacing.

## 2026.10.162

- **Flush is safer around full bays.** If any bay in a running Flush goes over its maximum — including one that has finished its turn —
  the paddock inlet now closes, and reopens once those bays are back under maximum and the bay taking its turn still needs water.
- **The Flush inlet waits for steady water.** It opens only after the channel has stayed above the top bay for a full minute, so a
  flickering reading can no longer open it early. The map shows the countdown.
- **If a bay's sensor stops reporting mid-Flush,** you get one clear alert; the inlet keeps running as you set it.
- **Sign-in:** if your session has ended, PWM now offers to sign you back in instead of saying you lack permission.
- **Small fixes:** the Water Chain page tells you on a phone that it is set up on a computer or tablet; "Activate Licence" with an empty
  code now asks for the code; alert checkboxes are easier to tap on a phone.
- Behind the scenes: every command now goes through PWM's control core (the groundwork for an even more robust controller).

## 2026.10.161

- DEV build for testing — not released to growers.

## 2026.10.160

- **Settings on the Paddocks map opens again.** In 10.159 it stopped responding from your second visit to the map; fixed.

## 2026.10.159

- **The Paddocks map draws straight away on second and later visits.** Your paddocks, bays, pumps and channels are kept
  on your phone or computer, then checked with PWM in the background — anything that changed is redrawn without moving
  your view.
- **The satellite picture is kept on your device**, so the map does not download the same imagery every time you open it.
- **A paddock that is Off is no longer checked every 10 seconds** while you look at it; switching it on picks the checks back up.
- **PWM now measures how long its pages take to load** (kept 30 days) so the next speed work goes where it is needed.
  Nothing about the buttons has changed.
- **Pump firmware 2.2.8: a pump that fails to start no longer leaves its light (or other follow-the-pump relay) on.** The
  board now gives up on the start itself, lets go of the start relay, and its last stop reads "did not start". Reflash the
  pump board from ESPHome to get it.

## 2026.10.158
- **Security update** to the bundled root-certificate list.

- **When a gate can't be saved, PWM says why** ("Not saved — …"), and the reason is kept in the log.
- **Removing a bay Farm has dropped now lists what goes with it** — its doors, depth sensor, gates and automation — before you confirm.
- **A bay split or redrawn in Farm keeps its doors, depth sensor and automation in PWM** — it no longer comes back as a bare "B-01 2"
  with the original deleted.
- **A bay door on a board whose gate has its own name (e.g. "Spur Gate") now opens, closes and shows its state.** Choosing an
  actuator the board does not have is refused when you save, with the gate the board does have.
- **Stopping a pump whose engine runs down now shows STOPPING…** while PWM waits for the board to report stopped, instead of
  "No response — it may still be running". If it never reports stopped you get the "Pump NOT STOPPED" alert, as before.
## 2026.10.157
- **Paddock sync with Farm is stricter and more honest** — "Check mirror" now shows every difference (a bay under the wrong
  paddock, a duplicate, an unlinked record) instead of "exact"; two farms with the same paddock name can no longer swap bays,
  boards or automation between them; a paddock with no farm says "(no farm)".
- **Paddock names and outlines follow Farm** — a paddock renamed or redrawn in Farm now updates in PWM on the next Sync, and "Check mirror"
  says when PWM is out of date instead of reading 100%. After updating: Paddock Setup → Sync Farm, then Check mirror.
- **Hub:** Automation and Diagnostics & Logs sit together under "Automation & Diagnostics".
- **Firmware is never rolled back to an older version** by a PWM update.
- **The "TEST Drop WiFi" button is gone from farm boards** — it was a bench tool.
- **"Board battery low" is now a PWM alert you route in Notifications** — before, a board told every Home Assistant user directly.
- **PWM now tidies its own history:** depth and audit records older than 2 years, and command/state logs older than 1 year, are
  removed once a month, so the database doesn't grow for ever. Recent history is never touched.
- **Resetting a pump service item now resets it to the full interval** — it could come back part-used (e.g. 24 h of 50) if the pump
  was running or had a run still open, and the warning stayed on the card.
- **Door buttons no longer say "automation back in 10 min" when the bay's automation is off.**

## 2026.10.156
- **The STARTING… / STOPPING… countdown on a pump button ticks every second** instead of jumping every 10 seconds.
- **Pump maintenance alerts** — each service item can warn you a set number of hours before it's due and alerts when it's overdue;
  fuel can warn at one level and alert at a critical one. While anything is overdue or critical, you get a reminder every time the pump
  starts (the pump is never stopped). Each item is its own alert in Notifications ("Pump 1 — Change oil", "Pump 1 — Fuel") so you choose
  who gets which. The pump card shows amber / red pills, and Pump Setup shows each item's last resets.
- **No more "slow fill" / "slow drain" warnings or map pills** — water moves at the speed it moves. Burst risk, a door that didn't move,
  and a flush that isn't progressing still warn you.
- **Auto Demand's level stop checks twice** — it stops the pump on a second reading over the level (about 30 s later), so a splash no
  longer stops it.
- **Clearer screens:** one date/time style everywhere, a board's Connected / Offline / Unknown chip wherever it's named, a part-open door
  says HOLD, bigger text and tap targets on phones and tablets, and the number keypad where a value can't be negative.
- **Each board shows the version of every firmware module it runs** (W08 → the board's firmware), and says when one needs a reflash.
- **If Home Assistant stops answering,** PWM stops trusting readings from before the outage after 3 minutes.
- **No more double entries** — two taps on refuel, add water, add gate, save group or Discover record once.
- **A page that could not load says so and tries again**, instead of looking empty. A refused change shows PWM's reason.
- **"Tap again to start" never sends a stop** if the pump started meanwhile.
- **Debug logging switches itself off after 30 minutes** and no longer changes a sensor's reading.
- **A depth sensor calibrated with two identical points is refused** instead of silently disabling low-supply protection.
- **Tidier add-on:** the unused "GitHub token" option is gone, and bench tools can never be switched on in a grower install.
- **Safer behind the scenes:** tighter checks on door positions, calibration numbers and alert targets; a gate save can no longer undo a
  change made at the same moment; more phones than the live limit take turns instead of getting an error.
- **Adding sensors to a board** — one "+ Add sensor" button now offers depth, soil moisture or battery voltage, greyed out when the board has
  no input left. Soil moisture boards now compile (it failed in ESPHome before).
- **Boards ride out a flaky Wi-Fi link** — a quick drop and reconnect no longer triggers the board's "lost Wi-Fi" action. Pump firmware 2.2.7.
- **Smaller, cleaner update** — test files and developer tools are no longer shipped to growers.
- **Discover never wipes your board list by accident** — if it would remove more than half your boards at once it removes none and shows the
  list; a manager presses "Remove these boards" to confirm. A board whose file can't be read is always kept.
- **Board records are protected**: "Discover devices" no longer deletes boards when the ESPHome folder is missing or a file
  cannot be read, a board's settings save can no longer wipe its MAC or keys, and PWM will never overwrite ESPHome's
  `secrets.yaml` or a non-PaddiSense device file.
- **The map works without the internet map library** — it is now built in, and if the map ever cannot load, the page says so and
  the door and mode buttons still work.
- **Pump setup: the sensor offset ± no longer loses presses** or puts back an offset you changed on another page.
- **Overflow protection keeps its gate open if its sensor drops out while the channel is overflowing**, until the sensor reads safe again.
- **The "no overflow protection" question on a gate** can no longer be declined by accident — it asks "Set it up now" or "Decline overflow protection".
- **Coming back after the phone was offline** — no more "401" error: tapping a page signs you straight back in, and a save shows "tap here to sign back in" (what you typed stays on screen).
- **No "Drifting?" / "Unstable?" sensor alerts on a bay that is waiting for water** — a dry sensor is expected. Burst-risk alerts still fire.
- **The map shows a drained bay at −10 cm instead of a big negative number** (e.g. −35 with a deep-set sensor). Only the map changes —
  the sensor, alerts and automation still use the real reading, and the Sensor Adjustment card shows the real number while you set an offset.
- **Sensor offset on the paddock settings (Channel supply):** pressing + / − now shows the level moving again — it read "—" unless the board
  had Debug Logging on.
- **Pump Watch** holds the gate where it is when it cannot read its pit sensor (it could let another rule close the pit's feeder).
- **A pump board lost while running** — the alert now says PWM has **no control** over the pump until its board is back; the pump keeps running.
- **Pump firmware** mod-pump 2.2.6 / mod-low-supply 1.2.1 (Low Supply and its override hardened) — flash the DEV rig first.

**Sensors**

**Pumps**
- When a pump takes a while to report it's running, its button now says **STARTING…** instead of "not started" — and tells you only if it really didn't start.

**Flush**
- If a bay goes over its max during a flush, PWM now closes its supply and tells you. Once the bay has been back below max for 5 minutes the supply opens again and the flush carries on.

**Pond**
- After rain, when two bays next to each other are both over max, the door between them now opens only if the lower bay can drain away — the water runs straight through and out the bottom instead of piling into a bay that's already too full.

## 2026.10.155

**Access**
- If your account hasn't been given access to PWM, you now see a clear page that says so and who to ask, with a button back to the PaddiSense home page — instead of a white screen of text.

**Security**
- PWM only trusts Home Assistant's own add-on proxy to say who you are.

## 2026.10.154

**Paddocks**
- A paddock in PWM is tied to its Farm paddock for good — two farms with a paddock of the same name stay separate.
- A board PWM can't read shows as "unknown" on the map, not "offline".

**Notifications**
- Only a Manager or Administrator can add, change or test a notification group.

**Security**
- Built with the latest system security fixes.

## 2026.10.153

**Channels**
- Going back from a gate to its channel on a computer works again.

## 2026.10.152

**Paddocks**
- The Paddocks page on a computer now works exactly like the phone's.
- A bay that was deleted in Farm shows a warning and a Delete button right on that bay.
- Paddock names no longer cover bay names on the map.

## 2026.10.151

**Alerts**
- The short alert wording set on the development box is now the wording every grower gets.

## 2026.10.150

**Development only**
- The alert wording editor saves again, and says exactly which alert needs fixing if it can't.

## 2026.10.149

**Alerts**
- You are told if saving Pump Setup switches Auto Demand off, and if a scheduled start was dropped because the System was off.
- An overflow alert lists everything it did (gates opened or closed, pumps stopped).
- "Waiting for water" alerts no longer say Flush when it is a Pond.

## 2026.10.148

**Pond**
- If a supply Pond wants open is closed (by hand, by the board, or because the channel dropped), Pond opens it again — like Flush.
- You are told when the channel is too low to supply the paddock, or can't be read.
- A bay over its maximum always drains, even if the bay below can't be read.

## 2026.10.147

**Flush**
- When a bay is waiting on something, it says what — on the Flush Timers card and the Automation page (e.g. "Time's up — refilling to min").
- "Waiting" messages now give the real reason (e.g. "top bay unreadable").

## 2026.10.146

**Sensors**
- A sensor that drifts or bobs no longer stops the automation — you get an alert to check it, and the bay keeps running.

## 2026.10.145

**Pumps and channels**
- The pump card, Pump Setup and the channel pages on a computer now work exactly like the phone's.
- The shutdown timer steps by 15 minutes or 3 hours.
- Schedule Start always has a Clear button.

## 2026.10.144

**Browser**
- The Automation page on a computer shows what is running the same way as the phone. Flush and Pond settings live in one place: the map → a paddock → Settings.

## 2026.10.143

**Browser**
- The map page on a computer now works exactly like the phone's.

**Paddock setup**
- Gate icons show whether a gate is ready for water: blue = connected and has a board, red = not ready. One arrow = single gate, two = dual.
- Editing a gate shows the bay names in full.

## 2026.10.142

**Notifications**
- Alerts on your phone are short: what is wrong and where to look (e.g. "BLOW OUT RISK — Check K09 B-02").
- Each alert can be Critical — it cuts through Focus / Do Not Disturb — or Normal. Set it per alert on the Notifications page.

## 2026.10.141

**Map — paddock Settings**
- Every +/- control is the same: + buttons on top, the number, − buttons underneath, big buttons for a thumb.
- Each bay is its own boxed section with its name as a centred heading; Min and Max numbers are boxed.
- Opening a paddock leaves more room round the edge so no icon is cut off.

## 2026.10.140

**Burst / blow-out watch**
- Every bay in Flush or Pond is now watched for a bank that may have failed — there is no switch to turn on. Each bay has a "Settle after door closes" time (default 10 min) beside its Pond response times.

**Flush**
- When a Flush finishes its cycle it now does what "When the Automation Ends" (was "When switched Off") says for the doors. A door it could not close is an alert.
- Pressing a bay's offset no longer pauses the bay as a "venting fault".

**Map**
- Bay, channel, gate and pump icons move only after you hold them for 2 seconds. On the All map a tap no longer jumps to a paddock.
- Paddock Settings: clearer section headings and arrows; the +/- buttons are all one size.

**Phone**
- The Automation page shows what is running now — each Flush, Pond and gate on Auto, the step it is at, and its last decisions.
- The pump fuel gauge shows the hours left at the pump's usage.

## 2026.10.139

**Map — paddock Settings**
- Four sections: Water Depth (open first), Sensor Adjustment, Automation Actions, and Flush Timers while flushing — each bay clearly headed inside.

## 2026.10.138

**Map — paddock Settings**
- The Channel supply offset can be changed again (it was locked whenever the board's debug logging was off).
- "End of Flush Action" now holds the trigger bay, the close delay and what the doors do when switched Off.
- Bay cards are coloured: green done, blue flushing, grey waiting.

## 2026.10.137

**Map — paddock Settings**
- Each bay is its own card, closed until you tap it, with a one-line summary. The page remembers which ones you left open.
- A Min or Max you change now stays on screen.

## 2026.10.136

**Flush**
- "Done — skip" on a bay in a running flush marks it finished so the next bay takes its turn — handy when restarting a flush part-way through.
- A bay's Min can be set as low as -10 cm, so a bay can count as full earlier.

## 2026.10.135

**Map**
- A bay always shows its depth. If something needs a look, a small pill under it says what: Check sensor, Unstable, Drifting, Slow fill, Stale, or No reading.
- A bay filling slowly is no longer treated as a sensor fault.

**Buttons**
- Door buttons: tap through to the one you want — only that one is sent, a moment after your last tap.
- Offset + / −: tap as many times as you need — the total is sent once.

## 2026.10.134

**Flush**
- When a flush is waiting — for a shared inlet, a supply it cannot read, or a bay holding its level — it now says why.

## 2026.10.133

**Burst watch**
- Changing a bay sensor's offset no longer looks like water leaving the bay.

## 2026.10.132

**Water Chain**
- Links between bays now come from your gate setup and are watched for burst banks. You only draw the link from the channel into each paddock's first bay.
- Pick a paddock to see just its bays.

**Pump boards — new firmware (flash the board to get it)**
- Low Supply now waits until the supply has been low for 3 minutes before stopping a running pump.
- Low Supply Override is remembered if the board restarts — if you leave it on, it stays on.

**Phone**
- A pump whose board cannot be read says "Unknown". Pump icons can be dragged on the map.

## 2026.10.131

**Map**
- The depth history graph has 1 h / 6 h / 24 h buttons, and it is bigger on a phone.
- Channel gates can be dragged into place on the phone, as bays can.

## 2026.10.130

**Pump boards**
- Engine run-down only accepts a whole number of seconds (0 to 600). A start refused while the engine runs down says so.

## 2026.10.129

**Pump boards — new firmware (flash the board to get it)**
- New setting in the pump board's setup: **Engine run-down (s)** — how long the engine takes to stop after Stop. The board will not stop it a second time while it runs down, and will not start it again until that time has passed.
- A pump that the board stopped (for example on low supply) keeps that reason on its card.

## 2026.10.128

**Paddocks — Sensor Config**
- A new **Channel supply** card sits above Bay 1. It shows the live level of the sensor on the channel that feeds the paddock; tap + or − until it matches the staff gauge.

## 2026.10.127

**Devices on the phone**
- Saving twice in a row on a slow connection no longer tells you someone else changed the board.

## 2026.10.126

**Devices on the phone**
- If a save went through but PWM could not read the file back, the page now says so and asks you to press Save again to check it.
- A depth sensor with a loop fault is named as a fault on its board's card.

## 2026.10.125

**Board setup — Actuators**
- With two actuators the page asks "1 Switch or 2 Switch". With one actuator the question is not shown.
- Each actuator has one choice: Apply to both, Calibrate, or Add time. Only the one you pick is shown.
- Calibrating: when you release the open switch the page asks "Confirm open position — Yes, save".
- After you confirm, the card says it is waiting for the board (up to a minute) and then shows the new travel time.
- "Test Actuator" has just the open and close buttons.

## 2026.10.124

**Devices on the phone**
- The device list is coloured by status: green is good, red needs help. Each card shows the friendly name, the device name and a connection chip.
- Open a card and the reason for a red card is the first line.
- "Save to YAML" is blue when there is something to save and grey when the file is already current.
- Board, Sensors, Actuators, Live status, Wi-Fi loss, Firmware and Backup each have their own tab.
- Backup is two buttons: Back up board, and Restore board with its date.
- Ping and Beep are removed.

**Fixes**
- A spare relay button and the calibration Drive buttons no longer send their command twice (no more false error after a drive that worked).

## 2026.10.123

**Pumps on the phone**
- The pump card is simpler. Closed, it shows the pump's name, whether it is running, the supply depth and (diesel) a fuel ring. A red ✕ appears only when the pump needs you; tap it to see why.
- Open the card for Start / Stop, demand, and buttons for Timers, Fuel, Add / remove water, Relays and Stats.

**Board setup — Sensors**
- Each sensor's settings line up in one column.
- Dry capture shows the countdown, the readings and the voltage while it works, and says whether a sensor has been captured and whether that is on the board yet.
- Two-point calibration is folded away until you tap it.

## 2026.10.122

**Pumps**
- The new wind-down time is switched off for now. Its box on Pump Setup is greyed out and stays at 0.

## 2026.10.121

**Pump boards — new firmware (flash the board to get it)**
- A pump board no longer pulses its stop relay when it restarts or is flashed, and it keeps what it knew about the pump.
- The reason a pump stopped reaches the pump card straight away.

**Gate boards — new firmware**
- A gate's travel time shows on its card as soon as a calibration finishes.

**Pumps**
- A pump can be given a wind-down time for an engine that idles down before it stops. The card will show "Stopping…" for that long. Leave it at 0 for now.

## 2026.10.120

**Pump boards — new firmware (flash the board to get it)**
- A spare relay can be set to switch on while the pump runs — for a flashing safety light. Board setup → Spare relays → "On while the pump runs", with an optional "stay on after stop". It comes on at the start command, before the motor turns.
- Stop always reaches a pulse pump, and a Stop pressed while the pump is still starting cancels the start.
- A pump board that restarts while its pump is running remembers that the pump is running (pulse pumps with a status wire, or diesel).

**Map**
- A gate's circle now uses the same colours as its button: red closed, blue open, light blue hold.
- A channel depth badge can be dragged without jumping back.

**Sensor lists**
- A sensor's name now fits the box on a phone.

## 2026.10.119

**Pumps**
- A scheduled start keeps its schedule and its shutdown timer when the pump takes a little longer than usual to show it is running.

**Boards**
- A board's card no longer shows a reading from another board's sensor that happens to share its name.

## 2026.10.118

**Pump boards with two depth sensors**
- You can now say which sensor is the pump's supply (Board setup → the sensor's "Pump supply"). Low-Supply protection and the pump card's Current Depth follow that sensor only. Reflash the board after changing it.

**Sensor calibration**
- Pressing Save after a dry capture no longer puts the old zero back.
- A dry capture uses the sensor's own range (1 m or 5 m), whatever the range picker says.

**Boards**
- A sensor named after another board (for example a pump-board sensor called "Depth MC-01") no longer confuses PWM about which board is which.

## 2026.10.117

- Housekeeping only — nothing you will see.

## 2026.10.116

**Pumps**
- System OFF stops a pump that is still starting.
- An overflow or System OFF stop is always sent to a pump with no status wire, even when its board says the pump is already off — and PWM says UNKNOWN until it is sure.
- Stop is answered sooner, and a slow board is given longer to confirm before PWM calls a pump UNKNOWN.

## 2026.10.115

**Channels**
- A gate that shows AUTO now always has its rules running.

**Flushing**
- If you switch a flush's top bay Off on its own while the bays below are still flushing, PWM does it and tells you the inlet is still open and what to do.

## 2026.10.114

**Pumps**
- If PWM cannot be sure a pump stopped — no status wire, a board that restarted, a stop that had to be retried — it says UNKNOWN and "check the pump" instead of "stopped".
- A Stop can never reach a switch on a different board.
- A Stop tapped while the board is still starting the pump is answered once the board has finished, and the page waits for that answer.
- A pump board that keeps dropping in and out sends one alert, not one each time.
- A door stuck part-way is told once; a pump PWM could not stop is said again each hour until it is.
- A shutdown-timer tap that got no answer says so.

## 2026.10.113

**Flushing**
- If a flush stops making progress, the alert names the bay that is stuck — and it no longer cries wolf on a slow but healthy flush.
- A door you move by hand shows that it is on hold and for how long.
- Two paddocks that share a door no longer fight over it.
- A page that has stopped getting fresh readings says so.
- In Pond, a bay sitting at its level is no longer mistaken for a stuck sensor.

## 2026.10.112

- Stop always reaches the pump, even on a board where PWM cannot tell the pump's switch from a spare relay with a similar name.
- "No response" messages on gates now say how long PWM actually waited.

## 2026.10.111

**Pumps**
- If a Start or Stop gets no answer, the button says so and stays usable — the page no longer goes dead.
- A pump card shows a tag when its Low Supply protection is switched off.
- PWM finds each pump's own control switch exactly. If a spare relay on the same board has a name ending in "control", PWM will ask you to rename it rather than risk driving the wrong one.
- When a pump board restarts, PWM tells you and sets the board's shutdown timer again.

## 2026.10.110

**Channel gates in Auto tell you what they are doing.**
- If a gate's rule could not move the gate, or could not read what it watches, you get an alert.
- Every gate's board is watched — you are told if one goes offline, whatever mode the gate is in.
- When a channel is over its safe level the relief gate opens and stays open until the level is back down, and the pump feeding it is stopped.
- A gate that was told to move and did not is reported.
- If you tap a gate that is in Auto, PWM tells you its rule may move it back, and the gate's card shows which rule last moved it.

## 2026.10.109

- PWM tells you if one of its own background checks has stopped running, and if the blow-out watch is switched off.
- Before you update a pump board, the warning now covers pulse-start pumps too: a board restart can stop the pump.

## 2026.10.108

**Channel gates**
- A gate can always be switched to Manual.
- A gate with two rams moves both together, and tells you if one did not answer.
- If a gate cannot be read it shows "--" instead of its last position.

**Paddocks**
- While a paddock is flushing or ponding you cannot change its bays, doors or boards — switch it Off first. The numbers you tune during a run still work.
- Choosing Pond on the map asks "are you sure" once you stop on it for 10 seconds; cycling past it asks nothing.

**Pumps and boards**
- A pump alert that could not be sent is still sent after PWM restarts.
- Restoring a board's settings shows what will change first.

## 2026.10.107

**Pumps do what you tell them, and say what they are doing.**
- Start: the pump card shows "Starting…" while the board beeps and waits, and "Running" only when it is. No more "No response" on a pump that then starts.
- Stop: a Stop is always sent. If you tap Stop while the pump is still starting, PWM holds it for a few seconds and then stops the pump — the button says "Stopping…".
- If PWM cannot tell whether a pump it started is still running, the card says UNKNOWN with a STOP button, not Off.
- The Start question names the pump as its card does.

**Channel gates:** if a gate does not answer in 5 seconds PWM says so and names the gate — it may still move, so watch it.

**Boards:** each device card now shows the firmware the board is running against the firmware on this box.

## 2026.10.106

A small fix to one alert's wording: when a flush has finished every bay and is only waiting on a door, PWM no longer sends a confusing "not progressing" message.

## 2026.10.105

A small fix: if a drain door is slow to open at the end of a flush, you are told once, not twice.

## 2026.10.104

**"Flush complete" means the doors got there.** PWM now says the inlet is closed, and the flush complete, only when it can see the inlet closed and the last
drains open. If a door does not arrive, you are told which one.

Also fixed on screen: the "Not updating" message no longer covers the Home button and paddock tabs, and "LOOP FAULT" stays inside its badge.

## 2026.10.103

**A flush no longer gets stuck at its first bay.** While a bay sat at its level for its time on water, PWM could mistake the steady level for a stuck sensor and
stop the flush there. It now knows a steady level is what a holding bay looks like.

Also:
- Tapping the mode button on a paddock that is flushing now switches it **Off**. To go to Pond, tap twice.
- A pump whose board is offline still has a STOP button.
- A door you tap only goes on manual hold if the board took the tap.
- If you switch the System OFF and a pump stop is not confirmed, the message stays until you tap it.

## 2026.10.102

**Flushing two paddocks at once, and restarts.**
- Two paddocks can flush at the same time without waiting on each other.
- After PWM restarts, overflow protection is back within seconds instead of minutes.
- You are told if a flush stops making progress after its inlet has closed, and if a door does not close when you start a flush.
- "Start pump?" is only asked when PWM can actually see the pump is stopped.

## 2026.10.101

**A "flush has stalled" alert is no longer lost if it could not be delivered.** It is tried again until it reaches someone.

## 2026.10.100

**PWM tells you more, and guesses less, during a flush.**
- You get an alert if a pump stops by itself, or PWM loses sight of it, while it should be running.
- The Notifications page lists any alert that nobody is set to receive, and starting a flush warns you about them.
- An alert that could not reach anyone is tried again instead of being quietly lost.
- You are told straight away if a bay door does not take a flush command, if a channel gate board goes offline, or if an overflow sensor cannot be read.
- Farm Sync will not change a paddock's bays while that paddock is flushing.
- A gate can only move its own actuator.

## 2026.10.99

**A network hiccup inside the box can no longer lock you out.** If the box briefly could not look up Home Assistant's address, the add-on
stopped trusting it and sent everyone to the login page until the lookup worked again. It now keeps the last address that worked.

Also: if moving a badge on the map does not save, PWM now tells you and puts the badge back.

## 2026.10.98

**PWM tells you when it cannot see, instead of guessing.**
- A failed depth sensor now shows as a sensor fault, not as a water level.
- A pump PWM cannot read shows as UNKNOWN (with a STOP button), not as offline or stopped.
- Turning the system OFF asks about every pump that is not confirmed stopped.
- If the page stops getting live readings it says "Not updating" with the time of the last reading.
- Bay alerts now name the paddock.

## 2026.10.97

**Safer messages before first water.**
- If a pump is running and its board needs an update, PWM now warns you first: updating the board will stop the pump.
- The Test button on Notifications now tells you if the test did not reach a phone.
- Alert titles on your phone now match the names on the Notifications page.
- "Restore Low Supply protection" can only restore it, and the extra relay buttons always switch the way you tapped.

## 2026.10.96

**A security fix in how logs are cleaned.** One specially shaped request could make the add-on stall while it tidied a log line. The
shared log-cleaning code is now bounded, so it cannot. Nothing changes in how you use the add-on.

## 2026.10.95

- **Device Setup on a phone: the Save button shows its whole label.** It read "Save to YAML — then reflash" and was cut off; it now
  says "Save to YAML" (the line under it still says to reflash the board).
- **A board you have just added is recognised straight away** when you press Discover, and PWM's log now names any board it has not
  matched yet and why (for example "never flashed").

## 2026.10.94

**PWM now uses the fleet's one theme.** PWM is the reference the fleet theme was built from, so nothing should look different:
fields, the ± buttons, popups and the phone layout now come from the shared PaddiSense theme instead of PWM's own copies. When a size
changes in future, it changes once for every add-on.

## 2026.10.93

**Safety fixes from the PWM audit (2026-10-11).**
- **The pump button can't start a pump it calls UNKNOWN.** When PWM can't tell whether a pump is running, the button says
  "UNKNOWN — STOP" and a tap now sends Stop. PWM also refuses a start while the pump's state is unknown: "Pump state unknown —
  check the board before starting".
- **Scheduled start + shutdown timer now gives a timed run.** Set a start time, then start the shutdown timer: it waits and begins
  counting when the pump starts ("Shutdown armed — starts with the pump"). Saving a schedule no longer resets your shutdown timer to
  1 minute.
- **Flush only says the inlet closed when it did.** If the inlet board doesn't accept the close, you get one alert ("the inlet did
  NOT close — check it") and PWM keeps trying; FLUSH COMPLETE waits until it's closed.
- **The Low Supply minimum shown on Pump Setup is the board's own.** If the board can't be read it says "Cannot read" and the ± is
  off, instead of showing a stored 10 cm. Device Setup says the same.
- **Auto Demand messages say what it does:** off means the pump won't stop at its demand level; the channel's overflow protection
  still applies.

## 2026.10.92

**Starting a pump is a double tap, not a code.** Tap Start and answer "Start pump?" Yes or No. Yes turns the button amber — "TAP
AGAIN TO START" — and the pump starts on your next tap within 10 seconds. No, or waiting 10 seconds, puts it back. No keyboard
covers the screen any more. Stopping never asks, and neither do the shutdown timer or a scheduled start.

**"Stop timer" stops the timer, not the pump.** The shutdown timer's "Turn Off" is now "Stop timer": the countdown stops and the
pump keeps running. Only the Start/Stop button stops a pump. (The board keeps its own last-resort shutdown, just under 24 hours.)

**The sensor offset button has a proper colour** instead of looking blank.

**Scheduled start is simpler.** It always runs until you stop it (set a shutdown timer for a fixed time), and a **Clear** button
removes a start you no longer want.

**The phone pages, polished (your walk 2026-10-10):**
- Fields and drop-down lists are bigger (70 px); the Flush/Pond, single/individual, Auto Demand and gate Auto/Manual buttons are
  full height again; notes and hints are larger and easier to read; Back buttons stand out from the page.
- Popups hold the page still and scroll inside themselves (W12 edit no longer gets stuck), and pulling down no longer refreshes
  the HA app.
- **Pumps setup (W05):** Discover and + Pump on one row; the pump map draws properly; Delete Pump is only on Pump Details; the raw
  "OFF — START" test button is gone — pumps start and stop on the Pumps page only.
- **Channels setup (W06):** Discover and + Channel on one row, the name asked in a popup; Delete gate only on Gate details; Wi-Fi
  loss "Hold position" has no minutes box; the Board tile shows the last stop reason and a **Manage device →** link that opens the
  board's Actuators on Device Setup, with a way back to the gate.
- **Device Setup (W08):** a search box with **Offline** and **Update** filters replaces the type buttons; the Board tile no longer
  slides off the screen; door test buttons are back on boards in use (a test move holds the door from automation for 10 min), and
  light bulbs show each manual switch (Open D1 / Close D2) as you flip it — to check which way a switch is wired.
- **Channels (W07):** a sensor fault shows a short LOOP FAULT / CHECK SENSOR with "Check wiring" underneath.

## 2026.10.91

**"Demand Required" only when Auto Demand is on.** With Auto Demand off, the pump card no longer says "Demand Required" or "No
Demand" — PWM is not acting on demand then.

## 2026.10.90

**A new gate lands where you tap.** Placing a gate on the paddock setup map near an existing gate or a bay label no longer drops
it on top of that gate or label.

## 2026.10.89

**Every phone page tidied in one pass.** Buttons are one size and fill their row; text stays on one line; boxes are thumb-sized
and no longer make the phone zoom; headings look the same everywhere; Save is always blue.

**+/− buttons are the same everywhere.** The value sits on its own line with square +/− buttons under it, on every page.

**Pumps:** a running pump is blue, a stopped pump grey. The timer's "Turn Off" now actually stops the pump. Relay buttons are full
width so their names fit. The date picker is no longer dark.

**Pump Setup:** fuel is set only on the Pumps page. A dead sensor stays "LOOP FAULT" instead of turning into "0.0 cm".

**Channels:** the depth shows LOOP FAULT or CHECK SENSOR when it should (it showed a rounded number). Display order, the depth
sensor and its offset are now on Channel Setup; the Channels page is for operating.

**Paddocks:** the water-balance OFF/ALARM shows which is on. A bay that comes from Farm can only be removed in Farm.

**Map:** a sensor fault is a short red badge; the gate popup is a proper phone sheet.

## 2026.10.88

**The channel card agrees with the pump card.** When PWM cannot tell whether a depth sensor's loop is alive, the channel card now
says CHECK SENSOR — the same verdict the pump card gives for that sensor — instead of showing a depth.

## 2026.10.87

**Device Setup on the phone, tidied.** On a pump board, the Pump tile's buttons no longer squash or overlap — "Change on Pump
Setup" and the relay buttons are full width with their text on one line. The Sensors tile's Range, Reading every and Smoothing
boxes now line up, the same size, with the unit in the label. Board info, Settings backup and Raw data show their titles again.
A pump board no longer offers an empty Actuators tile.

**Fuel is set in one place — the Pumps page.** Device Setup no longer has its own fuel box; use "Fill +" or "Set total" on the
pump's card.

**"Check Demand Sensor" only when Auto Demand is on.** With Auto Demand off the demand sensor is not used, so the pump card no
longer shows the yellow warning for it.

## 2026.10.86

**Overflow protection wins.** When an overflow closes or opens another gate, that gate's own rules no longer fight it, and the
command is not re-sent every 30 seconds.

**A lost pit sensor is reported.** If Pump Watch cannot read its depth sensor, the gate's page shows a fault instead of saying
nothing; the gate stays where it is.

## 2026.10.85

**Type 123 to start a pump.** Pressing Start on a pump, or starting its timer, now asks you to type 123. It is not a password, just
a check that you meant to start it. Stopping never asks.

**A top bay that cannot be read blocks the inlet.** In Flush or Pond, if PWM cannot read the top bay's depth, the inlet stays shut
and you get an "IRRIGATION BLOCKED" alert every 10 minutes until the reading comes back.

**Overflow waits 2 minutes before clearing.** A channel level hovering on the line no longer flips between OVERFLOW and Back Below
every 30 seconds — it must stay below for 2 minutes.

**Automation won't pump into shut gates.** A scheduled start is refused when every gate the pump watches is shut. Starting by hand
still works.

**Off then Flush starts again.** Switching a paddock Off and back to Flush resets the flush and starts it from the beginning.

## 2026.10.84

A bay that has just finished filling or draining is no longer flagged "level drifting" or "level unstable" and paused — the sensor check now waits until the bay has actually been still.

## 2026.10.83

Pump run-hours for "this month" and "this year" no longer shift by an hour after daylight saving changes.

## 2026.10.82

When PWM sets a gate part-open, it now checks the gate actually moved — the same check as for open and close.

## 2026.10.81

Behind the scenes: the default flush time is now kept in one place. Nothing changes for you.

## 2026.10.80

During a flush, "inlet closed" is now sent once — it used to repeat every few minutes while the last bays finished.

## 2026.10.79

If a database update fails when PWM starts, the log now says so clearly.

## 2026.10.78

Depth sensors that report in millimetres, inches or feet now read correctly.

## 2026.10.77

A board setting sent without a number is refused — it can no longer switch off a pump's dry-run protection by accident.

## 2026.10.76

Restoring a board's saved settings no longer copies its old pump countdown or gate position — only real settings come back.

## 2026.10.75

PWM's "is the automation running" report to your PaddiSense support now covers every background job and always names the one that has fallen behind.

## 2026.10.74

When you move a gate yourself, PWM leaves it alone for 10 minutes — now even if PWM restarts in that time. A gate board coming back online no longer pauses its gate by mistake.

## 2026.10.73

You can't delete a gate, channel or pump that another rule still uses — PWM tells you which rules to change first, so nothing is left pointing at something that's gone.

## 2026.10.72

One gate with an old-format setting can no longer stop the automation — overflow protection included — for every other gate.

## 2026.10.71

A setting switched off is always saved as off — in one rare case it could be read back as on.

## 2026.10.70

A board Home Assistant shows as unavailable is now treated as offline everywhere — no command is sent to it and the bay shows the fault.

## 2026.10.69

A slow gate that is still moving is no longer reported as stuck.

## 2026.10.68

A gate's reaction delay now always runs its full time. Before, after another rule or Manual had been in charge, a delayed close could happen straight away.

## 2026.10.67

When a pump is stopped by hand or by Auto Demand, its shutdown timer ends too — an old timer no longer cuts a later run short. A scheduled start you set is kept.

## 2026.10.66

Cancelling a scheduled pump start now always stops it — even when the pump was briefly waiting to restart after a recent stop.

## 2026.10.65

Built on a fresh, patched system base (security updates).

## 2026.10.64

A gate that was partly open no longer counts as "opened" before it actually moves, and a Stop only counts once the gate has actually stopped.

## 2026.10.63

A pump started on a timer always gets its shutdown timer, even right after the board stopped it on its own. A pump timer can be at most just under 24 hours — the pump board's own safety timer can't hold longer; use Constant mode for longer runs.

## 2026.10.62

A gate rule's "open below" level must now be lower than its "close above" level. Without a gap the gate would open and close over and over.

## 2026.10.61

The bay that ends a paddock's flush must be one of that paddock's bays. If it was removed, Flush will not start until you choose it again — otherwise the inlet would never close.

## 2026.10.60

A bay's minimum water level can no longer be set at or above its maximum — PWM says why instead of saving a setting that would make the bay cycle.

## 2026.10.59

When a gate board is slow to answer, PWM now says it may still move — watch the gate before pressing again — instead of saying it did not move.

## 2026.10.58

A background tool used only on test benches no longer starts on a farm's box.

## 2026.10.57

Your farm's observer can now see which gates and pumps PWM moved in the last day, and why — without any login.

## 2026.10.56

Pump Setup: going back to the pump list straight after opening a pump no longer causes a page error.

## 2026.10.55

A new board's "No Wi-Fi" safety setting now starts at the right time (bays close after 30 minutes, channels hold). Before, a board
added a certain way could start with a 30-hour wait. Boards already running keep their own setting.

## 2026.10.54

Depth boards send their raw sensor voltage to Home Assistant less often, keeping your Home Assistant history smaller. Reflash your boards from the ESPHome dashboard to get it. Includes everything in 2026.10.53.

## 2026.10.53

Boards send their raw sensor voltage to Home Assistant far less often (on a real change, or once a minute), which keeps the history database small; the battery reading only appears on boards that actually have a battery wire (tick "Battery sense wired" in board setup). Reflash boards to get the lighter traffic. Includes everything in 2026.10.52.

## 2026.10.52

Door buttons are clearer: both drain doors say "Drain", and the first bay's doors say "B-01 Supply". On a laptop the Paddocks page now scrolls as a whole page, so the map no longer squeezes the buttons into a small box. Safety: a pump will not start (or keep running) while its depth sensor loop is dead — use "Override Low Supply protection" on the pump card to run it anyway. Pump boards need a reflash for this. Includes everything in 2026.10.51.

## 2026.10.51

A depth sensor set below field level (for example in the furrow) now reads below zero again, so you see water coming before it covers the bay. Boards need re-flashing to pick this up. The +/- buttons are the same wide row on every page and phone. Includes everything in 2026.10.50.

## 2026.10.50

If you have more than one farm with a paddock of the same name (say "Blk 2" on two farms), PWM now keeps them as separate paddocks and shows the farm in front of the name everywhere ("7829 · Blk 2"). A paddock that may have been mixed up before asks you on Paddock Setup which farm it belongs to; its bays and gates stay as they are. Single-farm growers see no change. Includes everything in 2026.10.49.

## 2026.10.49

The paddock map no longer shows a working sensor board as "offline": it checks the right board, and shows "--" when it cannot tell instead of guessing. A dry bay's steady 0 cm reading stays live. After you re-zero a depth sensor, the device card now says the board needs flashing, and your new zero is kept when you next save the board. Pop-up forms (like editing a gate) now fit small laptop screens and scroll. Includes everything in 2026.10.48.

## 2026.10.48

Security: each person now gets the PWM rights set for them on the Core Access page, for every action, not only for which buttons they see.

## 2026.10.47

Security: licence checks are stricter about which signing keys they trust. Includes everything in 2026.10.46.

## 2026.10.46

Paddock setup is built in one place: the gate cards. Each gate says which bays it serves, where its water comes from (now including "Not automated" for a channel PWM does not run) and which bay its sensor reads. The bay card simply shows what the gates set up — its order, where its water comes from and goes, and which board reads its depth. If an older setting on a bay disagreed with its gate, the bay card says so and lets you settle it.

Depth sensors: an empty bay no longer shows LOOP FAULT. A sensor is only flagged when its signal is truly dead, and a depth below zero now reads 0 cm instead of a negative number. Reflash each board in ESPHome to get this.

## 2026.10.45

Each actuator now has a Forward / Reverse direction in Device Setup. If an actuator runs backwards (Open closes it), set it to Reverse, save, and flash the board — no re-wiring. Then run one full Close and check Open and Close with the Test buttons. Also: a door commanded fully open now stops at its set travel time, so a travel set short of the full stroke is never over-run (the manual switches can still go further when you are fault-finding).

## 2026.10.44

Far fewer alerts: a sensor that drops out sends one alert (and one "back online"), not one an hour, and only while that bay is running. Alerts go only to the people in your notification groups — nobody else in Home Assistant — and every kind of alert can be chosen per group. Groups now list people, not phones: all of a person's phones get it, and tapping an alert opens the right PWM page. New System ON/OFF switch on the Notifications page turns off every alert and all automation in one go. PWM will not arm Flush, Pond, gate Auto or Auto Demand while a sensor it needs is not working.

## 2026.10.43

Every +/− adjuster is one tidy line. In Device Setup each sensor has its own card with its settings and its live offset together, and a board with one sensor shows one adjustment.

## 2026.10.42

Safety: a pump timer now only says a pump stopped when the board confirms it (and warns loudly when it did not); a scheduled start that was missed while the system was offline is reported, not started hours late; overflow protection is always on once set up; every door, gate and switch command reports whether it actually worked.

## 2026.10.41

Everything looks and works the same way on every page: one door button, one pump button (grey when off), AUTO / MANUAL,
"Save" or "Save to board", one button size. The Home bar stays at the top while you scroll. The Paddocks page shows All plus
your enabled paddocks. Sensor and water-balance alerts only come when something is running — overflow protection still alerts
in every mode.

## 2026.10.40

Device Setup shows one tile per thing on the board — Board, Actuators, Sensors, Relays, Pump — with everything for it in one place. Each board card is green when online and up to date, orange when offline, red when it needs flashing. Every +/− button is the same size.

## 2026.10.39

A bay drained only through its second door now shows its drain button.

## 2026.10.38

Phone and computer now show the same thing on every setup page. Each bay lists its own gates (a gate shared by two bays shows
in both). The drain button is back on the last bay. Auto Demand is one tap-to-toggle button everywhere. On the phone you can
open, stop or close a channel gate from the map, rename a channel and refresh from ESPHome; on the computer you can keep
channel notes and see a pump's Live Status.

## 2026.10.37

Pump Setup → Live Settings looks the same on phone and computer, and the ±5 buttons now add up (press +5 three times for 15 cm). The dry-run minimum is set there; Device Setup shows it.

## 2026.10.36

Capture dry zero works on phones and tablets again — it stopped on "Settling…".

## 2026.10.35

Sensor calibration shows a live countdown and tells you when the board is not answering, instead of sitting on "Settling…".

## 2026.10.34

Housekeeping only — no change you will see.

## 2026.10.33

What each person can do in PWM now follows their access in PaddiSense Core — an Operator no longer sees delete and setup
buttons meant for the farm owner. A channel gate's overflow level is set in one place, Channel Setup (the Channels page shows
it). The Notifications page is now W12.

## 2026.10.32

A bay's second door can have its own part-open position — hold its button on the paddock map, as for the first door.

## 2026.10.31

Logs now hide one more kind of secret (GSM connection codes).

## 2026.10.30

Notifications, Trace and Licence are one page on phone and desktop — the notification list shows who each group alerts again;
moving a map badge tells you if it did not save; a relay whose state is unknown can't be pressed.

## 2026.10.29

Adding a gate, a channel or a service item now works on phones and tablets; buttons are one size and colour everywhere;
buttons that can't work on a board are no longer shown; the channel page keeps your gate order on the phone too.

## 2026.10.28

Tidier and more consistent on phone and desktop: the same controls behave the same everywhere, buttons only appear where
they can work, a failed sensor shows LOOP FAULT on the channel page too, and you can add a channel from your phone.

## 2026.10.27

Safer and clearer: the pump's low-supply check before a start works again; a bay whose sensor has failed now shows SUSPECT or
LOOP FAULT instead of a number; the map, the automation page and the automation all agree on each bay's state and band; fewer
repeated alerts and log lines; the Beep button only appears on boards that have a beeper.

## 2026.10.26

The PWM home screen on your phone has a MAIN button at the top that takes you straight back to the PaddiSense start page.

## 2026.10.25

Buttons and tiles are a consistent, easier-to-tap size on phones.

## 2026.10.24

Safer pump stops, and every page now shows the same state for each board, door and pump. The Wi-Fi-loss setting is one
setting per board, changed on the gate or pump it controls. Map icons show their colour straight away, buttons are a
consistent size, and two-door rows are square on a phone.

## 2026.10.23

Setup tiles are all the same size, and a board's capacity (relays and inputs used and free) is now a clear table.

## 2026.10.22

Device Setup: tap a board and every job is one tile away — sensor calibration, raw data, outputs test, board info,
settings backup and more. Dry zero capture now shows clearly that it is working.

## 2026.10.21

A bay with a second door board can now show that board's water level on the map — turn it on per bay in the map's
Sensor Config (off by default). The bay's own level still comes from its drain board. A newly flashed board that has
not been added in Home Assistant now says so ("flashed — add in HA") instead of "not flashed".

## 2026.10.20

Device Setup is now one page on phone and desktop: tap a board to see its live readings and its six setup tiles, then
one job per tile. Gate calibration on the phone now has the typed travel time too. Diagnostics & Logs now sits below Notifications on the home page.

## 2026.10.19

Buttons and filters fit phones better.

## 2026.10.18

**Tidy-up**: removed two old pump settings that had no screen, and depth offsets are now only set on the board.

## 2026.10.17

**Sensor problems alert, they don't stop watering**: if a depth sensor stops reporting you get an alert, and PWM leaves
the doors and pumps as they are.
Buttons are bigger on phones and tablets so they are easier to press.

## 2026.10.16

**Safer sensor reading**: a reading PWM cannot date is now treated as out of date, never as fine.

## 2026.10.15

Behind the scenes: groundwork so every screen shows a door's position the same way the automation reads it.

## 2026.10.14

**Safer sensor watching**: if the depth reading from a bay's drain board stops, you now get a Sensor Offline alert and
the supply is closed while the bay is filling — before, this went unnoticed on the standard setup. A door that is part
open now counts as open when PWM checks where the water is going, so you won't get a false BLOW OUT RISK.

## 2026.10.13

**Shorter, clearer alerts**: ABOVE MAX, BACK BELOW MAX, BAY STARVED, FIRST FILL STALLED, BLOW OUT RISK and NO FLOW
DETECTED — the title says what happened, the message says which bay. **Close supply** now closes only the paddock's
own supply, not the doors between bays. In Pond a bay's second door stays shut. Two actuators on one gate move together.

## 2026.10.12

**Clearing a door by hand**: when you move a bay door yourself (on the map, the device page or the switch on the board),
the automation leaves that door and its partner door alone for 10 minutes, then puts them back where they should be.
**Map rows line up**: the Flush / Pond / Off button is the same width on every row of a paddock.

## 2026.10.11

**Pond response times per bay**: on the map's settings panel, **Sensor Config** (was Sensor Calibration) now lets you
set for each bay how long the water must stay below min before the supply opens, how long above min before it closes,
and the starvation time. Raise them if waves or a water bulge cause false triggers. **Two-door bays** show the door
number above the button name.

## 2026.10.10

**Second doors on the map**: a bay with a second supply or drain door now shows a second button beside the first
(marked ②), so you can open and close it by hand. On a phone, when a bay row also has its Flush / Pond / Off button,
the mode shows as F / P / OFF to leave room for the names.

## 2026.10.9

**Water Chain**: a gate or bay you set up while the Water Chain page is open now appears in its "+ place…" list
as soon as you press Edit — no page reload needed.

## 2026.10.8

**Ganged gates on the map**: tapping a door on a board whose two actuators are ganged now moves both of them, not just
the first.

## 2026.10.7

**Support logs**: when PWM finds a stored setting it does not recognise, the log now names exactly which one, so support
can find it quickly. Nothing on your farm changes.

## 2026.10.6

**Bays with two doors**: a bay's second supply or drain door now moves with its first door in Flush, and closes with it
in Pond. A door that joins two bays is driven by the bay it supplies, so "zig-zag" layouts work without the doors
fighting.

**Water from another paddock**: a paddock's first bay can be fed from another paddock's drain. That drain only opens
while the bay it feeds is taking water.

**Easier setup**:
- "Water comes from" says why a bay cannot be chosen, and shows the bay you wired.
- A channel can be described before its boards are fitted.
- A water chain card can have as many arrows as fit.

**Pump auto-stop**: turn it on and off on the Pumps page. Pump Setup chooses what it watches, and the mobile Demand
Control section has its own Save.

**Fixes**:
- An offline channel gate can no longer be tapped.
- The phone's dry-zero capture is tidy and shows when it is busy.
- Pages no longer turn dark with black text on phones in dark mode.
- Tablets get the full desktop pages.


## 2026.10.5

**Only your live bays are watered** — a bay you have hidden or merged away in Farm is no longer picked up by PWM.

## 2026.10.4

**Switching off is immediate and final** — any gate command that was already on its way when you pressed Off is dropped.

**A bay above its maximum gets no more water** — its supply gate closes while the drain opens.

**Pond timing is cleaner**: a bay is either above or below its minimum, and only the time it stays there counts.

**Faster safety response** — overflow protection acts on every channel at once.

**Easier to read and use**: Pond has its own teal colour; gate buttons show an estimated % while moving; "When switched
Off" is in each paddock's settings; on the Devices page, Test & calibrate is inside each board, the list lines up, and
the phone can capture a sensor's dry zero.

## 2026.10.3

**Pond fills from the bottom up.** When Pond starts, water runs to the bottom bay; each bay, once it has held above its
minimum for 15 minutes, closes its own supply so the bay above fills next. When every bay is covered, normal Pond takes
over.

**Steadier Pond.** A bay must hold above minimum for 15 minutes to count as filled, below minimum for 30 minutes before
it calls for water, and above maximum for 2 minutes before the drain opens (a level more than 5 cm over maximum opens
it straight away).

**Switching Pond or Flush off stops everything** — gates still moving stop where they are, and the automation sends
no further commands.

**New alerts** for a bay that drops fast with its gates shut (possible breach or leak), rises with its gates shut, or
rises without the bay above it falling.

**Flush and Pond timers count down live** in the paddock settings panel. On the Devices page you can type an actuator's
travel time directly.

## 2026.10.2

**Diagnostics & Logs is in the side menu.** It shows every command PWM sent and every automation change, with the
reason. Gate positions shown there now always match the gate itself, within a minute.

## 2026.10.1

**Pond fills the paddock from the bottom first.** When Pond is switched on, the bottom drain closes and the gates
between bays open, so water runs through to the bottom bay and fills upward. Once every bay has reached its minimum,
normal Pond takes over and the 12-hour check starts. A bay at its maximum always drains. If the first fill has not
finished after 12 hours you get one alert naming the bays still short.

**Switching Pond off stops it straight away** — no further gate moves.

**A gate stopped part-way is no longer treated as open**, so Pond will finish opening it.

## 2026.9.173

**Pond: a bay whose level cannot be read no longer upsets the rest of the paddock.** Only the gates touching that bay
are left as they are; every other gate is decided as normal.

## 2026.9.172

From the bench walk:
- **Gates are only reported as moved once the gate's board confirms it.** A gate on a board that has lost power or WiFi
  now shows "not confirmed" straight away instead of "closing". Its button reads **OFFLINE** while the board is
  disconnected, and **HOLD** when a gate stops part-way.
- **Automation Failure** alert when a paddock's inlet board does not respond during a flush.
- **Pond:** the paddock inlet closes when the supply channel is below the top bay (no backflow); a bay that is below
  its minimum when Pond starts opens its supply straight away after the arm window.
- The Flush / Pond arm window is now **1 minute** (was 2).
- Turning off a paddock's individual bay control makes every bay follow the paddock's mode.
- A **Diagnostics** tile on the home page: every command PWM sent and every automation change, with the reason.
- Closed gates are shown in a clear red.

## 2026.9.171

Overflow alerts are short: **OVERFLOW — MC-01 Above Safe Level**, then **MC-01 Above Safe Level > 10 mins** (every
10 minutes while it stays high) and **MC-01 Back Below Safe Level**.

## 2026.9.170

**Overflow keeps telling you while it is still high.** If a channel stays above its emergency level, PWM now sends a
reminder every 10 minutes saying the relief is not bringing it down, and one message when it drops back below.

## 2026.9.169

A pump in an unknown state shows the amber "check it" colour instead of the running colour.

## 2026.9.168

After a stop the pump board did not confirm, the pump stays **UNKNOWN — STOP** (press it again to retry) until the
board itself reports in, instead of going back to showing RUNNING from an old reading.

## 2026.9.167

**The pump card says when PWM cannot be sure.** After a start or stop the pump board did not confirm, the card reads
**UNKNOWN STATE — CONFIRM DEVICE** until the board reports again. An idle pump on a connected board is no longer
treated as unknown just because it has been quiet.

## 2026.9.166

**Safety fix — a pump stop the board did not confirm is no longer shown as sent.** The button now reads
**Not stopped — No response from Pump 1 — it may still be running**.

## 2026.9.165

Behind the scenes: unused code removed.

## 2026.9.164

A pump that does not answer a start now says so in plain words on its button: **Not started — No response from Pump 1**.

## 2026.9.163

**A pump start that was refused now reads clearly on its button.** The reason wraps inside the button in normal text
instead of running off the card. A start you stop within 30 seconds no longer gets checked as if it had failed.

## 2026.9.162

**Safety fix — a pump start or stop is only reported once the pump board confirms it.** If a board has just lost power
or WiFi, Home Assistant can take a couple of minutes to notice, and until now a start in that window said "Command sent"
while nothing happened. PWM now waits a few seconds for the board itself to report the pump on (or off); if it does not,
you are told straight away that nothing started — and a stop the board did not confirm is flagged as "may still be
running" instead of being shown as stopped.

## 2026.9.161

**Diagnostics now shows what PWM did and why.** W11 Diagnostics lists every command PWM sent to a board (and whether the
board accepted it) and every change in what the automation is doing, newest first, with the reason.

## 2026.9.160

Behind the scenes: error messages shown on screen are now only the ones written for you; anything unexpected is logged
for support instead of being shown.

## 2026.9.159

Behind the scenes: PWM now keeps a record of every change in automatic pump demand and every valve movement a board
reports, so "why did that happen?" has an answer with the time and the reason.

## 2026.9.158

**Safety fix — Pond on a whole paddock.** Switching a whole paddock to Pond now gives the same 2-minute window to change
your mind as switching one bay, and a paddock going back into Pond starts its timers fresh instead of acting straight away
on old readings from its last run.

## 2026.9.157

**One overflow alert, not one every 30 seconds.** While a channel stays above its emergency level, PWM keeps its relief gate
open and its actions in force, but now sends the overflow alert once when it happens instead of repeating it.

## 2026.9.156

**Pump start that did not happen now says so straight away.** If a pump's board does not accept a start (for example it is
offline), PWM now tells you immediately that nothing was started, instead of reporting success and alerting you 30 seconds
later. PWM also keeps track of a pump started or stopped at its own switch.

## 2026.9.155

**Flush tells the truth about the inlet.** If the paddock inlet does not open (the board is offline or refuses), Flush now
waits and tries again instead of announcing "Flush started". If the supply channel level cannot be read, the waiting
message now says so instead of saying the water is not high enough yet.

## 2026.9.154

Behind the scenes: every setting PWM saves is now checked before it is stored, and a setting that is not valid is refused
with the name of the field that is wrong, instead of being saved and causing trouble later.

## 2026.9.153

**Safety fix — overflow protection.** If you chose a channel gate's emergency depth sensor on the **Channels** page, overflow
protection could not see that sensor and would not have opened the gate. PWM now repairs that setting by itself within a
few minutes of updating, and a gate whose overflow sensor cannot be read is now shown as a fault instead of looking fine.
Also fixed: choosing a gate's depth sensor on the Channels page could erase that gate's automation settings.

## 2026.9.152

**The automation now runs on its own.** Water control no longer shares its time with the screens you open, so a slow page
can never delay a pump or gate decision.

## 2026.9.151

**Every command is written down.** PWM now keeps a permanent record of every instruction it sends to a pump, gate or valve —
who or what asked, why, what the water levels were, and whether the board accepted it — so "why did my pump stop?" always
has an answer.

## 2026.9.150

Behind the scenes: PWM now tells PaddiSense support whether its automation is actually running and whether your gates and
pumps accepted their last command, so a stalled farm is noticed in minutes rather than when someone looks.

## 2026.9.149

**Syncing from Farm is now up to you.** PWM no longer pulls changes from Farm on its own — press **Sync now** on Paddock
Setup, which tells you how many Farm changes are waiting. If Farm removes a paddock you have switched on (or a bay in it),
PWM keeps it running and lists it for you to **Confirm remove** — and won't remove it while it is flushing or ponding.

## 2026.9.148

**Automation on a phone:** tapping a gate opens its settings again (it had stopped showing anything). Gate position and
overflow protection are set there; a board's actuators are set on the Devices page.

## 2026.9.147

**Devices page:** a board's gate controls now find their valves through Home Assistant's own device list, the same way the
depth readings already do, so a renamed board no longer shows controls that cannot reach it.

## 2026.9.146

**Updates wait for the water.** An update will no longer restart PWM while a gate is moving, a pump is running or a flush is
in progress — it installs once that finishes. Ponding does not hold an update back, and neither does a board that is offline.

## 2026.9.145

**Channel Setup on a phone** now works like Pump Setup: pick a channel, pick a gate, then one tile per setting — and a phone can
now set what happens when a channel overflows (stop a pump, close a gate, send an alert) and see the board's No-WiFi behaviour.
**Pump card:** water can be taken off the season total as well as added. **Paddock Setup:** gates are listed in the order the
water reaches them. The home page shows the version number.

## 2026.9.144

**Pump protection:** the Low-Supply check now uses exactly the setting on the Pump Setup page — 0 really is off, and the
board's Override is respected. The pump card says ON, OFF or OVERRIDDEN in words.
**Pump card:** add water to the season total directly, see the live pit level while adjusting the sensor offset, and the
shutdown and schedule settings are two separate cards. Pump cards on phones no longer sit inside each other.
**Gates:** renaming a gate no longer shows a false "not saved" error, and gates that share a position show #1 / #2.
**Map:** pumps and gates are one clear circle with the depth inside (blue on, grey off); depth numbers are easier to read;
the supply channel badge matches the bay badges and stays with its paddock.
**Setup pages:** open straight onto their tiles; bays come only from Farm; the channel gate settings say where each depth
comes from and warn when emergency opening is off. The Diagnostics page works again. Pop-up windows no longer let the page behind them scroll.

## 2026.9.143

**The "Sync from Farm" button on the Paddock Setup page works again** — it had stopped responding on desktop.

## 2026.9.142

**Automations page:** every Flush and Pond setting is here now, including each bay's minimum, maximum and flush hold.
**Paddock map:** the supply board's channel depth can be moved, renamed and tapped for its last 6 hours.
**Behind the scenes:** a bay can no longer be marked as flushing while it is in Pond or Off, and the water balance no longer
raises false "no flow" alarms on a channel that is draining through an open gate.

## 2026.9.141

**Pond:** Pond now opens and closes the bay doors as designed. Before this it set its clocks and then did nothing.
**Turning a bay Off** no longer moves any door; they stay where they are. Each paddock can choose otherwise under
Automations → the paddock panel → *When switched Off*.
**Flush:** a bay that has finished goes Off by itself while the next bay carries on, and its timer shows 0 and DONE.
Stopping a flush by turning the bays Off means the next flush starts from the beginning.
**Automations page:** each paddock now has its flush settings, a live countdown of what it is waiting for, and a Stop
& reset button.
**Paddock map:** a small countdown circle under each flushing bay, and the supply board's channel depth.
**Pumps:** the last stop says why. On a phone, the pump card is tidier and Auto Demand is one button.
**Channels page:** remembers which channel you had open.

## 2026.9.140

**Flush:** if you stop a flush part-way by turning the bays Off, the next flush starts from the beginning. Before this,
it could carry on from where the old one stopped, and the paddock inlet might not open.

## 2026.9.139

**Flush:** each bay now holds water for its full flush time. Before this, the hold finished early (a 30-minute hold
drained after about 8 minutes).
**Paddock map:** bay gate buttons now show OPENING / CLOSING and then OPEN or CLOSED, instead of staying on the old state.

## 2026.9.138

**Pump Setup:** saving no longer hides the other tiles until you reload, and it no longer asks you to confirm a safety setting
you did not change.

## 2026.9.137

**Pump Setup:** no more false "Settings changed — flash required" on pumps built in Device Setup. Saving a pump no longer loses
settings the page did not show.

## 2026.9.136

**Water Chain:** when a box already has an arrow coming in at the top, the next arrow comes in at a side, whichever is shortest.

## 2026.9.135

**Water Chain:** pumps are green, channels and water are blue, bays are pink and gates are yellow, so two of a kind side by
side are easy to spot. A bay reads its depth from its drain board; you do not pick a sensor for it.

## 2026.9.134

**Water Chain:** you can rename the water boxes you add. The page also warns when two boxes measure the same water.

## 2026.9.133

**Easier setup pages.**
- **Paddock Setup:** open a paddock to see its gates, each once, saying what it does ("Water in to B-01",
  "Drains B-01 into B-02") and whether its board is there. Tap a gate to choose its board. A bay now has
  "Depth read by", so you can see which board measures it.
- **Paddock Control:** the paddock names are solid buttons, and the one you are on is dark.
- **Channels:** each gate sits in its own box, with Auto/Manual and Open/Close on one row and the depth
  in a clear box.

## 2026.9.132

Behind-the-scenes update to the test bench. Nothing changes on a farm's screens.

## 2026.9.131

**Water Chain arrows now run between the boxes, never across them.** Also:
- The bay list only shows paddocks that are switched on.
- A pump drawn with its own pit box now reads that pit.
- Closing a bay's own inlet gate stops water reaching that bay, even when the gate is not drawn.
- The page is better at spotting where your chain differs from how your automation is set up.

## 2026.9.130

**On the Water Chain, a depth sensor can stand for a channel, a bay or a pit.** Pick the sensor, then
say what it measures. Each channel or bay box shows which sensor reads it, and you can change it. If
your pick differs from the one your automation uses, the page tells you and changes nothing.

## 2026.9.129

**The Water Chain is now yours to draw, and it and the Automation page are open to everyone.**

- **Water Chain** is a grid five boxes wide. Put each pump, gate, channel, bay or pit in the box where
  you want it drawn, then say where each one's water goes. The arrows follow what you say. Nothing
  is guessed.
- **Import from current setup** fills an empty grid from what your gates and pumps already say.
  Then you move boxes wherever they sit on your farm.
- The chain **only watches**. It never moves a gate or starts a pump. If it disagrees with how your
  automation is set up, it tells you and changes nothing.
- **Automation** (the rules overview) is now available on every box.
- **An iPad now gets the full desktop pages**, including in the Home Assistant app.

## 2026.9.128

**Behind-the-scenes update: shared styling brought up to date, and a board-checking tool now says so when it has no boards to check.** Nothing changes on your screens.

## 2026.9.127

**Boards can be named per box, and two broken pages are fixed.**

- **New `box_prefix` setting** on the add-on's Configuration page. Set it to something short
  like `sw7` and new boards are created as `sw7-rb-01` instead of `rb-01`. That stops boards on
  different servers sharing a network name. **Leave it blank and nothing changes** — existing
  boards are never renamed, and never need re-flashing because of this.
- **Channel Operating page** was stuck on "Loading…" and never showed your channels. Fixed.
- **Device Setup on a phone** showed "FETCH ERROR" and no devices. Fixed — and it was never a
  fetch problem; the page was failing while drawing the list.
- **Pump Setup** no longer shows the Bench Testing and Notes panels.
- On the water chain, gates that sit side by side now branch in parallel instead of being drawn
  one after another, and a gate can point at the pump it drains into.
## 2026.9.126

**Gates now point at the pump they drain into, and the Water Chain page owns its own gaps.**

- On Paddock Setup, a single gate's **"water goes to" / "water comes from"** list no longer
  offers "Drainage Channel". Instead it offers **your pumps**. A gate that empties into a
  recycle pit names the pump that lifts water out of it — the pit's depth is already shown on
  that pump's card, because the pump's own sensor is sitting in it.
- On Channel Setup, **"This Gate Feeds"** can now name a **pump** as well as gates and bays.
- The **"Not connected yet"** panel has moved off Paddock Setup and onto the **Water Chain**
  page, next to the picture it completes. On a phone it stays where it was.

If you had a gate set to "Drainage Channel", it will ask you to pick the pump instead.
## 2026.9.125

**Fixes to the new Water Chain, from first use.**

- **The chart's panel now grows to fit the whole chart** instead of being a fixed-height box
  you had to scroll inside.
- **Your drainage channel appears again**, and the bay drain that empties into it now shows its
  arrow. Both were being hidden by a filter that asked which control board each item was on —
  a question a channel of water cannot answer.
- **Channel gates are no longer hidden** on the Bench Simulation page just because their board
  is not part of the rig. Both pages now show the same pumps and channels; only the bays
  differ, and the bench page shows just the paddock the rig is bound to.
- **A duplicated arrow is no longer drawn as a recycle loop.** Only a genuine loop — a lift
  pump returning water upstream — is drawn as one, dotted.
- **A pump is no longer shown being fed by the channel it fills.**
## 2026.9.124

**The Water Chain now reads top to bottom, and it shows what was missing.**

The chart has been reworked so water flows **down** the page, with side branches stepping out
sideways — instead of being laid out by what kind of thing each card was.

What you will see that you could not before:

- **Bay gates have their own cards.** A bay's supply and drain gates were never on this chart;
  now they are. A shared gate between two bays appears once, as the one structure it is.
- **Your pumps are connected.** A pump's delivery and its source were already configured, but
  the chart was looking at the wrong field, so pumps sat on their own with no arrows.
- **Channels and bays are now the arrows**, labelled with their name, rather than cards of
  their own. The chart's cards are now only the things you can actually open, close or start.
- **Where several flows meet** — drains emptying into a drainage channel, two gates feeding one
  spur — you get a labelled bar rather than a misleading single arrow.
- **A recycle loop is drawn as a loop**, dotted, up the side of the chart.
- **A bay's water level now sits on its drain gate's card**, named, and says so when that bay's
  automation is switched off.
## 2026.9.123

**The pump draw and delivery boxes added in the previous build have been removed.**

Where a pump takes water from and where it sends it will be defined through Channel Setup
instead, so those boxes have been taken off Pump Setup rather than leaving two places that
could disagree. Nothing you had configured elsewhere is affected.
## 2026.9.121

**A pump now says "I can't read the sensor" instead of "the sensor is fine".**

Your pump watches a water level and stops itself when the channel is full enough. The board
it runs on can also report that a depth probe has failed — a broken 4-20 mA loop still sends
a believable-looking number, so that report is the only way to know the reading is junk.

If that report couldn't be found — most often because the sensor had been renamed in Home
Assistant — PWM treated the silence as good news and carried on using the number. The pump's
level protection looked armed while it was reading a dead probe.

It now looks the sensor up properly instead of guessing its name, and when it genuinely
cannot tell, it says so in the log and flags the level as unreadable.

**Nothing stops your pump because of this.** It is a warning, not a shutdown — the pump is
never halted on a guess.
## 2026.9.120

**You can now record where a single gate's water comes from, or goes to.**

On the paddock setup map, opening a single gate now offers one extra choice. A supply gate asks
**where the water comes from**; a drain gate asks **where the water goes to**, and offers a
**Drainage Channel** option as well as your channel sections.

Dual gates are unchanged — they already describe both sides. Recording this does not change how
anything is controlled today; it is the setup the water flow diagram will read.

## 2026.9.119

**The gate settings popup has its background back.**

On the paddock setup map, clicking **Edit** on a gate in the right-hand list opened a settings box
with no panel behind it — the fields sat directly on the dimmed screen, which made them hard to
read and easy to mis-tap. The panel is back. Phone was unaffected.

## 2026.9.118

**A sensor reading PWM cannot date is no longer assumed to be current.**

PWM ignores readings that have gone quiet, so a dead sensor cannot be mistaken for a live one. Two
gaps in that check are now closed: it now asks when the device last *reported* (rather than when its
value last *changed*, which stands still while a reading holds steady), and a reading with a corrupt
timestamp is now treated as out of date instead of current.

## 2026.9.117

**Pump daily totals now roll over at local midnight, not at 10 am.**

PWM works out "today" from the box's local time. The add-on image was missing the timezone
database, so that lookup quietly fell back to UTC instead of failing — which in eastern Australia
means the pump day changed over at about 10 am, and the morning's pumping was counted against
yesterday.

The timezone database is now installed, and a test keeps it that way.

## 2026.9.116

**Renaming a board can no longer switch off a pump safety without telling you.**

Pump-watch and overflow rules remember which depth sensor they watch. They remembered it by the
sensor's Home Assistant name — so renaming the board left the rule pointing at nothing. It did not
show an error; it simply stopped acting, quietly.

Those rules now remember the board and channel instead, and re-find the sensor whenever it moves.
If the sensor genuinely cannot be found, the rule keeps what it had and logs it, rather than
quietly treating the gate as having no sensor.

## 2026.9.115

**A board used as a bay's water-level sensor no longer shows as "unassigned".**

A board does one job. If a board was set up as a bay's level sensor and nothing else, the device
picker still listed it as free — so it could be handed to a second job by mistake. It now correctly
shows as assigned.

## 2026.9.114

**Depth readings that showed "not reporting" on boards that were reporting fine.**

Your device cards look up each depth channel by asking Home Assistant which sensor belongs to that
board. PWM was asking with an internal short name instead of the sensor's real name, so the lookup
found nothing — and a channel it could not look up was drawn as **not reporting**, even while the
board was sending readings normally.

Checked against this system's own boards: **all 9 depth channels** were affected, and all 9 now
resolve and show their live value. This applies on phone and desktop alike.

## 2026.9.113

**A self-check that could not see one of your boards now says so, instead of reporting all clear.**

PWM has a built-in audit that walks every board and checks that each gate, sensor and relay it
declares is the one it is actually talking to. Run on this system today it found **no
mis-matches** on any board it could reach.

But it could not reach one board — a leftover from a device set up on 14 September that was never
flashed — and it was still finishing with an "all clear". A board the system cannot identify is the
one most likely to be wrong, so that is now reported as **not checked** rather than passing.

Nothing about your gates, pumps or sensors changed.

## 2026.9.112

**A pump reading that has gone quiet is no longer treated as a reading.**

If a pump board stops reporting, the system used to keep trusting the last thing it said — on this
box, two pump boards were being read as "stopped" from a reading **33 hours old**, and every safety
that depends on knowing whether a pump is running trusted it.

Now a reading that is older than the board's reporting window counts as "cannot tell", and the
safeties treat that as *possibly running* and act, with a loud note in the trace. Stopping a pump
that is already stopped costs nothing; not stopping one that is running is what this prevents.

## 2026.9.111

On the test bench, the water-balance checker now reads the same simulated levels the
controllers act on. It was reading the real boards instead, so it could disagree with the
irrigation logic about where the water was. No change on a farm.

## 2026.9.110

**"No flow" now always tells you why.**

Two cases where the simulator moved no water and said nothing: a gate on a board's *second*
ram that it could not identify, and a valve reading `unavailable` — which looked exactly
like a gate you had closed.

Both still stop the water, which is the safe choice. Both now name the valve and the
reason, and clear themselves as soon as the valve reads properly again. An ordinary closed
gate is still not reported — that is just a farm at rest.

## 2026.9.109

**The bench simulator now follows your farm.**

It used to keep its own fixed idea of the farm — one pump, two channels, exactly two bays
— and simulate that no matter what you had actually set up. Boards it had no slot for
moved no water at all, and a paddock with one bay, or five, was refused outright.

Now it reads your declared farm: every pump, channel, gate and bay, however many there
are, and each gate on whichever ram it is wired to.

A few things it will now tell you instead of sitting still:

* **"No water can move"** — if the chain between your bays has not been declared yet, it
  says so and names what needs declaring, rather than running and moving nothing.
* **Assumed sizes** are labelled. A bay is sized from its surveyed area in Farm; channels
  and pumps from length, width and depth you can enter. Anything falling back to a default
  is marked, because the size sets how fast a level moves.
* **Overflowing** vessels are reported.

## 2026.9.108

Groundwork so the bench simulator follows your farm instead of keeping its own copy of it.
Nothing changes in how the system behaves yet — the switchover is the next update.

## 2026.9.107

**The water chain now agrees with your gates.**

Two faults are fixed, both of which could make the system look like nothing was
happening when it was — or the reverse.

* **Gates on a board's second ram are now read correctly.** Where one board drives two
  gates, the second gate's flow was being judged by looking at the first gate's valve.
  That gate would report "no flow expected" for ever, and a genuine blockage on it could
  never raise an alert.
* **The chain diagram no longer shows water moving through a closed gate.** The arrows
  animated whenever the channel or bay above held water, without checking whether the gate
  between them was open. Flow now needs water above *and* an open gate.

If a gate's position cannot be read at all, its line is now drawn in a distinct style
rather than looking the same as a closed gate — "I can't see this valve" and "this valve
is shut" are different things, and only one of them needs you.

## 2026.9.106

- **Fixed: renaming a board no longer silently breaks its depth threshold.** PWM used to
  remember a sensor by its Home Assistant name, so renaming the board left the gate watching
  nothing — without any error. It now remembers the board and channel, and re-checks itself,
  so a rename repairs automatically.
- **Improved: the sensor list now shows your PaddiSense boards by default**, with a
  "Show other HA sensors" tick box if you need something else. Your existing settings were
  migrated for you — nothing to re-pick.

## 2026.9.105

- **🔴 Fixed: a pump's demand level could be judged against the wrong depth.** If a channel
  gate's stored depth offset was unreadable, PWM quietly ignored it and carried on as though
  the level was fine. It now reports "Check Sensor" instead — the pump is never stopped on a
  guess, but you are told the level cannot be trusted.
- **Fixed: the board identity report now says WHY it could not read a board** — no setup
  header, an unreadable file, or a damaged header — instead of calling all three
  "undeclared".

## 2026.9.104

- **Internal: removed an old way of finding a board's sensors** that could not survive the
  board being renamed. Nothing had used it for months; removing it stops it coming back.
- **Bench simulation now says when it identified a board by name** rather than by its
  registered hardware, so a mismatch is visible instead of silently driving the wrong board.

## 2026.9.103

- **Fixed: the Paddock Control map on a phone now shows its page label (W01.M).** Every other
  page showed one; this page did not, which made it the hardest page to report a problem on.

## 2026.9.102

- **Added: a bay now tells you which turn it is on during a flush.** A bay waiting for the
  one above it to finish says "WAITING FOR MY TURN", and changes to "MY TURN TO FILL UP" the
  moment it is its turn. Previously a waiting bay looked the same as a bay doing nothing.

## 2026.9.101

- **Improved: "where does this bay's water come from" now offers the bay above it.** The
  first bay in a paddock is fed from a channel, so it only lists channel gates; any later bay
  can also be fed by another bay in the same paddock. Choosing one sets up the shared gate
  between them for you — one gate that drains the bay above and supplies this one.
- If that bay has no drain gate yet, PWM now tells you instead of appearing to save.

## 2026.9.100

- **Fixed: the Channel Setup page on a phone ran to the screen edges** — it had no margins,
  so text sat hard against the sides.
- **Fixed: confirmation messages on the bench simulation page** appeared in the middle of the
  page instead of floating at the bottom, and never disappeared.
- **Fixed: form labels on the phone's automation page** ran into their input boxes.
- **Fixed: a long bay name overflowed its box** on the Water Chain diagram.

## 2026.9.99

- **Added: the last setup jobs that were desktop-only now work on a phone.** You can force a
  re-sync of the bays drawn in Farm, release a bay Farm no longer has, tell the water chain
  what feeds a channel or pump it cannot trace, and set the water-balance alarm.
- Every setup action available on a computer is now available on a phone.

## 2026.9.98

- **Fixed: the Remove button on a bay's device asked twice.** It was wired up twice, so every
  removal ran two confirmations and two removals. It now runs once, on the device and slot you
  actually chose.

## 2026.9.97

- **🔴 Fixed: removing a board from a bay on your phone removed it from EVERY bay it served.**
  The message said "remove from this bay", but the board was cleared from every bay it was
  assigned to, and its map position was lost. Where one gate serves two bays — a drain for one
  and the supply for the next — taking it off one bay silently disconnected the other. Removal
  now affects only the bay you are looking at, and says so.

## 2026.9.96

- **Added: you can place a new gate from your phone.** The bay screen's Gates section now has
  an "Add gate" button. The gate is placed at the centre of the bay and opens straight into its
  setup so you can choose the board and actuator while you are standing at it; you can move the
  pin on the map page later.

## 2026.9.95

- **Added: you can now edit a gate from your phone.** The bay screen lists the gates on that
  bay, and tapping one lets you change its name, which board and actuator drives it, and which
  bays it connects — or remove it. Previously a gate set up in the field could not be changed
  or removed from a phone at all.
- **Fixed: the gate editor is now sized for use outdoors** — larger buttons and inputs, and no
  more zooming when you tap a field.

## 2026.9.94

- **Fixed: a board you have set up but not yet flashed now says "not flashed"** instead of
  "offline". Previously a board awaiting its first flash looked exactly like one that had
  failed in the field, which sent people out to check hardware that was never written.
- **Fixed: the board identity report now states which boards it checked.** It could report
  "no problems" while a board it had been unable to examine at all sat in the same report.

## 2026.9.93

- **Fixed: the add-on log filled with internal network chatter**, which pushed out the startup
  information support needs when something goes wrong. The log now keeps far more history.
- **Added: PWM reports how many of your boards it has matched to their hardware ID** when it
  starts, so a board still being identified by name is visible rather than assumed.

## 2026.9.92

- **Fixed: the bench simulator could move water through the wrong gate.** On a board driving two
  gates it always read the first one, so a bay could appear to fill before its turn.
- **Fixed: the flow diagram showed the wrong depth and the wrong gate position** on boards with two
  depth channels or two gates — it always showed the first of each.
- **New on phones: the flush close delay and trigger bay.** You can now set which bay's completion
  starts the clock, and how long after that the paddock inlet closes.
- **Fixed: the add-on log filled with a repeating bench message**, which pushed out the startup
  information you need when something goes wrong.

## 2026.9.91

- **Fixed: the +/- buttons on a phone were tall, narrow slivers**, and the row could run off the
  side of the screen. They are now square and wrap properly.
- **Fixed: Channel Setup on a phone hid your channels behind the tab bar** when you scrolled.
- **Fixed: on a phone you could not choose which gate a two-gate board drives** — so a gate set up
  from a phone quietly used the wrong one. You can now pick it, on both channel gates and bay gates.
- **Fixed: calibrating from a phone accepted a disconnected sensor.** A desktop already refused it.
  The phone now refuses it too, and says so.
- **Fixed: a board with three or more depth channels showed and adjusted the WRONG channel.**
- **Fixed: re-saving a board's setup could reset its calibration to factory values**, and could
  change what the board does when it loses WiFi.
- **New on phones:** restore a board's settings after replacing it, read back what a board is
  actually running, set what it does when WiFi drops, and set a gate's emergency open depth.

## 2026.9.90

- **Fixed: your pump's dry-run protection was not actually checking anything.** It looked for the
  depth sensor by an old internal name that no current board uses, found nothing, and allowed the
  start. It now reads the depth channels your board actually declares — and if it cannot read them,
  it says so instead of staying quiet.
- **Fixed: a pump PWM could not read was treated as "stopped", so the automatic stops never fired.**
  If PWM cannot tell whether a pump is running, the safety stops now act anyway. Stopping a pump
  that is already stopped does nothing; failing to stop one that is running does not.
- **Fixed: a gate PWM could not read reported itself as CLOSED.** That let sequences that require a
  closed gate carry on. An unreadable gate is now reported as unknown.
- **Fixed: the pump cleaning cycle could record that it ran when it had not.** If the cleaning relay
  cannot be found, the cycle is skipped and nothing is written to the log.

## 2026.9.89

- **Fixed: a gate watching a board with two depth channels could not say which one it was
  watching.** It now follows the channel you picked, by position on the board rather than by the
  sensor's name — so renaming a board or a channel can no longer point a gate at the wrong water.

## 2026.9.88

- **Fixed: an actuator PWM cannot find on the board is now an obviously dead button**, labelled
  "cannot resolve on the board", instead of a button that looked normal and could act on the wrong
  ram. If you see one, the board needs checking or re-flashing.
- **Fixed: the calibration list in Device Setup matched your actuators by name**, so renaming one
  before flashing could line it up against the wrong ram. It now follows the actuator's position on
  the board, so a rename is safe at any time.

## 2026.9.87

- **Fixed: depth sensors showed "not reporting" on the calibration screen while the board was
  working perfectly.** PWM was looking up each depth channel by its name, and that only worked when
  the channel's name happened to start with the board's name. Channels named anything else could
  not be found, so they looked dead when they were not — and could not be calibrated. PWM now asks
  Home Assistant directly which sensor belongs to which channel, so the name no longer matters. If
  PWM genuinely cannot find a channel it now says **"cannot resolve"**, which is different from a
  sensor that is simply not reading.
- **Fixed: the mobile depth calibration screen always offered two sensors**, even on a board with
  one, and labelled them "1m" and "5m" whatever their real range. It now shows exactly the channels
  your board is set up with, under the names you gave them, with their real range.

## 2026.9.86

- **Fixed: the mobile Channel Setup page did nothing at all.** It showed its header and tabs but no
  channels, and its buttons did not respond — saving a channel or a gate from that page silently had
  no effect. The page now works.
- **Fixed: the mobile Paddock Setup page showed a second back button and title** under the menu bar,
  duplicating the ones already there. They now appear only inside a bay, where Back returns you to
  the paddock list.
- **Fixed: every device offered "Relay 3" and "Relay 4" test buttons, even where those relays
  already drive a gate.** Those buttons could never work. A relay that is spare is still offered,
  and a relay you have named now appears under its own name.


## 2026.9.85

- **Fixed: calibrating a gate's travel time could show the OLD value and still say "Calibration
  complete".** The board had accepted the new time correctly — the page was reading it back before
  the board had published it, so the screen showed the previous number until you reloaded. The
  wizard now waits for the board to report, and if the travel time does not change it says so
  plainly instead of reporting success.

## 2026.9.84

- **Fixed: on a board with two independent gates, the second gate's card could briefly show the
  first gate's valve** when its own valve could not be found by name. It now only ever shows its own.

## 2026.9.83

- **The board's switch type now decides how its gates appear everywhere.** A board with two
  actuators set to *Ganged* (one switch pair) is one gate — one Open/Stop/Close button that moves
  both rams together. Set to *Independent* (a switch pair each) it is two gates, each with its own
  named buttons. Device Setup, the Devices page, the gate editor and the water diagram all follow
  that one setting. "None" is no longer offered — every actuator has its manual switches.
- **A bay gate can now be the second actuator on a board.** When a board drives two independent
  gates, the gate form asks which actuator this gate is, by the actuator's own name.
- **Fixed: automation rules set up for a board's second gate were saved but never ran.** They do now.
- **Fixed: two gates could be pointed at the same actuator by editing one of them.** That is now
  refused, with the name of the gate already using it.
- **Sensor offsets are now one setting, kept on the board, adjusted where you operate it.** Bay:
  the bay's settings. Channel: the gate's cog. Pump: a new ⚙ *Sensor offset* in the pump card's
  More Details. It is the same control in all three, changes apply instantly with no reflash, and
  the board keeps the value through a power cut. Default 0 cm, limit ±100 cm. Offsets you had set
  before are moved onto the board automatically so your readings do not change.
- **Fixed: pressing ± on an offset could replace the board's offset with a tiny number.** The
  page sometimes showed 0.0 when it had simply not read the board's value, and adjusted from that.
  It now shows "—" and refuses until the real value is read.


## 2026.9.82

- **Fixed: a board with two actuators could only be tested and calibrated on the first one.**
  Device Setup now shows a full set of controls — Open, Stop, Close and the calibration jogs —
  for *each* actuator the board is set up for, each labelled with that actuator's own name.
- **Fixed: a depth sensor with a broken loop disappeared from the calibration list.** The sensor
  you most need to recalibrate is usually the one that has stopped reading, and it was the one you
  could not pick. Every depth channel the board is configured for is now listed, and one that is
  not reporting says so instead of quietly vanishing.
- **Fixed: on a phone, a pump with two depth sensors only showed one offset control.** The phone
  now matches the desktop — one offset row per depth channel, labelled with that sensor's name and
  range.
- **Fixed: adjusting a depth offset on the desktop reported "Error" even though it worked.** The
  offset was saved correctly, but the page showed a failure and the numbers did not move until you
  reloaded.

## 2026.9.81

- **Fixed: a board with two depth sensors only showed one offset control.** The offset rows now
  come from the board's own configuration — one row per depth channel it is set up for, each
  labelled with that sensor's name and range, so you can tune each sensor separately.
- Adjusting an offset now targets the sensor by its channel rather than by a "1m"/"5m" label, which
  on a board with a real 1 m and a real 5 m sensor could adjust the wrong one.

- **Settings on the Paddocks map opens again.** In 10.159 it stopped responding from your second visit to the map; fixed.

## 2026.9.80

- **Fixed: a gate with two ganged actuators only moved one of them.** If a board is set up with a
  single (ganged) manual switch, its two actuators are linked — opening or closing the gate from
  PWM now drives both, matching what the physical switch already did, and the gate shows a single
  state. Boards set up with two independent switches are unchanged: each gate drives its own.

- **Settings on the Paddocks map opens again.** In 10.159 it stopped responding from your second visit to the map; fixed.

## 2026.9.79

- **New depth sensors now smooth over 9 readings instead of 15**, with a reading every 60
  seconds — so a change in water level shows up in about 5 minutes instead of 8. Boards already
  set up keep their current setting until you regenerate and re-flash them.

- **Settings on the Paddocks map opens again.** In 10.159 it stopped responding from your second visit to the map; fixed.

## 2026.9.78

- **Editing a board on the Devices page no longer throws you back to the top of the list.** Saving
  keeps the board open so you can carry on editing it, and when you do close, you land back on
  that board's row rather than at the top.

- **Settings on the Paddocks map opens again.** In 10.159 it stopped responding from your second visit to the map; fixed.

## 2026.9.77

- **PWM now mirrors Farm exactly.** Any paddock or bay that Farm does not have is removed from
  PWM on the next sync, including its bays and their device settings. Deleting a paddock in Farm
  now fully removes it here instead of leaving records behind.
- Every bay removed this way is written to the log with the board it was connected to, so you can
  see exactly what was removed.
- Nothing is deleted if Farm cannot be reached, or if Farm returns an empty or unexpectedly short
  list.

- **Settings on the Paddocks map opens again.** In 10.159 it stopped responding from your second visit to the map; fixed.

## 2026.9.76

- **Paddocks deleted in Farm are now removed from PWM automatically.** Previously they stayed
  behind and could appear twice on the Paddock Control page. The sync only removes a paddock that
  has no bays left in it — one that still holds bays is reported for you to look at, never deleted,
  because removing it would take its bays, boards and automation with it.
- If Farm cannot be reached, or returns an unexpectedly short list, nothing is deleted.

- **Settings on the Paddocks map opens again.** In 10.159 it stopped responding from your second visit to the map; fixed.

## 2026.9.75

- **Fixed: panels that should be hidden were showing on several pages** — most visibly a "Sensor
  depths" box stuck at the top of the map page. The rule that hides them was missing on those pages
  and is now defined once for the whole add-on.

- **Settings on the Paddocks map opens again.** In 10.159 it stopped responding from your second visit to the map; fixed.

## 2026.9.74

- **Fixed: a stray block of settings (including a Level Sensor picker) appeared at the top of pages.**
  Pop-up dialogs were only being made invisible rather than actually removed from the page, so their
  contents could show through. They are now properly hidden until you open them.
- Fixed a gate-edit dialog on the Paddocks page that appeared as a loose list of fields instead of a
  pop-up.

- **Settings on the Paddocks map opens again.** In 10.159 it stopped responding from your second visit to the map; fixed.

## 2026.9.73

- **Fixed: opening or closing one gate moved BOTH actuators on a two-actuator board.** The
  controls sent the command to every actuator on the board instead of the one the gate is assigned
  to. Each gate now moves only its own actuator, and each gate card shows only its own valve.
- If you have a board whose two actuators should always move together, set it up as two gates.

- **Settings on the Paddocks map opens again.** In 10.159 it stopped responding from your second visit to the map; fixed.

## 2026.9.72

- **Fixed: opening one gate could move the other gate on the same board.** A gate assigned to a
  board's second actuator was reading its own valve but commanding the first one. Both gates on a
  two-actuator board now command the actuator they are assigned to.

- **Settings on the Paddocks map opens again.** In 10.159 it stopped responding from your second visit to the map; fixed.

## 2026.9.71

- **Fixed: the second gate on a board could not be saved.** It was being treated as though it had
  the board's depth sensor, so the system kept asking for overflow protection it did not need.
- **A refused save now tells you.** If a gate cannot be saved because overflow protection is
  missing, you get a clear "NOT SAVED" message and are taken straight to that setting — instead of
  the save quietly doing nothing.

- **Settings on the Paddocks map opens again.** In 10.159 it stopped responding from your second visit to the map; fixed.

## 2026.9.70

- **Fixed: two gates on the same board could end up driving the same actuator.** Commanding one
  gate would move the other. If your board has two actuators, the actuator picker now appears
  correctly on the Channels page and your choice is saved.
- If a gate was set up before its board gained a second actuator, saving it now picks up the
  board's real actuator count. On an affected board, save the second gate first.

- **Settings on the Paddocks map opens again.** In 10.159 it stopped responding from your second visit to the map; fixed.

## 2026.9.69

- **Bench only:** channel overflow protection now reads the bench simulator's water level, so the
  channel-emergency sequence can be rehearsed on the test rig where no depth transmitter is fitted.
  On a farm nothing changes — the gate reads its real sensor exactly as before.

- **Settings on the Paddocks map opens again.** In 10.159 it stopped responding from your second visit to the map; fixed.

## 2026.9.68

- **Fixed: a pump could refuse to start in Manual.** If the channel was above the pump's demand
  level, Start was refused with an "Emergency level" message even though the demand level only
  applies in Auto. The demand level now affects starting and stopping the same way — in Auto only.
- The pump card says **"At Demand Level"** instead of "EMERGENCY", and only when the pump is in
  Auto. The channel's own emergency level is a different setting and still applies in every mode.
- **Channels page:** overflow actions are now one compact row each, and you can choose the gate you
  are editing as the target, not just other gates.

- **Settings on the Paddocks map opens again.** In 10.159 it stopped responding from your second visit to the map; fixed.

## 2026.9.67

- **Channel overflow protection now works in Manual too.** If a channel reaches its
  emergency depth it opens the gate and runs its actions — stopping a pump, closing a
  feeding gate — even if the channel or the pump is switched to Manual. A channel about
  to spill is not an operating preference.
- Everything else still needs Auto: auto demand, and the rules that open and close gates
  for offtake, pump watch and downstream.
- **The action picker now sits inside Overflow protection** on the Channels page, with
  the sensor and trip depth, instead of in a section of its own.
- **Fixed:** editing a gate on a phone could silently erase overflow actions set up on a
  computer.

- **Settings on the Paddocks map opens again.** In 10.159 it stopped responding from your second visit to the map; fixed.

## 2026.9.66

- **Auto Demand's depth level now only applies in Auto.** It is the level at which the channel is
  full enough to stop pumping — part of Auto Demand, not a separate safety. The page wording changed
  from "emergency" to "demand" to match.
- **Channel overflow protection can now act on what is filling the channel.** As well as opening the
  gate to relieve water, it can stop a pump, close another gate, or send an extra alert. Choose them
  on the Channels page under Overflow actions.
- **The Channels gate setup page is now tiles** — pick one thing to set up at a time instead of one
  long form.
- **Fixed:** a pump could be stopped for "zero demand" when the system could not actually read its
  watched gates (for example after a gate was deleted, or while its board was offline). It now leaves
  the pump alone and records why.

- **Settings on the Paddocks map opens again.** In 10.159 it stopped responding from your second visit to the map; fixed.

## 2026.9.65

**A pump whose level sensor cannot be read now says so.**

If a depth sensor's wiring is broken, the board detects it — but PWM was still reporting the
pump as protected, because a broken 4-20 mA loop publishes a number rather than nothing.
That is now treated as a fault, so the pump never appears protected when it is not.

Pit Demand now only appears on pumps a channel gate is actually watching, and it no longer
changes appearance when Auto Demand is switched on — the two are independent.

## 2026.9.64

**Bench only — flush clocks on the water-flow diagram.**

The rig's Live Water Flow page now shows each bay's flush timer on the bay itself, plus the
paddock's phase, arming window and close-delay countdown. Clicking a bay or gate opens its
controls beside it instead of in the corner of the screen.

## 2026.9.63

**Fixes the device list disappearing on the Devices page.**

A formatting mistake in the previous version stopped the Devices page loading its list of
boards. Corrected.

## 2026.9.62

**Depth sensor calibration now actually works.**

Calibrating a depth sensor was saving nothing while reporting success, so a board would
read exactly the same after being re-flashed. It now writes the calibration correctly, to
the right sensor channel, and refuses with a clear message if it cannot. The sensor picker
lists only the channels your board really has, by name. "Apply range" no longer overwrites
a measured zero point.

## 2026.9.61

**Internal test fixes found before release.**

The release checks caught a box on the map page whose text colour was unset, which could
have made it unreadable. Fixed, along with several checks that had gone out of date with
the new colour scheme.

## 2026.9.60

**The Home button reads properly again, and so does everything like it.**

The Home button had ended up with black writing on a blue background. It is white on blue
again. Eleven other buttons and badges had the same kind of problem and are fixed with it —
coloured backgrounds take white writing, grey ones take black.

## 2026.9.59

**Pumps & Channels now works on a phone.**

The depth list for pumps and channel gates was only ever on the desktop layout — on a
phone there was no way to see those readings at all. It is now a tab on the map page, with
the same six-hour history when you tap a reading.

## 2026.9.58

**Tap a depth reading to see the last six hours.**

On Pumps & Channels, the depth boxes are now clickable and show a six-hour chart with the
lowest, highest and current reading. Channel gates that measure depth now appear in that
list — some were being measured but not shown. Boards are named by their friendly name
instead of their ESPHome name, and the paddock labels have been removed from the main map.

## 2026.9.57

**Setting up a board is now five clear steps instead of one long form.**

Opening a device gives you five tiles — Details, Actuators, Sensors, Relays and Actions —
and each one opens as its own full-width page with room to work, the same way Pump Setup
already works. Nothing about what a board stores has changed; it is only easier to find.

## 2026.9.56

**Every Save button looks the same now — blue.**

Save buttons had drifted into six different styles, so the same action looked different
depending on which page you were on. They are all the one blue button now, and changing it
in future is a single change rather than eleven.

## 2026.9.55

**The last of the hard-to-read buttons.**

Eighteen more buttons and badges had dark writing on a strong colour — including the
paddock mode button, the open-gate marker on the map and the pump ON button. Every
coloured control in the app has now been checked and reads clearly.

## 2026.9.54

**Coloured buttons are readable again, and boards can be flashed.**

Around a hundred buttons and badges across the app had black writing on a strong blue,
red, amber or green background, which is hard to read on a screen in daylight. They now
use white writing. Grey buttons keep their black writing, which was already clear. The
paddock, bay and board names on the Paddock Setup map were blurry and are now sharp.

Also fixed: no board could be re-flashed. A firmware setting added recently had no default
value, so every board already set up stopped building with an error about "dp_window".
Existing boards kept running, which is why they still showed as online.

## 2026.9.53

**One button for Auto/Manual, and a bigger depth reading.**

A channel gate's Auto and Manual buttons are now a single button that shows which mode
you are in — green for Auto, grey for Manual — and swaps when you tap it, the same way
the paddock mode button works. The current depth figure on the map is larger on desktop,
matching the size already used on phones.

## 2026.9.52

**Buttons that were hard to read, or unreadable, are fixed.**

The plus/minus buttons for water depth now match the ones for hours — solid red and green
everywhere instead of washed out on some pages. The auto-demand OFF button was showing
black writing on a black box and could not be read at all; it is grey now. The low-supply
override button is green while protection is on and red while it is overridden, instead of
two shades of brown. "Check Supply Sensor" is now a bright yellow warning badge so it can
no longer be mistaken for a settings button. Small grey labels inside the pump card are
black.

## 2026.9.51

**Gate colours now read as how much water is flowing.**

Shut is deep red, holding is a light blue, fully open is a strong blue — so a partly-open
gate looks like partial flow rather than a warning. The three are distinct in brightness as
well as colour, so they read in bright sun.

## 2026.9.50

**Pump page buttons are readable, and the relay shows the right colour.**

Start, stop, timer and refuel buttons had dark text on strong colours and were hard to
read. The +/- buttons were so pale they looked blank. The relay button showed ON in grey
and OFF in red — it is now grey for off and green for on. Pump shows red when off, blue
when running.

## 2026.9.49

**You can now see when a gate is part-way.**

A gate holding between open and shut used to look the same as fully open. It now has its own
amber colour, distinct from the blue of open and the red of shut — and the three tell apart
in bright sun, not just by colour. Text across the screens is also sharper.

## 2026.9.48

**Gates you can read at a glance, and consistent text everywhere.**

Open gates are light blue, shut gates are dark red — they now differ in brightness as well
as colour, so you can tell them apart in bright sun or at a distance. Menu and map headings
use one consistent style. No change to how anything operates.

## 2026.9.47

**Pop-up message text is readable again.**

Notification pop-ups briefly had pale text on a pale background. Now black on grey.

## 2026.9.46

**Readability fixes across the screens.**

The side menu text was pale on a pale background and is now black. Paddock names on the map
had a dark glow that made them look smudged — they now have a clean white outline. Menu tabs
match the rest of the text. Type renders sharper. No change to how anything operates.

## 2026.9.45

**A new, higher-contrast look — built to be read outdoors.**

Light grey screens with black text, so the display stays legible in sunlight. Colour now
means one thing each: blue is water moving, green is good (online, automation on), red is a
problem, grey is off. Nothing about how your pumps, gates or schedules behave has changed.

## 2026.9.44

**A security update to a component PaddiSense uses internally.**

No change to how the system behaves in the paddock — your pumps, gates, channels and
schedules all work exactly as before. This release updates a networking library to a
version that closes three published security advisories. Nothing you do changes; it is
worth installing.

## 2026.9.43

**Housekeeping.** Removed 41 leftover styles that no part of the app used any more. No visible
change — this makes future appearance changes reach everywhere they should.

## 2026.9.42

**Every paddock and bay from Farm now shows on the map**, whether or not its automation is
switched on. Enabling a paddock arms its automation — it was also deciding what you could
see, so a paddock could list four bays and draw none.

**Check mirror now works.** The button did nothing at all.

**Buttons are readable.** Start, Pause and several others were white text on a colour too
light to carry it.

## 2026.9.41

**A deeper background, and page titles you can read.** The page background is a darker
blue, so white cards stand off it more clearly. Some page headings were dark text sitting
straight on that blue — they are white now.

## 2026.9.40

**The Inputs list reads properly.** Sensor names no longer repeat the board's name
("Pump 1 Pump 1 Pit Depth"), readings are rounded to the precision the board actually
publishes instead of fourteen decimal places, and analogue and digital inputs are in their
own cards.

## 2026.9.39

**Panels inside a card are now clearly separated.** Sections nested inside a card were
almost the same white as the card itself, so everything ran together. They now sit on a
visibly deeper background with a stronger edge, across every page.

## 2026.9.38

**Sensors & Calibration is readable again.** The sensor list showed Home Assistant's
internal names, which ran over the readings beside them — it now shows the sensor's own
name. The section is also split into three cards (live readings, the sensor's channel and
range, and two-point calibration) instead of one long white panel.

## 2026.9.37

**Check mirror.** A new button on Paddock Setup compares what PaddiSense holds against what
Farm actually has, and tells you plainly whether they match. It lists anything Farm has that
PaddiSense never received, anything PaddiSense is holding that Farm has dropped, and any
records with no link to Farm at all. It only reads — nothing is changed or deleted.

## 2026.9.36

**Groundwork so colours stay consistent.** Every colour in the app now comes from one
place, so a change to the theme reaches every page, button and label instead of leaving
patches behind. Also fixes the map, where a channel's outline and its fill could show
different colours for the same mode.

## 2026.9.35

**The new look, finished properly.** Text that was the wrong colour for its background —
in places the same colour, so it simply was not there — has been corrected across every
page: pump and channel cards, the countdown timer, gate depth, map labels and popups, the
setup tiles, and every button. Several buttons had been rendering with no background at
all. Start and Stop on a pump are now full contrast.

## 2026.9.34

**Paddock Setup now shows what PaddiSense actually holds.** Paddocks mirrored from Farm
were listed as "Unlinked" even though they were linked, and a paddock whose name differed
between Farm and PaddiSense could be added a second time by accident. The list is now in
three clear groups, and enabling a paddock says plainly that it starts its automation.

## 2026.9.33

**Completes the new look.** 2026.9.32 changed the colours but left some text the wrong
colour for its background — a few panels showed white text on white. Every panel now sets
the right text colour for what it sits on.

**Depth calibration: set the sensor's range, or type a voltage.** Pick 1 m or 5 m and press
Apply range, and you no longer need ESPHome. You can also type a known voltage instead of
waiting two minutes for a sample.

## 2026.9.32

**A new look, built to be read outdoors.** Pages are now blue with white cards instead of
dark grey on near-black. The old scheme was almost invisible in sunlight.

**Depth sensors: tell PaddiSense the sensor's range.** A 1 m and a 5 m sensor are wired
identically, so PaddiSense could not tell them apart and assumed 1 m — a 5 m sensor read a
fifth of the real depth. Set the range when you set up the board.

**Depth readings update as often as you ask.** The interval now means what it says: set
30 seconds and you get a new number every 30 seconds. You can also set how much smoothing
is applied, and the page tells you how quickly a real change will show.

**Fixed: a board showing nothing.** Some boards showed no firmware version, no WiFi signal,
an empty sensor list and "offline" while working perfectly. They now report correctly, and
2-point calibration can be started again.

## 2026.9.31

**Fixes the update that splits a dual-actuator board into two gates.** In 2026.9.30 that step could
not run, so boards with two actuators were left as they were. Update to this version and the split
happens as described below.

## 2026.9.30

**A board with two actuators now gives you two gates.** When you pick a board for a gate you also
pick which actuator it drives — named after the actuator itself, like "Main Channel" or "Spur" — and
that gate then configures only that actuator. The other actuator can be its own gate on a different
channel, which is what a spur usually is.

**Existing dual-actuator boards are split for you** on update: the second actuator becomes its own
gate, with its rules, on the same channel. **Move it to the channel it really belongs to** — PWM
cannot know that, so it does not guess.

**New "Pumps & Channels" tab on the map page** showing the current depth for every sensor on a pump
or channel gate, in one list.

## 2026.9.29

**Bays now follow Farm automatically.** If you move a bay to another paddock in Farm — or Farm
re-homes it after you redraw a boundary — PWM moves it too on the next sync. You no longer get a
list of bays "kept under" the old paddock asking you to move them by hand, and bays will stop
appearing to be missing from a paddock they belong to.

The bay keeps everything PWM owns: its board, gates, sensors, levels and automation all travel with
it. If its new paddock is not enabled, its automation simply does not run until you enable that
paddock.

## 2026.9.28

**Fixed: the + and − buttons said "no depth-1 entity on this device".** On boards whose sensor is
named (for example "Supply Depth") the adjust buttons could not find the sensor they were showing.

**Fixed: Current Depth showed "—" on the Pumps page** for the same boards, while Pump Setup showed
the reading correctly. Both now look the sensor up the same way.

## 2026.9.27

**The big number between − and + is now the actual depth**, with your offset already applied — the
pit level you are trying to match. Before, it showed the offset amount, which told you nothing about
the water. The offset itself, and the sensor voltage or any fault, sit on a small line underneath.
Pressing − or + moves the depth straight away.

Each sensor also gets its own heading, so nothing wraps onto two lines on a phone.

## 2026.9.26

**Pumps with one depth sensor now show one offset.** A second set of offset controls was showing on
boards that only have one sensor.

**The +/- buttons on a phone are bigger and further apart** — they were too small to press just one.

**You can now enter a run you did by hand.** If a pump was run in manual, add the hours and the
water pumped and both totals catch up. It is added as an extra entry rather than overwriting the
figures, so nothing you already recorded is lost.

## 2026.9.25

**The Sensor Offsets rows line up properly now** — sensor 1 and sensor 2 on neat rows, nothing
wrapping or squashed, with the offset and the resulting depth side by side.

**The Depth Calibration section has been removed.** It had no tile and was showing on the settings
screen all the time. Where calibration is done is explained under Sensor Offsets instead.

## 2026.9.24

**Pump Setup on your phone now uses tiles as well.** Instead of scrolling through every section, you
get Live Status, Pump Details, Live Settings, Demand Control, Service Items, Notes and Bench Tests
as tiles, and you tap the one you want.

## 2026.9.23

**The sensor offset row now says what each number is.** The value between − and + is the **offset**
you are applying (now shown in cm), and beside it **"reads"** is the depth with that offset applied.
There is a short note under the card explaining it.

**The Depth Calibration tile has been removed** — it only ever said "calibration is done on Device
Setup". That sentence now sits under Sensor Offsets, where you would be looking when you need it.

## 2026.9.22

**Pump Setup pages are laid out properly now.** The map on Pump Details drew as a white box with a
small map in one corner — it is measured correctly when you open the tile. And settings like the
sensor offset no longer stretch a single number across the whole screen; boxes are sized to what
goes in them.

## 2026.9.21

**Pump Setup tiles now open a proper full-width page.** Tapping a tile used to reveal the section
squeezed into half the screen with an empty column beside it. Each section now opens as its own
card across the full width, with the forms laid out to suit it.

## 2026.9.20

**The Pump Setup tiles now actually work.** They appeared, but every form was still shown beneath
them. Tapping a tile now opens just that one section.

**The pump card no longer contradicts itself.** With a broken sensor the top of the card said "LOOP
FAULT" while the Device section still listed a depth of -10.0 cm for the same sensor. Both now say
the sensor is faulty.

## 2026.9.19

**Pump Setup is much simpler to find your way around.** Instead of every setting on one long page,
you now get tiles — Pump Details, Live Settings, Depth Calibration, Auto-Stop Monitoring, Service
Items, Notes — and you tap the one you want. "← All settings" takes you back. Nothing has been
removed; it is just one thing at a time now.

**The pump card tells you which sensor needs attention.** It used to say just "Check Sensor", which
meant the downstream demand sensor even when the problem was the pump's own supply sensor. It now
says **Check Supply Sensor** or **Check Demand Sensor**.

## 2026.9.18

**The pump card now shows Current Depth.** One line on each pump — the live supply depth with your
offset applied — so you can check it without opening Setup. On a phone it sits just above Auto
Demand. If a pump has two depth sensors it shows the lower one, because that is the reading the
Low-Supply protection uses. If the sensor's wiring is broken it says so instead of showing a depth.

## 2026.9.17

**Depth sensors: you can now see whether the sensor is actually working.** Pump Setup shows the raw
sensor voltage beside the offset controls, and if the sensor is unplugged or its wiring is broken
the page says **"LOOP FAULT — check sensor wiring"** instead of showing a misleading depth. A
disconnected sensor used to read −10 cm, which looked like very shallow water and could not be
corrected with any offset.

**Boards with a hyphen in their name now show their readings.** Pumps on boards named like
`pmp-01` showed an offset of 0 and a live depth of "—" for every sensor; that is fixed.

**The pump card shows the current depth again**, and Pump Setup now says the depth is measured from
your own zero, with the offset applied.

🔧 **Your boards need re-flashing** to publish the new sensor-fault signal. Until a board is
updated, PWM says so rather than pretending the sensor is fine.

## 2026.9.16

**You can see at a glance which pumps are running.** A running pump's card is now green all over,
and a pump whose board is offline is red — instead of a thin coloured stripe down one edge that was
hard to spot. Pumps that are simply off keep the plain grey card.

## 2026.9.15

**The Home button is back on the Pumps page on your phone.** A styling fault from the Channels split
was swallowing the top bar on that one page.

**Delete a bay in Farm and it now goes from PWM too** — PWM mirrors Farm. Redrawing a bay is still
safe: PWM recognises the replacement and keeps that bay's board, gates and automation.
**Safety net:** if Farm ever reports no bays at all, or a large share of your bays vanish at once,
PWM refuses to delete them and lists them for you instead — it will not wipe your setup on the
strength of one odd answer from Farm.

## 2026.9.14

**Fixed a false warning on Paddock Setup.** Bays sitting under a paddock you have not enabled were
being listed under "Pointing at something that is gone". They were never gone — they simply are not
drawn on the water chain until the paddock is enabled. Only genuinely missing links are listed now.

**Pump and Channel cards are easier to tell apart** — a lighter card surface and a clearer edge, so
they no longer read as black on black.

## 2026.9.13

**One Sync brings everything across from Farm.** Paddocks and bays you draw in Farm now arrive in
PWM by themselves — no more importing them one at a time. Redraw a bay in Farm and PWM follows it,
keeping that bay's board, gates, sensors and automation. Get something wrong? Fix it in Farm and
sync; PWM mirrors what Farm has.

**Paddocks arrive switched OFF, and you turn them on.** Enabling a paddock is what puts its bays
under automation, so new paddocks appear on the map but are not running anything until you enable
them. **Enabled paddocks are now outlined in blue**, so you can see at a glance which ground PWM is
actually working.

**Sync from Farm has moved to the top of the Paddock Setup panel**, instead of being below the
whole paddock list.

## 2026.9.12

**Redrawing a bay in Farm no longer costs you its setup.** If you delete a bay in Farm and draw it
again, PWM now offers to **re-bind** the existing bay to the new shape — its board, gates, sensors,
levels and automation all stay exactly as they were. Previously the import just said "already
exists" and the only way through was deleting the bay and setting it all up again.

**Bays that Farm moved to another paddock now say so.** Farm re-homes a bay to the paddock its
ground actually sits in. PWM deliberately does not move it for you, so Paddock Setup now lists those
bays and tells you where Farm has them — instead of leaving you with a bay under what looks like the
wrong paddock and no explanation.

## 2026.9.11

**Buttons at the bottom of pop-up windows now fit a narrow browser too.** Cancel / Place on Map /
Save used to be squeezed onto one line; they now flow onto a second line when there is not room.
The rest of the pages were checked at the same time and needed no change.

## 2026.9.10

**Channel Setup now fits a half-width browser window.** The row of buttons along the top (+ Channel,
+ Gate, Map and the rest) used to be crushed onto one line when the window was not full size, with
labels breaking mid-word. They now keep their proper size and flow onto a second line. The Bench Sim,
Devices and Water Chain pages got the same treatment.

## 2026.9.9

**The Paddocks page now tells you when a link points at something you deleted.** If a gate or bay was
ticked as feeding something, and that something was later removed, the link quietly did nothing. The
"Not connected yet" panel now also lists these under *Pointing at something that is gone*, so you can
re-tick the right one instead of wondering why the Water Chain has a piece missing.

## 2026.9.8

**"This gate feeds" now already knows about your bays.** When you set a bay's supply gate on the Paddocks page, that
gate's "This gate feeds" list shows the bay ticked and greyed, marked *from this bay's supply gate* — you do not answer
it twice. Tick a box yourself only for something extra the gate feeds.

**Fixed: a bay you ticked there never appeared on the Water Chain.** Bays ticked under "This gate feeds" were stored in
a form the chain could not match, so the line was never drawn and the bay kept showing as unconnected. Those ticks now
draw properly — nothing to re-enter.

## 2026.9.7

**The Pumps page was blank — fixed.** A change in 2026.9.4 (moving Channels onto its own page) broke the Pumps page's
styling so the page rendered empty. Pumps are back, with their Auto/Manual and Low-Supply buttons styled as before.

## 2026.9.6

**The tick boxes in Upstream Offtake look right again** — small tick boxes sitting neatly beside the gate name and its
Open/Closed/Any choice, instead of big pale squares.

## 2026.9.5

**You can now say where a bay's water comes from.** Open a bay on the paddock setup page and pick its supply gate from
the new "Water comes from" list. That is what draws the water chain — pump, channel, gate, bay.

**A board with two actuators shows both.** If the second actuator had no name, its rules were hidden and it could not be
picked as the channel's own offtake. It now appears either way.

**The Upstream Offtake list is easier to read** — the Open/Closed/Any choices line up in one column.

**The map page is called Paddocks in the menu**, matching the home screen.

## 2026.9.4

**Channels now has its own button and page.** The home screen has three buttons — Paddocks, Pumps and Channels. Channel
gates used to be hidden at the bottom of the Pumps page. Nothing about how they work has changed; they have their own
page now. Channel setup stays where it was.

**Pump board settings that don't reach the board now say so.** If a setting could not be sent to a pump board, the
screen used to say it had synced. It now tells you which settings did not arrive.

## 2026.9.3

**Pump schedules set weeks ahead start at the right time.** A pump start scheduled for a date after the daylight-saving
change (for example set in September for a start in December) was armed an hour off. It now uses the clock that will
be in force on the day.

**Security fix.** A background logging component was hardened so an unusual web request cannot slow PWM down.

## 2026.9.2

**Housekeeping and hardening — nothing changes on your screens.**

Database upgrades can now be reversed cleanly where that is possible, and the ones that genuinely
cannot be undone are written down as such, so a future upgrade problem is easier to back out of.
Separately, the link PWM uses to fetch paddock boundaries from Farm is now checked more strictly
before it is used, so it cannot be pointed anywhere it should not go.

## 2026.9.1

**Security: the browser protections now apply to every response, including "please log in".**
The pages you use already carried the standard browser security headers; the short "not logged in"
and "redirect to login" replies did not. They now do. Nothing changes in how you use PWM.

## 2026.8.75

- **Security: the factory database password is gone from the shipped defaults.** PWM now starts
  with a blank database credential and fails safely if one has not been set, rather than falling
  back to a known default. The start-up warning that tells you a box is still on the factory
  credential is unaffected and still works. No action needed on your part.

## 2026.8.74

- **Gate names on the Upstream Offtake card were squashed to one letter per line.** That card is
  the only list that shows an Open/Closed/Any picker next to each gate, so it was the only place
  the name got crowded out — it now keeps its width and reads normally. Display only; no
  automation behaviour has changed.

## 2026.8.71

- **Your phone was describing an automation rule that no longer applies.** The Upstream Offtake card
  in the mobile app still explained the old behaviour ("close the gate when the offtakes above are
  open"). Since an earlier update the rule also *opens* the gate when your chosen pattern is matched.
  The card now describes what the gate actually does. Nothing about your gates changed — only what
  the app told you about them.
- **If a gate's offtake settings were saved before that change, the log now says so**, because those
  older settings behave differently under the new rule and it is worth re-checking that gate.
- **A valve that reports an unreadable position is now recorded** instead of being quietly treated as
  fully open.

## 2026.8.70

- **Editing gate rules on your phone could wipe the ones you set on the desktop.** There were three
  separate rule editors — desktop, mobile Channel Setup and mobile Automation — and each saved only
  the boxes it could see, so a change made in one place silently removed selections made in another.
  They now share a single editor. **If you have edited gate rules from more than one device, it is
  worth checking them once after this update.**

## 2026.8.69

- **The automation page now shows every step, including the ones that did not run.** Previously it
  stopped listing steps after the rule that acted, so a rule that never got its turn simply did not
  appear — and a missing line looks like a line that was fine.
- **You can now see the countdowns.** When a gate is waiting out a reaction delay or a settle period,
  the page shows how many seconds are left, so "why hasn't the gate moved yet?" has an answer.

## 2026.8.68

- **Downstream Demand is edited in one place only.** The pump page's gate settings used to edit the
  same rule as Channel Setup, and it armed it differently — so changing it in one place could switch
  on a rule you had switched off in the other.
- **"What this gate feeds" is now its own setting**, separate from the Downstream Demand rule. It
  describes your water chain whether or not any automation is switched on, so it no longer disappears
  when you turn that rule off.

## 2026.8.67

- **Setting the pit level no longer moves your gates.** Choosing High, Low or Off now only tells the
  system what to aim for. To open or close a gate yourself, use the channel card on the pump page.
- **Upstream Gate Control has been removed from the pump configuration page.** It was a second copy of
  the Pump Watch settings already on Channel Setup, and whichever page you saved last won.
- **The "Demand Level Changed" notification is gone** — you are standing at the button you just pressed.

## 2026.8.66

- **Upstream Offtake now opens the gate as well as closing it.** When every offtake above is open it
  closes, holding water back for upstream. When the pattern you choose is matched it opens, letting the
  surplus through. Previously it could only ever close, so once closed nothing reopened it.
- **The Full/Any threshold is replaced by a per-offtake pattern** (Open, Closed or Any) that you set
  yourself. ⚠ **If you previously used the "Any" setting, please re-check that gate** — your settings
  are kept, but that option no longer exists and the gate will behave differently.
- **My Demand Level is now part of the same section** rather than a separate box with its own list.

## 2026.8.65

- **A pump could stop telling you it needed water.** The "demand required" alert was meant to fire once
  and then reset when conditions changed. In several cases the reset was skipped, so once the alert had
  fired it stayed silent from then on. It now resets properly. This is the opposite of the notification
  flooding and it is the more serious of the two — a warning you never receive again.

## 2026.8.64

- **The direct pump relay controls on the device page are now bench-only.** On a farm box, a pump can
  only be started through the pump page, where the safety checks live — minimum depth, anti-short-cycle,
  the emergency level refusal and start confirmation. The direct control skipped all of them.

## 2026.8.63

- **The demand tag and emergency reading on the pump card were frozen at page load.** A card could show
  EMERGENCY over a pump that had been running normally for ten minutes. Both now update with the rest of
  the live page.
- **Several indicators were invisible** because of a colour that did not exist — the armed indicator, the
  Auto Demand button and the running-pump icon on the map all now show.

## 2026.8.62

- **New Diagnostics page.** It shows where an automation got to and why it stopped, in plain language, so
  you can say "it breaks when it hits this point". The existing trace page was only available on test
  boxes and was written for engineers.

## 2026.8.61

- **🔴 Important: pumps were not stopping when they should have.** The system could not tell whether a
  pump was actually running, so every automatic stop that depends on knowing that — including the stop
  when there is no demand — never fired. On the test rig, two pumps ran for seven minutes at 78 cm
  against a 50 cm emergency level and nothing stopped them. The system now identifies each pump's
  running state correctly. **If you have had pumps run longer than expected, or received repeated
  notifications, this is the likely cause.**

## 2026.8.60

- **Six indicators that should have been green or grey were showing as blank white boxes.** Fixed.

## 2026.8.59

- **Pit Demand is simpler and does what it says.** It reads your pump's own supply sensor and holds the
  pit between High and Low, or is Off and does not control the gate at all. The automatic calculation
  that sat behind it has been removed.

## 2026.8.58

- **The pump configuration page now shows at a glance what is armed** — a green or grey box, and beside
  it the gates, level and sensor actually configured, instead of four lines of explanation.
- **The "demand required" notice is sent once** rather than repeatedly, and re-arms when things change.
- **The collapsed pump card shows the demand state**, so you can see No Demand or Demand Required
  without expanding it.

## 2026.8.57

- **The emergency level now stops the pump whether or not Auto Demand is on.** Previously it only applied
  in Auto, so a pump running in manual had no level protection at all. It is a safety, it reports as a
  fault, and it clears as soon as the level drops.
- **Auto Demand and Pit Demand are separate automations** with separate settings — one manages where the
  water goes, the other keeps the pit supplied. Changing one no longer affects the other.
- **A level sensor that cannot be read now shows "Check Sensor"** rather than appearing healthy, and a
  pump with no sensor set shows "No Sensor".

## 2026.8.56

**Internal improvements — no user-visible changes.** Restored a set of internal safety checks that
had stopped running after the previous update.

## 2026.8.55

**Security hardening — no user-visible changes.** Add-ons on your box now prove who they are
with a cryptographic token before they can change this add-on's licence or permissions.
Previously, being on the box's internal network was treated as sufficient proof.

## 2026.8.54

**Internal improvements — no user-visible changes.** Removed start-up code-quality checks that could
report "passed" when they had in fact found problems. These checks belong in our build system, which
already runs them properly before your update is published.


## 2026.8.53

- **Pond now tops a bay up when it drops 2 cm below its minimum** — Peter's number, replacing the
  placeholder that shipped in the previous version.


## 2026.8.52

- **The system no longer repeats a command it has already given.** Opening a gate that is already
  open, or telling a pump to do what it is already doing, is noise — every action now checks the
  equipment's actual state first. Stop commands are never suppressed.


## 2026.8.51

- **Pond mode now works the way a paddock actually ponds.** A bay that drops below its minimum draws
  from the bay above it, so demand travels *up* the chain while water travels *down*. It is the
  opposite direction to Flush, and it is now modelled that way rather than each bay acting alone.
- **A gate shared between two bays is decided once per pass**, taking both bays into account, so it
  can no longer be opened by one rule and closed by another in the same minute.


## 2026.8.50

- **Fixed: a flush could sit waiting for water that was already there.** The top bay's supply gate
  reads the channel, and on the bench rig nothing was writing that reading — so the cascade waited
  indefinitely with the channel charged. Found by walking a real flush on the rig; twenty-two
  passing tests had not shown it.


## 2026.8.49

- **The gate rules are now editable on desktop, not just on a phone.** Downstream Demand, Upstream
  Offtake, Pump Watch and My Demand Level could only be set from the mobile pages, even though the
  desktop run sheets described all five.


## 2026.8.48

- **Fixed: the Automation page would not scroll.** Longer run sheets ran off the bottom of the screen
  with no way to reach them.


## 2026.8.47

- **Flush is now a paddock-wide cascade instead of a set of independent bays.** Water enters at the
  top and moves down the chain, which is how a paddock actually flushes. The supply is deliberately
  *not* closed when the first bay reaches its minimum — the inflow is the only path to the bays
  below it — and the inlet closes on a timer after the bay you nominate finishes, because a bay
  finishing is a clear event where a depth reading on a filling bay is not.
- **Flush ends with the drains left open.**


## 2026.8.46

- **Fixed: the flush hold timer paused when the add-on did.** The hold is how long water has sat on a
  bay — a physical fact that keeps running through a reboot or an update. It was counted down in
  software instead, so a restart mid-flush left water on the bay for the length of the outage *on
  top of* its timer. It is now measured against the clock.


## 2026.8.45

- **Run sheets now show each step's actions on their own lines, in the order they happen** — the
  trigger first, then what the system does. Previously a step that did three things read as one
  sentence and the order was not visible.


## 2026.8.44

- **Fixed: bay water depths had stopped being recorded.** Depth history is what shows how much water
  each bay uses and loses, so this is now logging again for every bay with a depth sensor.
- **The Water Chain page now leads with a live picture of your water** — pump to channel to gate to
  bay, filling as it actually is.
- Connecting a bay to its water source has moved to Paddock Setup, where you lay the bays out.


## 2026.8.43

- **A failed depth sensor now shows ERROR on the map**, right where its reading would be, instead of
  a dash that looked the same as a bay with no sensor fitted. You can see it at a glance and it no
  longer needs to send you an alert.
- **Fixed: the map was showing the wrong reading for a bay** — it used the supply gate's board
  instead of the one standing in the bay.
- **Fewer pointless alerts.** A bay switched Off is no longer monitored, and the system no longer
  warns that a bay isn't filling when the pump was never running.
- **The automations page no longer hides behind the menu.**


## 2026.8.42

- **The paddock setup page no longer covers the main menu.** It was painting over the navigation and
  only letting it show through while the map was zooming.
- **A pump board now shows "running" or "stopped"** instead of "unknown" — it has no valve, so it was
  being asked the wrong question.
- **On Device Setup, a folded section opens from anywhere on the card**, not just its title.


## 2026.8.41

- **The Wi-Fi drop policy is now on both gate edit forms** on the paddock page, not just the one
  reached from the map pin.
- **The Test & calibrate button on Device Setup is now a proper button** — it was too small to find.


## 2026.8.40

- **Fixed: the Test panel on Device Setup would not open** after the previous update.


## 2026.8.39

- **The Sensors page and the Bench page have been retired.** Everything you did on the Bench —
  identify a board, test its outputs, calibrate its depth sensors, back up and restore its settings —
  is now on **Device Setup**: open a board and press **Test**. Sections fold away so the page stays
  short.
- **You can now set what a gate does if it loses Wi-Fi** where you place the gate: open it on the
  paddock map, choose the board, and pick Hold, Close or Open. It is written straight to the board,
  so no reflash is needed.
- **The paddock map's side panel no longer fades in and out** — it stays on, with the map beside it.
- **The channel page shows its No-WiFi values again** instead of dashes, and no longer reports a
  healthy board as "not reporting".
- **Save on the channel page has moved to the top**, with Delete beside it, and the page now warns
  you if you leave with unsaved edits.
- Sensor names no longer repeat the board name ("MC-01 MC-01 Depth").
- You can **rename a channel**.


## 2026.8.38

- **Fixed: a gate set to Manual could switch itself back to Auto when the add-on restarted.**
  Introduced by the previous update; your Auto/Manual choice now survives restarts and updates.


## 2026.8.37

- **The Auto/Manual switch now means the same thing on every page.** Setting a gate to
  Manual on one screen and Auto on another could previously leave the two disagreeing.
- **You can set the order gates appear in** on the pump page — open a gate's settings and
  enter a display order. Existing channels are numbered from their gate names to start.
- **You can rename a channel** from the channel setup page.


## 2026.8.36

- **The bench simulator now runs on one of your real paddocks** instead of a separate test paddock of
  its own. Pick the paddock and it uses its bays and their boards exactly as you set them up.
- **The PDEV Bench test paddock has been removed** — it duplicated bays on the same boards as your
  real paddock.
- **The map now names every bay.** The first bay in a paddock used to be labelled "Supply" instead of
  its own name.


## 2026.8.35

- **Putting a gate or a channel in Manual now actually stops its automation.** The Auto/Manual
  buttons were being saved and displayed correctly but the automation ignored them, so a gate you
  had switched to Manual could still open and close on its own. Existing gates keep running exactly
  as they are — the switch simply works now.


## 2026.8.34

- **The bench simulator now works on a rig with no depth sensors fitted.** It measures what each
  board reads with no water when you arm it, then drives the difference, so a simulated bay reports
  the depth you asked for and the automations react as they would in a real paddock. Previously a
  full bay only moved the reading by a fraction of a centimetre and nothing ever triggered.
- **A board that cannot be simulated now says so** instead of sitting at a fixed reading that looks
  like the automation is stuck.

## 2026.8.33

- **A bay now reads its water depth from the board on its drain gate automatically.** That board is
  the one physically standing in the bay; the board on the supply gate is measuring the channel or
  the bay above it, so it is never used. You no longer have to set the sensor separately, though you
  still can if the probe is on a different board.


## 2026.8.32

- **You can now delete a channel** from the channel setup page. The confirmation tells you how many
  gates go with it.


## 2026.8.31

- **A bay's supply or drain position can now only be used by one gate.** Positions already taken show
  as "in use" and are refused if sent anyway, so two gates cannot claim the same one and the water
  path cannot be made to loop back on itself.
- **Setting up a dual gate now asks which bay it drains FROM and which it supplies INTO**, instead of
  leaving you to pick the roles. A dual gate is always one of each.
- Paddocks you have disabled no longer appear when choosing a bay for a gate.


## 2026.8.30

- **Fixed: the Sync now button disappeared once you had imported every bay** — which is exactly when
  you go and draw more in Farm. It is always available now.


## 2026.8.29

- **Paddocks you have disabled no longer appear in the Water Chain**, so the list of things still to
  connect only shows paddocks you are actually irrigating.


## 2026.8.28

- **Fixed: the Water Chain page did not show gates set up with the new gate tools**, so a paddock you
  had wired up correctly still appeared as separate bays.


## 2026.8.27

- **The paddock panel on the Paddocks page now sits above the map** as a proper floating panel, and
  no longer disappears when you zoom out. The map fills the screen behind it.


## 2026.8.26

- **Deleting a gate now frees its board**, so it can be assigned to another gate straight away.
- A board attached to a gate you have placed but not yet set up is also treated as in use, so it
  cannot be given to two gates by mistake.


## 2026.8.25

- **The map now stays where you put it.** Moving a gate, saving one or importing a bay no longer
  zooms back out to the whole farm.


## 2026.8.24

- **Further fix for the paddock panel disappearing**, which was still happening when zooming out.


## 2026.8.23

- **Fixed: the paddock panel on the Paddocks page could disappear**, showing itself only while you
  zoomed or dragged the map.


## 2026.8.22

- **Bay lists now show the paddock as well as the bay**, so several bays called B-01 in different
  paddocks can be told apart when you are setting up a gate.


## 2026.8.21

- **Adding a gate is now two clicks**: say whether it is single or dual, then click where it goes.
  You can place every gate on the farm this way and come back later to say which bays each one serves
  and which board runs it.
- **Click any gate on the map to set it up or change it**, and drag it to move it.
- Gates are colour-coded: blue square for supply, red circle for drain, blue circle for a gate that
  drains one bay into the next, and pink for one you have not set up yet.
- **Note:** placing a bay's level sensor has temporarily lost its button while the gate tools were
  rebuilt. Sensors already placed are unaffected.


## 2026.8.20

- **Gates can now be put on the map before you know anything else about them.** Say whether the gate
  is single or dual, drop it on the map, and move on — you can walk the whole farm placing gates and
  come back later to say which bays each one serves and which board runs it.
- A gate you have not set up yet shows as its own colour on the map, so it is obvious what still
  needs doing. Once set up: blue square for supply, red circle for drain, blue circle for a gate that
  drains one bay into the next.
- **A gate's type is fixed when you place it.** A single gate does not become a dual one — if the
  structure really changed, that is a new gate.
- **PWM now works out the bay order itself.** When you tell it a gate drains one bay into the next,
  that already says which bay comes first, so you no longer keep a separate running order. The last
  bay is worked out the same way: a bay whose drain does not feed another bay is the last one.


## 2026.8.19

- **Fixed: clicking a bay did not open it properly**, which left the Add Gate button doing nothing.
  Introduced in the previous version when the bay shape controls were removed.


## 2026.8.18

- **Placing a gate now works anywhere on the map**, including on top of a bay. Previously the click
  only registered if you found a spot outside the bays.
- **Bays are set up in Farm, not here.** The bay name, redraw and split controls have been removed
  from the Paddocks page — draw and name your bays on the Farm map and they come through. On this
  screen you place and move gates and assign their devices.
- **A board that is already in use is no longer offered** when you pick a device, so the same board
  cannot end up running two gates by accident. The gate you are editing still shows its own board.


## 2026.8.17

- **A gate between two bays is now added once, as one gate.** Tell PWM it is shared, name the two
  bays and which position it holds on each side — for example the drain of one bay and the supply of
  the next — and it is created on both. The position numbers do not have to match.
- **One board, assigned once.** Assign or change the device from either bay and the other side
  follows, because it is the same physical gate. Removing it removes it from both bays.
- **PWM now uses the positions you state, instead of working them out.** If you say a gate is drain
  #2, it stays drain #2. Previously it could be moved into the first position on its own, which meant
  automation could end up running a different gate from the one you set up.
- Because of that, deleting a bay's first gate no longer moves the second one up into its place. The
  bay will show that it has no gate in the first position, so you can put the one you want there.
- You can now give a gate its name and its device while you place it on the map.


## 2026.8.16

- **Adding a gate now works straight from a bay.** Previously you had to click the paddock first, which
  became fiddly once its bays were drawn in and covered it.
- **A bay's name now comes from Farm and can't be edited here.** Renaming it in PWM used to appear to
  work and then revert on the next sync. Rename the bay in Farm and it comes through.


## 2026.8.15

- **Bays you draw in Farm now stay up to date in PWM.** Previously a bay was copied across once
  at import and never updated, so a bay you reshaped in Farm kept its old outline here. PWM now
  re-checks with Farm every 30 minutes, and there is a **Sync now** button on the Paddocks page
  if you have just finished drawing.
- Only the bay's **outline and name** come across. Your pump, gate, sensor and automation
  settings are yours and are never changed by a sync, and enabling a paddock stays your decision.
- **Bays are still imported by you, one at a time.** Nothing appears in PWM on its own.
- If a bay is deleted or re-split in Farm, PWM tells you instead of quietly dropping it — the bay
  keeps working, and you can **Unbind** it to take over its outline here (which also lets you
  redraw it) or remove it yourself.
- The Paddocks page no longer waits on Farm to draw — it uses PWM's own stored copy and tells you
  when it was last synced.


## 2026.8.14

- A newly installed add-on now stays on its activation screen until you enter your licence.
  Nothing changes for an add-on you are already using: once it has been activated it keeps
  working, and a later licence change or renewal will not lock you out of your own data.
