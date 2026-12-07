# Grower Services Manager — What's New

> Plain-English release notes. The full technical changelog lives in the source repo
> (`CHANGELOG.md`); this is the version that ships in the catalog.

## 2026.12.5.127

- On the phone, the Contacts buttons (Record contact, the wizard buttons, Save and the call-note rows) are big enough for a thumb again.

## 2026.12.5.126

- Internal tidy-up of GSM's zones and prescriptions code. Nothing you see changes.

## 2026.12.5.125

- A security update to one of GSM's software components. Nothing you see changes.

## 2026.12.5.124

- Fix: a farm map layer that takes too long to cut is now retried later, instead of showing an error.

## 2026.12.5.123

- Staff can now draw yield zones on a paddock and turn them into an approved variable-rate prescription to export
  for the spreader (PDF, shapefile, or John Deere / CNH).

## 2026.12.5.122

- Staff can choose the satellite image provider in Settings (Copernicus for now). Nothing changes for growers.

## 2026.12.5.121

- Behind the scenes: the yield map and paddock stability now get satellite images the same way. Nothing changes on screen.

## 2026.12.5.120

- The daily satellite image fetch is now a simple on/off setting for staff, and starts off. Nothing changes for growers.

## 2026.12.5.119

- Staff tools for fetching satellite images (not yet on screen). Nothing changes for growers.

## 2026.12.5.118

- Groundwork for fetching satellite images. Nothing changes on screen yet.

## 2026.12.5.117

- Groundwork for saving paddock zones and prescriptions. Nothing changes on screen yet.

## 2026.12.5.116

- Behind-the-scenes code tidy-up. Nothing changes on screen.

## 2026.12.5.115
Real Time Rice's latest dashboard format is read, so this season's crops show their curves.

## 2026.12.5.114
Real Time Rice crops early in the season show their NDVI curve again; readings the season has not reached yet show as "no reading", never as zero. A crop with no readings at all now says so instead of showing empty charts.

## 2026.12.5.113
On a phone, the date in a form is now as large as its label, as the other fields already were.

## 2026.12.5.112
The events and hub pages on a phone use the same text sizes, spacing and button heights as the rest of the app. The farm page's satellite card (not switched on yet) can no longer start the same fetch twice from a double tap.

## 2026.12.5.111
Behind the scenes: GSM now keeps a record of each satellite image fetch, ready for the fetch history on the farm page.

## 2026.12.5.110
Behind the scenes: web pages can no longer contact the satellite provider directly; only the server fetches imagery.

## 2026.12.5.109
The RTR farm page is ready for a Satellite images card for admins: pick the dates, see what they hold, and fetch the pictures in one go. It appears once the satellite service is switched on.

## 2026.12.5.108
Daily backups work again, and the backup check now notices a backup that is missing records.

## 2026.12.5.107
Behind the scenes: satellite images now come through one service, ready for a second image source. Nothing changes on screen.

## 2026.12.5.106
Starting up uses much less memory on farms with large soil and vegetation maps, and a failed backup now says why.

## 2026.12.5.105
Admin → NDVI Satellite has a Preview of every stored satellite capture, ready for the move to the 10 m grid (it moves nothing). The grower phone pages use the standard sizes.

## 2026.12.5.104
On a phone or tablet, What's Near Me shows its text at the larger touch size (18 px) and its buttons are easier to tap.

## 2026.12.5.103
Admins can preview the satellite images already stored, before they move to the new 10 m grid.

## 2026.12.5.102
Behind-the-scenes update to the shared PaddiSense building blocks; nothing you see changes yet.

## 2026.12.5.101
Old Rice Watch link-open records are now cleared out on schedule.

## 2026.12.5.100
The Farm Planning pages use the same text sizes and control heights as the GIS map on a desktop. They were too big before. On a phone or tablet they keep their large touch sizes.

## 2026.12.5.99
The farm plan's drawing tools (points, lines, areas, shapes, notes, access routes and pins) are now on the Farm Planning Plan map, on the farm you pick there. The GIS map no longer shows any farm plan buttons or menu items.

## 2026.12.5.98
The NSW soil and vegetation map layers no longer overload the server on farms with very large vegetation areas.

## 2026.12.5.97
Satellite images now load in every format Copernicus sends, so crop pages fill in where they came back empty.

## 2026.12.5.96
Rice crops now get their satellite images (vigour, nitrogen and moisture) fetched automatically each day, within the agreed budget.

## 2026.12.5.95
Behind the scenes: we can work out the satellite cost of a season before spending anything.

## 2026.12.5.94
Rice Watch now keeps a crop even when the RTR file stops listing it, and shows it as "not in RTR's latest file" instead of losing it.

## 2026.12.5.93
Staff crop pages can show the patches that fell back in three strengths (small, medium and large drops), with the area of each.

## 2026.12.5.92
Behind the scenes: we can now fetch three satellite measures (vigour, nitrogen and moisture) for the price of one request. Nothing uses it yet.

## 2026.12.5.91
Behind the scenes: a test fix only. Nothing you see changes.

## 2026.12.5.90
Behind the scenes: our satellite image store can now hold more than one kind of image per date. Nothing you see changes yet.

## 2026.12.5.89
Staff RTR page on a phone: a shorter list of paddocks by date.

## 2026.12.5.88
Staff crop pages can now read three new measures from our own satellite images: the change since the last clear image, how even the crop is, and the patches that fell back.

## 2026.12.5.87
Staff RTR pages follow the shared text sizes.

## 2026.12.5.86
A small security fix in the Home Assistant link GSM uses. Restart Home Assistant once after this update.

## 2026.12.5.85
Text across the staff pages now follows the map's sizes: a little smaller on a computer, larger on a phone.

## 2026.12.5.84
Behind the scenes for staff pages only; nothing changes for growers.

## 2026.12.5.83
Staff RTR paddock page: the region average lists its farms.

## 2026.12.5.82
Behind the scenes for staff pages only; nothing changes for growers.

## 2026.12.5.81
Staff RTR paddock page: an Open in RTR dashboard button on desktop and iPad.

## 2026.12.5.80
Behind the scenes: an Open in Real Time Rice action, checked and recorded on each use (the page buttons follow).

## 2026.12.5.79
Staff RTR pages: easier-to-read text on desktop.

## 2026.12.5.77
Behind the scenes for staff pages only; nothing changes for growers.

## 2026.12.5.76
RTR (staff): the pages now look like the approved mocks. On a computer, the light V27 Timeline and outlined switches; on a
phone, one row per paddock with its next date. Region buttons at the top, and a new "Paddocks by date" table (sort by PI,
flowering or 22 %; next 14 days). The old RTR data pages are no longer linked.

## 2026.12.5.75
Behind the scenes for staff pages only; nothing changes for growers.

## 2026.12.5.74
RTR: picking a farm in the search shows its Farm Timeline on the same page; each paddock opens its crop page.

## 2026.12.5.73
RTR: one search box finds a farm or a business; a business shows the stages across all its farms. Smaller text and timeline rows. RTR left Insights (it is under In the field).

## 2026.12.5.72
RTR crop page: the region average, N at PI for each zone of the paddock against RTR's target, and an example from the paddock's own last season.

## 2026.12.5.71
Behind the scenes: the app's look now comes from the shared PaddiSense theme package. Nothing should look different.

## 2026.12.5.70
RTR: each crop's N uptake target band and its N uptake at PI per zone are kept with the crop; seasons that a
new file does not include are no longer removed.

## 2026.12.5.69
RTR crop page: the phone layout, past years you can hide on the growth charts, and N uptake against RTR's own prediction at PI.

## 2026.12.5.68
RTR: staff can compare a crop with the average of the same variety across at least five farms in its region this
season (no farm is named).

## 2026.12.5.67
Home and RTR statistics: yield figures appear only when the RTR file has them (never as 0); the paddock count tile is gone.

## 2026.12.5.66
RTR paddock page shows the cards for the crop's stage (nitrogen before PI, harvest dates at the end, results after harvest).
Home: tap "Events today" to see those events. Events list: click a row to open the event and edit it; no ids on show.

## 2026.12.5.65
RTR: every card folds away from its heading and stays the way you left it; shorter card names.

## 2026.12.5.64
RTR paddock page: Growth vs history compares this crop with the variety's last 7 seasons or all crops on the farm.

## 2026.12.5.63
RTR: each paddock page opens with its stage line and milestone dates; the RTR page shows every paddock's stages for a business.

## 2026.12.5.62
On the map, a paddock's Farm Plan button now opens the farm in Farm Planning, and Open CRM is at the top of the business card.

## 2026.12.5.61
Real Time Rice files go in the main Import data upload, like any other file. Rice watch is now called RTR, and has a tile under Insights too.

## 2026.12.5.60
Rice watch: open a farm to see its rice paddocks on a map — how each compares with past crops, what changed since the last image, or which are close to PI. Tap a paddock for its details.

## 2026.12.5.59
No change you will see: the office can load each grower's Real Time Rice link from one file, and a grower's dashboard shared across farms now shows each farm only its own paddocks.

## 2026.12.5.58
Rice watch: a list of the rice paddocks that need a look today, and a page for each paddock with its latest satellite images and its growth curve against the same variety on that farm. Admins can fetch a farm's Real Time Rice data straight away instead of waiting for the morning.

## 2026.12.5.57
Import pages show a big spinning wheel while a file is read or applied, and a second click does nothing. Crops Near Me on a computer (no location) still lets you pick a variety and see it on the map.

## 2026.12.5.56
No change you will see: an office import pressed twice is now refused cleanly instead of risking a double write.

## 2026.12.5.55
No change you will see yet: the office's Rice watch gains a farm map, a history band and the latest satellite images.

## 2026.12.5.54
No change you will see yet: an office page that estimates a yield map from deliveries and satellite images. It switches on later.

## 2026.12.5.53
No change you will see: a further lock so one grower's portal can only ever read that grower's own farms.

## 2026.12.5.52
No change you will see: a new office tool that measures which parts of a paddock stay low or high year after year.

## 2026.12.5.51
No change you will see yet: the office can now keep each NSW farm's soil and vegetation maps.

## 2026.12.5.50
No change you will see: the office map search can now look up people for staff, within their own regions.

## 2026.12.5.49
MapRice files now also update paddocks that were drawn by hand or from a shapefile (PaddiSense-drawn ones are still kept), and a crop on a moved paddock lands on its new outline.

## 2026.12.5.48
Held boundaries: the map shows GSM's paddocks (named) under the MapRice shape's outline, and how much they overlap. Import results: find a farm by its number, Farm Ref or business; farms with nothing changed are folded into one line. Farm Planning: the business search is the same as the GIS map's.

## 2026.12.5.47
No change you will see: two small safety fixes to Rice watch's server side.

## 2026.12.5.46
Season capture: change the same thing on several paddocks at once (stage, product, rate, date, method or sowing details), checked before it saves.

## 2026.12.5.45
No change you will see yet: Rice watch gets its server side (each farm's Real Time Rice link, kept sealed; a daily read of
the crops and their satellite curves; the list of paddocks that need a look). The Rice watch screens follow.

## 2026.12.5.44
Season capture: change the date, crop stage or water rate of a chemical application.

## 2026.12.5.43
No change you will see yet: the saved brews list and editing many records at once get their server side; the Season capture screens for them follow.

## 2026.12.5.42
Season capture: change a paddock's sowing date, and choose which fertiliser lines recorded at sowing move with it.

## 2026.12.5.41
Farm Planning's Plan map: a list of each farm's paddocks with their areas, a paddock's details, setting Irrigated or Dryland on many paddocks at once, and "Which is right?" when PaddiSense and GSM disagree.

## 2026.12.5.40
Season capture: changing a sowing date offers to move its fertiliser with seed and sowing urea too; any you had already re-dated stay where you put them. A date outside the record's season is refused with a plain message.

## 2026.12.5.39
Season capture: record the sowing rate (kg/ha) when you sow, or set it later on the paddock's card; a paddock is complete only once its sowing rate is in. Failure messages now read as failures, in plain words.

## 2026.12.5.38
Season capture: the paddock cards now load, with each paddock's sowing, applications, chemicals and nutrient totals, and how many paddocks are complete (a sowing needs its date and rate). Sow records the sowing and its fertiliser with seed and sowing urea in one go, linked to the sowing. A line can be edited or deleted from its card.

## 2026.12.5.37
Season capture: "Same as paddock…" copies one paddock's sowing and fertiliser lines to the selected paddocks, adding only what each is missing.

## 2026.12.5.36
Season capture: record a chemical application on one paddock or many (date, crop stage, products and rates, applicator, water rate), and save a tank mix as a brew that every staff member can pick.

## 2026.12.5.35
Season capture: add a fertiliser application to one paddock or many at once, and edit or delete a line. Leave the date blank and each paddock gets an estimated date from its sowing, marked "est." until someone sets it.

## 2026.12.5.34
New for staff on a computer: **Season capture** (In the field). Pick a business, farm and crop year to see every paddock's sowing and applications, how many are complete, and sow one paddock or many at once. Adding applications, chemicals, editing and copying follow next.

## 2026.12.5.33

No change you will see: GSM's developer tests now run on stand-in keys and can no longer read or touch the real security keys on the box.

## 2026.12.5.32

Staff screens: saving a business, farm, sample campaign, sub-region or seed variety with a region typed in different capitals now saves it, and an unknown region gets a clear "nothing was saved" message instead of an error.

## 2026.12.5.31

No change you will see: GSM's developer tests no longer touch the live database role the app runs as.

## 2026.12.5.30

- An event you change or delete on the Farm app now updates GSM too: the change reaches every copy GSM holds, and a delete is reversible on GSM. If staff at GSM have already corrected that event, their correction is kept. When staff correct an event in GSM, its application or sowing record now follows the correction.

## 2026.12.5.29

- Staff map: deleting a paddock that other records still use now explains what is holding it, instead of failing with a server error. Nothing is deleted.

## 2026.12.5.28

- Behind-the-scenes fix: a staff account's regions are always saved as real region names, whatever their letter case; a name that is no region is refused with a clear message.

## 2026.12.5.27

- Behind-the-scenes fix: staff map permissions treat a region name the same whatever its letter case.

## 2026.12.5.26

- Behind-the-scenes fix: every "this season" figure (Hub, Rice Area, owner and farm cards, Benchmark, phone events) now follows the season whose dates hold today.
- The phone Events list's season chips mark this season by its dates, not the season flag.

## 2026.12.5.25

- Behind-the-scenes fix: a farm share dated to start later no longer counts as current (what a farm box syncs, Admin's farm list, the self-test).
- Behind-the-scenes fix (follow-up): a farm share with an end date set is treated as ended, as before; only a share dated to start later now waits until it starts.

## 2026.12.5.24

- When one water source is down, its dams and river gauges keep their last reading, marked "Not updated", instead of going blank.
- The Water page charts show a dam the source didn't answer as "Not updated" instead of its old figure, and its last-reading time is shown in local time.
- Water page charts now show a gap on days a dam's reading didn't update, instead of joining the line across them.

## 2026.12.5.23
Behind the scenes: staff can accept a boundary upload only into a farm in their own regions, and two staff accepting at once can't slip past that check.

## 2026.12.5.22
Behind the scenes: a staff member sees an upload filed under another region's farm listed apart, and can't open that farm.

## 2026.12.5.21
Behind the scenes: the map's farm list shows staff only the uploads in their own regions.

## 2026.12.5.20
Behind the scenes: the map shows staff only the boundary uploads in their own regions.

## 2026.12.5.19
Behind the scenes: a farm you can't see now looks exactly like one that doesn't exist, and the farm panel says so in plain words.

## 2026.12.5.18
Behind the scenes: checks that keep GSM's page layout consistent. Nothing you see changes.

## 2026.12.5.17
Behind the scenes: GSM starts up more reliably after a database password change.

## 2026.12.5.16

- Behind the scenes: your region is now saved in one consistent form when your box enrols, and staff get a health check that spots a box whose region doesn't match a known region. Nothing changes on your screens.

## 2026.12.5.15
On the phone, add a new contact person to a grower: open People on the grower card and tap Add contact. A Record contact button now sits at the top of every business page.

## 2026.12.5.14
- Staff can only see and edit the contacts in the regions they look after when working on a farm from the map.

## 2026.12.5.13
- Staff can only accept or reject a grower's boundary changes in the regions they look after.

## 2026.12.5.12
- On older installs, a paddock's alternative names are tied back to their paddock again when GSM starts, so they can no longer be left pointing at a deleted paddock.

## 2026.12.5.11
What's Near Me keeps the map on you while you drive; drag the map or tap a farm to look around, then tap Re-centre.

## 2026.12.5.10
- Staff limited to some regions can no longer open a grower's boundary push that their own review list does not show them.

## 2026.12.5.9
- Staff limited to some regions no longer learn whether a farm number is used in a region they cannot see.

## 2026.12.5.8
- The map's events layer shows only events from the regions you are given.

## 2026.12.5.7
- Admins and staff only see and change the regions they are given.

## 2026.12.5.6
- Test-only change; nothing you will see.

## 2026.12.5.5
- Test-only change; nothing you will see.

## 2026.12.5.4
- Test-only change; nothing you will see.

## 2026.12.5.3
- Test-only change; nothing you will see.

## 2026.12.5.2
- The map and page top bars, their buttons and the map's filters are smaller on a desktop screen; phones and touch screens keep the larger buttons.

## 2026.12.5.1
- No change of its own: brings this water work up to date with the latest GSM.

## 2026.12.5
- When the water sources are down, the Water page keeps the last good readings and says the refresh got no readings.

## 2026.12.4.2
- No change of its own: brings this map work up to date with the latest GSM.

## 2026.12.4.1
- Picking a large region on the map now moves the map to it.

## 2026.12.4
Internal (review branch, not on DEV): the map paddock list is capped and region-filtered on the server; the map says when it shows only the nearest paddocks and fetches more as you move.
## 2026.12.3.4
- Test-only change; nothing you will see.

## 2026.12.3.3
- Typing in the business box on the Farm tab now shows only businesses that match, with the exact name at the top, and says "No match" when nothing does.

## 2026.12.3.2
- Pressing Refresh Now on the water page no longer makes you wait: the fetch runs in the background and the page updates itself when it finishes.

## 2026.12.3.1
- The import's note about a paddock that became a PaddiSense paddock now says its crop was left as it was.
- Importing the same MapRice file again now clears the earlier import's waiting crop wherever the crop is placed.
- If a paddock becomes a PaddiSense paddock between the preview and the import, the import leaves it and its crop alone, and says so.
- When MapRice's blocks no longer line up with a farm's paddocks, GSM now takes MapRice's layout for that farm: paddocks that match keep their history, paddocks MapRice split are retired into the new ones, and the crop lands where MapRice drew it. Farms with PaddiSense paddocks are never changed this way, the preview lets staff keep a farm on the earlier import rules, and Undo puts everything back. Importing the same file again now settles the crop cards the earlier import held.
- When staff make a new paddock from a MapRice shape the import held, GSM now refuses it if it would lie over part of a paddock already there, and names that paddock so the crop can be placed on it instead.

## 2026.12.3
The map: with All regions and a large area, paddocks show from zoom 12 (or after picking a region, business or farm) with a note saying so, and the map opens on Australia: no more freezing. After a failed load the map tries again when you move. Error messages no longer show codes.

## 2026.12.2.2
- A paddock event, planting, crop stage or irrigation saved without a date is now refused with a message, instead of quietly being dated today.

## 2026.12.2.1
- Land plan: if the irrigation list fails to reload, the paddocks already shown stay, and a refused change puts the old choice back.

## 2026.12.2
The map: paddock names sit centred on their paddock and only show where they fit; farm names always show; draw and measure instructions show at the foot of the map instead of under the top bar; Edit farm from the right-click menu opens the right farm; the Farm plan panel no longer covers Save and Cancel; the edit tools show their icons; messages no longer block the buttons under them; on a tablet, closing Record event closes the panel again.

## 2026.12.1
The map: farm and paddock lists are one tidy full-width column (long names wrap inside their box); search results no longer overlap; when the server is busy or restarting the map says so instead of "unexpected answer"; zooming quickly no longer loads every step; Farm plans on a tablet shut the panel so the map is visible.

## 2026.11.2.259
Behind the scenes: GSM's developer test tools install cleanly again. Nothing changes for staff.

## 2026.11.2.258
A slimmer top bar: smaller Home, Back and page buttons and text. The business / region box over the map is gone (the Where card in the panel still names the place).

## 2026.11.2.257
Behind the scenes: GSM's own test runs can no longer overwrite the record of the last restore check, so the Rebuild page's restore proof shows only real presses.

## 2026.11.2.256
The map is quicker zoomed out: farm and paddock names appear once you zoom in far enough to read them. The "On the map" box starts closed.

## 2026.11.2.255
The map has its new layout (the approved V16 mock): one card per pick, a tools menu on long-press or right-click, a bottom sheet on tablets and phones, and the paddock tree is gone in favour of search and the Where card.

## 2026.11.2.254
Map search and the map only ever show the regions you are allowed to see.

## 2026.11.2.253
The GSM map is rebuilt: one map context, faster search, and edits that refuse a stale or locked paddock instead of overwriting it.

## 2026.11.2.252
No change you will see: a release check now recognises the existing access checks on four admin pages.

## 2026.11.2.251
An admin limited to some regions can no longer end or share a farm's ownership, or import a map file onto a farm, outside their own regions.

## 2026.11.2.250
Test-only change; nothing you will see.

## 2026.11.2.249
An admin limited to some regions can no longer import RTR data into another region or move a farm into a region they don't have.

## 2026.11.2.248
Test-only change; nothing you will see.

## 2026.11.2.247
Changing alerts, regions, the region map or running the self-test now needs an admin with access to every region.

## 2026.11.2.246
Admins limited to some regions now see only their own regions' farms, growers and records, and can't give themselves more access.

## 2026.11.2.245
Test-only change; nothing you will see.

## 2026.11.2.244
Internal safety change: if a database rollback ever leaves the land history writers in the wrong mode, GSM repairs them at its next start.

## 2026.11.2.243
Test-only change; nothing you will see.

## 2026.11.2.242
Test-only change; nothing you will see.

## 2026.11.2.241
Internal housekeeping; nothing you will see.

## 2026.11.2.240
Test-only change; nothing you will see.

## 2026.11.2.239
Test-only change; nothing you will see.

## 2026.11.2.238
Clicking a paddock on the map now opens it under the current season in the tree.

## 2026.11.2.237
Internal safety change: paddock and land history records can no longer be edited, only added to by GSM itself.

## 2026.11.2.236
Importing an older season no longer redraws this season's paddock shapes; any shape change is held for you to review.

## 2026.11.2.235
Internal safety change: if GSM's request-role setting names a role it can't use, GSM refuses requests instead of running them with full database rights.

## 2026.11.2.234
Internal safety change: CRM history records can no longer be edited, only added to by GSM itself.

## 2026.11.2.233
Internal safety change: a contact's consent history can no longer be edited, only added to by GSM itself.

## 2026.11.2.232
Near Me's Back button only takes you back to a GSM page.

## 2026.11.2.231
Internal tidy-up; no change you will see.

## 2026.11.2.230
Map data for a user with no region, or an unknown one, now shows nothing rather than everything.

## 2026.11.2.229
The admin map now shows each person only the data they are allowed to see.

## 2026.11.2.228
Rebuilding a data set keeps working once GSM runs with its own limited database login.

## 2026.11.2.227
Background tidy-up keeps working once GSM runs with its own limited database login.

## 2026.11.2.226
Housekeeping keeps working once GSM runs with its own limited database login.

## 2026.11.2.225
The map's tiles and pending paddocks now show only your own region's data.

## 2026.11.2.224

No visible change.

## 2026.11.2.223

What's Near Me now has a Back button to the card you came from; Farm Planning fits the screen with its tabs in the top bar.

## 2026.11.2.222
GSM starts safely on an older box even if some old data needs tidying first; the self-test page shows what to fix.

## 2026.11.2.221

On the Crops Near Me map, crops with no variety now show and filter, and the crop card's button reads Open Details.

## 2026.11.2.220
The map's paddock and crop lists show only the regions you look after.

## 2026.11.2.219

The crop card's buttons on the Crops Near Me map are easier to tap.

## 2026.11.2.218

Crops Near Me has a "Map - All Crops" button: every crop this season on a map, coloured by variety.

## 2026.11.2.217

The Crop and Fallow import preview can no longer fail because of its crop-type check.

## 2026.11.2.216

Near Me and Crops Near Me now always show this season's crops (CY27), and the map colours paddocks by crop straight away.

## 2026.11.2.215

Farm Planning: the Plan map says when it's loading, keeps your last view if GSM can't be reached (and holds saving until it's back), and says what to do when a farm or business has nothing to show yet.

## 2026.11.2.214

Farm Planning: a new Plan map shows a business's farms and their paddocks on one map, with each paddock's irrigated or dryland answer.

## 2026.11.2.213

Behind the scenes: the Farm Planning pages' styles now match the approved design.

## 2026.11.2.212

Behind the scenes: GSM now tells PaddiSense Admin on every check-in whether it can send alerts.

## 2026.11.2.211

No change you'll see: a fix to one of GSM's own tests.

## 2026.11.2.210

Behind the scenes: if the daily backup fails, it now waits longer between retries, and the alert says why the backup is late.

## 2026.11.2.209

Portal sign-in: if your two-step sign-in was reset by your GSM office, you now get an email code to finish signing in, instead of going straight in on your password.

## 2026.11.2.208

Behind the scenes: the change history of bays and paddocks is protected the same way.

## 2026.11.2.207

Behind the scenes: the change history of your records is now protected so only the system itself can write it.

## 2026.11.2.206

On the staff decision-help editor, buttons a person's role can't use are now greyed, with a note saying which role they need.

## 2026.11.2.205

On the phone Events page, choosing All in a filter now shows every event instead of an error.

## 2026.11.2.204

In decision help, New draft is greyed with the reason when you cannot create drafts.

## 2026.11.2.203

Behind the scenes: GSM now checks that each box registration really came from Admin for that box.

## 2026.11.2.202

Changing a staff password now signs that account out everywhere else.

## 2026.11.2.201

The Farm Planning tile now opens the planning map.

## 2026.11.2.200

GSM's self-check now says when Home Assistant needs a restart to load the latest GSM proxy.

## 2026.11.2.199

Behind the scenes: only staff can switch benchmarking on or off, and every switch is recorded.

## 2026.11.2.198

The portal's season-snapshot count now counts only your own farms.

## 2026.11.2.197

Behind the scenes: an automatic check now proves GSM refuses forged saves on real pages. Nothing changes for you.

## 2026.11.2.196

Behind the scenes: GSM can now store crop-greenness (NDVI) maps on a 10 m grid. Nothing new to see yet.

## 2026.11.2.195

Printing a farm plan with nothing changed since your last print now reuses that version instead of saving a new one.

## 2026.11.2.194

Behind the scenes: Farm Planning now checks one list of who may do what. Nothing changes for anyone today.

## 2026.11.2.193

**Staff screens only.** Nothing changes for growers.

## 2026.11.2.192

**Staff screens only.** The Self-Test page lists its checks alphabetically. Nothing changes for growers.

## 2026.11.2.191

**No change for anyone.** Test tooling only.

## 2026.11.2.190

**Staff screens only.** Nothing changes for growers.

## 2026.11.2.189

**Staff screens only.** Saving on a staff page that has been open a long time may now ask you to reload first. Nothing changes for growers.

## 2026.11.2.188

**Staff screens only.** Groundwork for paddock NDVI and yield maps. Nothing changes for growers yet.

## 2026.11.2.187

**Staff accounts only.** A staff member on a temporary password must change it before any other GSM page opens. Nothing changes for growers.

## 2026.11.2.186

**Staff screens only.** Nothing changes for growers.

## 2026.11.2.185

**Staff screens only.** Nothing changes for growers.

## 2026.11.2.184

**Staff screens only.** The self-test no longer calls a disabled safety trigger armed. Nothing changes for growers.

## 2026.11.2.183

**Staff screens only.** A farm's own SAP number is no longer replaced by its business's number. Nothing changes for growers.

## 2026.11.2.182

**Staff screens only.** Farm plans can flag a paddock whose recorded irrigation disagrees with the mapped land cover. Nothing changes for growers.

## 2026.11.2.181

**For staff.** GSM can now import the mill's harvest deliveries and place each one on the right paddock, or hold it for a person to check. Yields from deliveries follow. Nothing changes on your screens yet.

## 2026.11.2.180

**Behind the scenes only.** Tighter checks on the permanent farm and paddock IDs added in .175. Nothing you see changes.

## 2026.11.2.179

**Behind the scenes, for staff.** GSM can now record that a person confirmed whether a paddock is irrigated, and asks again if your PaddiSense box later says otherwise. Nothing on your screens changes yet.

## 2026.11.2.178

**Staff screens only.** Long tile names on the GSM home screen no longer break in the middle of a word. Nothing changes for growers.

## 2026.11.2.177

**Staff screens only.** Grower Services operators can now edit, delete and merge products, crops and varieties, applicators and sample types, not only admins. Nothing changes for growers.

## 2026.11.2.176

**Staff screens only.** GSM's pages take on the new PaddiSense look. Nothing changes for growers.

## 2026.11.2.175

**Behind the scenes only.** Every farm and paddock in GSM gets a permanent ID that will match the same paddock on your PaddiSense box. Nothing you see changes yet.

## 2026.11.2.174

**Staff screens only.** Data Management's entry pages get their final names and a step guide, admins get one Lists page for every shared list, and the near-me card shows the right Irrigated / Dryland label. Nothing changes for growers.

## 2026.11.2.173

**Behind the scenes only.** GSM gains the tables that will let every PaddiSense app share one set of lists (crops, chemicals, roles and so on). Nothing you see changes yet.

## 2026.11.2.172

**Staff screens only.** Data Management gains a Review pending changes page and a Held boundaries page. Regions are edited in one place, Region mapping. Export data covers the whole industry within each staff member's regions. Nothing changes for growers.

## 2026.11.2.171

**Staff screens only.** Data Management is one page, with one Import data door for every file type. The import history shows how to undo each import, or says plainly where an import can't be undone there. Nothing changes for growers.

## 2026.11.2.170

Dam levels on the Hub and the phone Stats page now refresh on their own every 6 hours, so they don't go out of date.

## 2026.11.2.169

GSM staff can fill in harvest tonnes and moisture that older Farm harvests left blank, and undo it. A figure someone typed by hand is never changed.

## 2026.11.2.168

On a phone, the Stats page now ends with a Dam storage card. For each of the four dams it shows how full the dam is, a bar, its volume against its capacity, and inflow and outflow where the source publishes them.

## 2026.11.2.167

The Home screen tiles have a lighter look: a light card with a coloured band and icon for each group.

## 2026.11.2.166

The Hub's water card shows all four Riverina dams again. Hume and Dartmouth now read from their working sources. Dartmouth's reading carries its own date, as its source updates a few days behind.

## 2026.11.2.165

Harvests recorded in PaddiSense Farm now show their tonnes and moisture in GSM, including a harvest recorded as 0.

## 2026.11.2.164

GSM has a new layout: the side menu is gone, and the Home screen shows 9 group tiles. Each page's top bar has Home and Back buttons and shows where you are.

## 2026.11.2.163

Behind the scenes only: unused code tidied. Nothing you see changes.

## 2026.11.2.162

When you record an event on the map or in the portal, the date now starts empty: tap Today, Yesterday or Pick a date. This stops an event being saved under today's date by mistake.

## 2026.11.2.161

Behind the scenes only: GSM now uses the same number library version as Farm, so the two can share their map and analysis code. Nothing you see changes.

## 2026.11.2.160

**MapRice import list: the count now shows only what is new to look at, and how much is still waiting from earlier imports.**

## 2026.11.2.159

**MapRice import: re-importing the same file shows what is new and what is still waiting, and every item has a button to open it.**

## 2026.11.2.158

**SAP farm import: waiting MapRice blocks are never placed over a hand-drawn paddock, and an undo that can't take a block back now says which one and why.**

## 2026.11.2.157

**SAP farm import: the result now shows how many rows matched a farm GSM already had, and MapRice blocks that were waiting for a new farm are placed when SAP adds it.**

## 2026.11.2.156

**Import preview: when a paddock can't be merged because the paddock it would join is waiting for a check, the preview now says so.**

## 2026.11.2.155

**Import: for a farm with no PaddiSense paddocks, MapRice's Crop and Fallow file now replaces its paddocks in one go (hand-drawn ones are kept). The preview shows one card per farm. Map: changing Irrigated/Dryland or moving a farm to another business now updates the tree straight away.**

## 2026.11.2.154

**MapRice can now merge paddocks.** When a MapRice block covers two or more paddocks, they become one: the paddock that stays keeps its history and takes this season's crops, plantings and events; earlier seasons stay with the paddocks as they were. Hand-drawn and PaddiSense paddocks are never merged away, and the import's Undo puts everything back.

## 2026.11.2.153

**Import: the old SAP planting survey can no longer be placed by hand either. MapRice's Crop and Fallow file replaces it.**

## 2026.11.2.152

**Map: the paddock list and the map now update straight away when you rename, delete, redraw, merge or cut a paddock — no page refresh — and saving no longer zooms the map out.**

## 2026.11.2.151

**MapRice's Crop and Fallow file now replaces the SAP planting survey.** Each MapRice run retires the survey crops on the paddocks it plants, and a MapRice crop steps aside once PaddiSense has its own sowing there. The run lists both, and Undo puts them back. A crop waiting for its paddock's outline now says which outline it waits on.

## 2026.11.2.150

**A deleted PaddiSense sowing no longer stops a MapRice crop.**

## 2026.11.2.149

**MapRice fills empty PaddiSense paddocks only.** If your PaddiSense paddock has no crop recorded for the season, the MapRice crop is added; if PaddiSense already has one, it is left as it is.

## 2026.11.2.148

**Safer MapRice renames.** A paddock only takes MapRice's name when the two shapes really are the same paddock; a paddock MapRice has split into two is shown to staff instead of renamed. A small colour fix in the event wizard.

## 2026.11.2.147

**MapRice files now name, draw and plant every paddock except the ones your farm keeps.** Paddocks from PaddiSense, or drawn or imported by hand in Grower Services, keep their name and shape, and MapRice crops are not put on PaddiSense paddocks; these are counted, not listed one by one. A paddock MapRice calls by another name takes MapRice's name (its history stays with it). Irrigated or dryland now carries over when paddocks are merged, cut or replaced.

## 2026.11.2.146

**MapRice crop and fallow maps now update paddock boundaries in Grower Services.** A new shape replaces the old one (the old one is kept and can be put back). A change that would take ground from a paddock your farm drew itself is held for staff to check, and big changes are listed. The old MapRice "Paddock Export" import is gone.

## 2026.11.2.145

**Grower Services pages work better on a phone.** Bigger text and buttons on the grower card, a Call button that lists who to ring, crop zones coloured by variety on the map, and the event wizard fits small phones.

## 2026.11.2.144

**Recording an event on your phone is clearer.** The step counter shows where you really are. When Next is grey, a line tells you what is still needed. The applicator you pick is clearly marked, and if your farm has only one it is picked for you.

## 2026.11.2.143

On the GSM map, clicking a crop zone now opens its paddock on the right, where you can edit the crop. The black box that appeared around a clicked zone is gone.

## 2026.11.2.142

After a database-password reset on your box, this add-on keeps talking to the rest of PaddiSense straight
away. It no longer needs a restart first.

## 2026.11.2.141

- MapRice crops now show in the tree; a crop whose ground is already taken is listed, not hidden.
- Recording an older sowing or harvest no longer changes what a paddock shows as its current crop.
- Staff: a page to review MapRice rows that were held back, with a safe undo.
- The land plan prints from a link instead of a pop-up window.

## 2026.11.2.140

- Staff, please note: MapRice crops imported in this version do not appear in the paddock tree until the next update, so wait for it before importing MapRice. Before importing the nutrient workbook, undo any earlier nutrient import still shown as applied.

- Staff: the MapRice import now brings in crops only — one planting per paddock and variety — and no longer records fallow.
- Staff: the nutrient workbook import records each application on its own line (date, product and rate), so repeat applications are kept apart.

## 2026.11.2.139

- Staff: MapRice's Crop and Fallow export can be imported for a chosen crop year — plantings and fallow land on the right paddock, anything that doesn't match is listed for review, and an import can be undone.
- Staff: the nutrient workbook import reads column headings however they are spaced, and tells you when a checking column is missing.

## 2026.11.2.138

- Staff: one SAP import page — upload, see what will change, apply, and undo if needed. The planting survey is the first report on it.
- Staff: nutrient figures per hectare (N, P, S, Zn) and fertiliser cost per hectare are worked out from the applications GSM holds, with a page to check them against a source.

## 2026.11.2.137

- Staff: a paddock shape someone edits on the map is kept as their edit; shapes that only came from MapRice keep updating from MapRice.
- Staff: the CY26 nutrient workbook can be previewed, imported and undone from the import page.

## 2026.11.2.136

- Staff: the survey import now takes SAP's full 39-column Planting survey as well as the short template, and keeps depot, material, pool, re-sow and loss details.
- Staff: RTR Data charts and the Insights pages load again.
- Staff: a one-time setting lets GSM set up its own limited database account, then clears itself.

## 2026.11.2.135

- Staff: on the map's land list, "All not yet set" and "Ticked" set irrigation for many paddocks with one confirm, and the list keeps its place when it reloads.
- Staff: Self-test now says whether the grower portal really reaches this box, and goes red if the database access path skips its per-grower checks.
- Growers (portal): if the portal cannot reach the farm records, it now says so in plain words instead of showing an empty page.

## 2026.11.2.134

- Staff (DEV boxes only): emails sent from a box set to the test portal now link to the test portal. No change on the live portal.

## 2026.11.2.133

- Staff (DEV boxes only): a GSM box can be set to serve the test portal. On it, only businesses marked "Test business" can sign in to the grower portal. No change for growers on the live portal.

## 2026.11.2.132

- Staff: decision help can be written, reviewed and published in GSM (rice, your 16 crop stages). Growers see it on the portal once a version is published.
- Staff: event photos upload from the map again.

## 2026.11.2.131

- Staff: the GSM Settings page saves what you type again (Portal Secret, webhook URL, satellite login).

## 2026.11.2.130

- Recording a planting, crop stage or irrigation from the grower portal is safe to retry: a resend after a lost
  reply records once. Planting notes are saved, and the record names who made it from their sign-in.

## 2026.11.2.129

- Grower portal security: your second factor can't be changed with a sign-in session alone; after 10 wrong codes in
  an hour your sign-in pauses for 15 minutes and you get an email asking you to change your password; the portal
  shows only your own RTR records; junk traffic can no longer lock growers out.

## 2026.11.2.128

- The NDVI page's Fetch button works again.

## 2026.11.2.127

- Security fixes for the connection between PaddiSense Admin and GSM.

## 2026.11.2.126

- Security fixes for the connection between grower boxes and GSM, and for portal sign-in.

## 2026.11.2.125

- Security fixes for the connection between grower boxes and GSM, and for portal sign-in.

## 2026.11.2.124

- Security fixes for the connection between grower boxes and GSM, and for portal sign-in.

## 2026.11.2.123

- Security fixes for the connection between grower boxes and GSM, and for portal sign-in.

## 2026.11.2.122

- Grower portal: when this update arrives, a person linked to a farm can see that farm only. Staff can widen it to the whole business on the person page.

## 2026.11.2.121

- Behind the scenes: GSM now keeps a full history of every change to businesses, farms, owners and contacts, and a mapping of every SAP report column. Each farm's owner was listed twice; that is fixed.

## 2026.11.2.120

- Field staff can connect the new field sampling app on their phone to their GSM account with a one-time code (Sampling → Field app). The app is not out yet; this is the groundwork.

## 2026.11.2.119

- Two people can now share one email address (for example a husband and wife). Each portal login still needs its own email.

## 2026.11.2.118

- Person page → Portal: tick which businesses or farms a person sees in the grower portal. A ticked business includes farms added to it later.
- Person page → Farms: "Link all farms" of a business in one click.
- Long pick lists (farms, businesses, people) are now searchable and sorted A to Z.
- Sample campaigns have a review page: download CSV, publish results to the grower, close or reopen the campaign.

## 2026.11.2.117

- New Config → Lists → Sample Types: Nitrogen, Tissue Test, Moisture Test, Soil Test, Observation Point. Add or turn off types here.
- Sample points dropped on the desktop map now show on the phone as planned, with variety and crop-health zone filled in.
- Sampling progress no longer drops when results are entered; a removed result stays removed; a note saves on its own.
- New sample campaigns pick their region from a list.
- Farm plan print zooms to the farm and offers a Satellite, Street or no background.
- The Irrigated / Dryland list no longer rebuilds after each change.
- The Farm push review opens in the right panel of the map.

## 2026.11.2.116

- Paddock counts in the CRM, Home and the map count only paddocks in use — retired paddocks are history, not counted.
- A paddock drawn on the map that showed no area now has its area worked out from its shape.
- The owner card has View on Map: the map opens on all of that owner's farms.
- The owner card's farms are cards in alternating colours, with a bigger Farms heading.

## 2026.11.2.115

- CRM: pick an owner, then one of its farms — the farm's card opens under the owner's, with View on Map. A farm's page shows
  its paddocks as cards down the side. People is laid out like Owners, with a contact card.

## 2026.11.2.114

- Survey import: a survey line the grower entered under one paddock name can be placed on several paddocks; its hectares are
  split across them by paddock size.

## 2026.11.2.113

- Home page: a stats panel on the right — rice sown area by region, rice varieties by region, and dam storage. An admin picks
  what shows for each part of the season; each person can choose their own.
- Owners: one search and region filter over every owner, more useful columns (area, rice this season, main contact, last
  contact), and the owner's card on the right when you pick a row. Bigger CRM tabs.

## 2026.11.2.112

- Boundary import: Google Earth / phone-app `.kmz` files can be uploaded. A file that holds only map pins now says so in plain words
  instead of a parser error.

## 2026.11.2.111

- Map: sowings sent from PaddiSense before crop zones existed in GSM now show their crop zones too (bay by bay where the
  varieties were mixed).

## 2026.11.2.110

- Map: every event in the left-hand tree has a tick box to show it on the map — one event, all of a type (e.g. Irrigation), or
  all of a paddock's events — the same as in Farm.

## 2026.11.2.109

- Map: click an event in the left-hand tree and it is drawn where it happened — its bay, crop zone or drawn area — the same as
  in Farm. An event recorded on a bay no longer shows as the whole paddock. Deleted events no longer appear in the tree.

## 2026.11.2.108

- Map: a paddock's crops now show in the left-hand tree as crop zones, the same as in Farm — from your PaddiSense sowings (bay by
  bay when varieties are mixed) and the crop survey.

## 2026.11.2.107

- Phone: a grower page's "not saved" message and its folded sections are easier to read.

## 2026.11.2.106

- Phone home: six tiles — Events today joins the five links; the separate Today heading is gone.

## 2026.11.2.105

- Phone: Grower Lookup opens at once with a loading circle while the growers come in.
- Phone: a new Stats tile — Rice area, the crop survey (each variety with its areas, each region with its varieties) and
  Real Time Rice. The home keeps the tiles and Events today.

## 2026.11.2.104

- Phone: Grower Lookup shows a loading circle while it opens, and a tapped page that is slow to appear shows one too.
- Phone home: four tiles (What's Near Me, Crops Near Me, Grower Lookup, Sampling), then Events today and the crop survey's
  varieties in hectares by area and by region.
- Phone: Record contact steps through one question at a time — big square tiles, three to a row, Back and Next at the bottom.

## 2026.11.2.103

- Phone: a grower's page has Event / Contact / Go to / Track fixed at the bottom — big buttons, always in reach.
- Phone: new Record Contact tile — find the grower, tap, record the call or visit in a few taps.

## 2026.11.2.102

- Phone: a grower's page now ends at Start tracking and the saved pins and routes.

## 2026.11.2.101

- Phone: new Crops Near Me tile — what is planted near you this season, with the survey numbers.
- Phone: What's Near Me's Crop card shows the survey's tonnes, potential yield, pool and depot.

## 2026.11.2.100

- Map search: the tree shows only the paddocks that matched, and the other paddocks fade so the matches stand out.

## 2026.11.2.99

- Map: Edit paddock lets you change the paddock's name and Irrigated / Dryland.
- Map: a new paddock keeps the map where it was, appears in the tree straight away and shows its area.

## 2026.11.2.98

- Map: paddock name labels show once zoomed in, so the map no longer freezes with labels on.

## 2026.11.2.97

- CRM Paddocks: shows the variety planted this season and finds paddocks by it.

## 2026.11.2.96

- Map: opening a farm or paddock from a link filters the tree to it and marks the paddock.

## 2026.11.2.95

- Self-test: two event checks no longer report a false failure.

## 2026.11.2.94

- Farm plans: choose a colour, line style and point shape for each kind of object in Farm Plan Settings.
- Farm plans: mark each paddock Irrigated or Dryland, and colour the plan by it.
- Farm plans: add text notes with arrows; they print with the plan.
- Printing a plan: tick boxes for a border, the report, notes and irrigated / dryland.
- Map: NSW lot / plan and road layers; with lots on, click open ground to see the Lot/DP.
- Map: add a farm from a business's panel, and add a pin or route from the top bar while tracks and pins are shown.
- Survey import review: farm number, business and a View Map button for each held line.

## 2026.11.2.93

- Farm plans: Zoom to plan and Print plan are now full-size buttons.

## 2026.11.2.92

- Farm plans: reprinting a saved plan version now shows every object it held, including types no longer offered.

## 2026.11.2.91

- Farm plans: Edit shape now shows the corners of zones and lines so you can drag them.
- Farm plans: the edit form's buttons fit inside the form, and Edit details takes you from the shape back to the details.
- The Edit Farm and Edit Bays buttons are now coloured like the others.

## 2026.11.2.90

- Farm plans: Edit shape lets you drag the corners of an area or line, or move a pin, then save.
- Fixed: drawing a line in the farm plan no longer asks whether to leave the plan.

## 2026.11.2.89

- Searching for a crop in the left panel now narrows the business list to the growers who have it; clear the search
  to see everyone again.

## 2026.11.2.88

- The map's top bar is simpler: Select, Identify and Clear are gone. Click a paddock to select it; press Esc or click
  empty map to clear.
- Measuring: the line shows as you draw and follows the mouse, Clear and Close buttons appear while you measure, and
  the active tool is clearly highlighted.
- Farm plans: a shed or house is now placed as a pin, with its floor area typed in.

## 2026.11.2.87

- The Crops layer shows what is planted in each paddock, coloured by crop with a legend, and the paddock panel lists
  the crop sown.
- Farm plans: choose which details each type of object asks for, and manage the dropdown choices, under Config →
  Farm Plan Settings.
- Farm plans: show names on the map per type, and print the plan to PDF with a legend, north arrow, scale bar and a
  report. Each print saves a version of the plan you can print again later.

## 2026.11.2.86

- Farm plans: start a plan from a paddock, farm or business ("New Farm Plan", or "Edit Plan" once it has one), then draw a
  Point, Line or Area and choose what it is.
- The details panel on the right lists its buttons and details in a clearer order with larger text, and you can drag its
  edge to make it wider.
- Fixed: clicking a paddock that was already selected cleared the panel.

## 2026.11.2.85

- Fixed: "+ New User", "+ New Person" and "Create Season" now take you straight to the form with the cursor in the first box.
  Before, on a short list, the click hardly moved the page and looked like it did nothing.

## 2026.11.2.84

- Fixed: selecting paddocks on the map stopped working once bays (or a grower's tracks) were shown. Clicking a bay now selects
  its paddock.

## 2026.11.2.83

- A paddock with no bays can copy its shape into the bay layer, then split or cut it into bays.
- A paddock's crop can be made from the paddock or from its bays in one press.

## 2026.11.2.82

- The map works from what you select: pick a paddock or farm and its actions (edit, add paddock, open in CRM) appear on
  the right; the tools for that edit appear along the top with Save and Cancel.
- The Explorer can search crops, events, farm plans and samples for a season and shows every match on the map.

## 2026.11.2.81
- When recording a track on the phone, the map can turn with you so the road ahead points up — tap "North up" to switch to "Track up".

## 2026.11.2.80
- Office staff can import the season's survey of sown crops; each sowing is matched to its paddock, and anything that does not match cleanly is held for a person to check.
- The phone's grower list shows farm numbers and the grower contact, with a button to call them.
- The farm visit page is now called the Grower Contact Form.

## 2026.11.2.79

- Tap a previous visit on a farm to see everything that was recorded: who, why, the outcome, the full notes and any follow-up.
- Drop-down boxes on iPhones are now full size and easier to tap.

## 2026.11.2.78
- Charts, map tools and icons now load from GSM itself, so they work with a weak or no internet connection.

## 2026.11.2.77

- Internal improvements — map labels always show names as plain text.

## 2026.11.2.76

- A business's Access section now shows only the pins on farms in your regions, as the map does.

## 2026.11.2.75

- Near Me: if it cannot get your position from Home Assistant, it now says so in plain words.

## 2026.11.2.74

- Internal improvements — no user-visible changes.

## 2026.11.2.73
- When recording a visit, you can tap the 🎤 on your keyboard to speak your notes instead of typing them.

## 2026.11.2.72
- Every box and list on the phone and iPad pages is bigger and easier to tap, and typing no longer zooms the page.
- The full-screen cards in What's Near Me keep all their text on the screen.

## 2026.11.2.71
- What's Near Me: tap a farm at the bottom to zoom to it — the chosen farm is white, the others grey. Tap a paddock and its
  details come up from the bottom as cards you swipe through (grower, farm, paddock, crop, events); hold a card to see all of
  it on its own screen.

## 2026.11.2.70
- What's Near Me can show where you are even when Home Assistant is opened without https, using the position the Home
  Assistant app reports for you (a few minutes old). Start tracking has moved off this map.

## 2026.11.2.69
- Rice area on the home page is now this season's rice from the crop layer, not every paddock marked as able to grow rice.
- On the phone, Today shows Events today and Rice area.

## 2026.11.2.68
- On an iPad, the home page's quick links and figures are shorter cards, four to a row, instead of large squares.

## 2026.11.2.67
- The phone home opens on your quick links: What's Near Me, Grower Lookup, Track My Path and Sampling. The season bar is gone
  and the top bar is shorter.

## 2026.11.2.66

- Linking a grower to a business now tells you if nothing was linked, instead of saying "Saved".

## 2026.11.2.65

- Adding a new owner: if something is missing, the form now stays open, tells you what, and keeps what you typed.

## 2026.11.2.64

- Behind-the-scenes test fix only. Nothing you see changes.

## 2026.11.2.63

- Housekeeping on the map: styles left over from the old map are removed. Nothing you see changes.

## 2026.11.2.62

- Small labels on What's Near Me and in the paddock panel are a little larger and easier to read.

## 2026.11.2.61

- Pages switch between the phone and desktop layouts at the same screen width everywhere, as the other PaddiSense apps do.

## 2026.11.2.60

- The desktop menu now shows who is signed in and whether they are an Admin or an Operator, above the version.

## 2026.11.2.59

- Screen readers now name every icon button (Close, Previous, Next, Move up …), and anything you can click can also be
  reached and pressed with the keyboard.

## 2026.11.2.58

- The map now opens in the new layout (the one that looks like Farm's map). The older classic map is retired; every
  tool is on the new map.

## 2026.11.2.57

- On the new map, each grower in the tree has a Tracks & pins row: tick it to see their tracks and pins on the map, and
  click one to edit it.

## 2026.11.2.56

- On the phone, Start tracking from Near Me or a grower's page, drop pins at the gate, shed or pump as you pass them, and
  Stop: the track is saved as a route to the last pin, ready for anyone in your region to Navigate.
- Pins are placed and moved on the map; the grower's Access page edits their names and notes.

## 2026.11.2.55

- Event types and sources read as words (for example "Crop stage", "MapRice"), not as stored codes.
- An empty value always shows as —.
- A farm name with an & in it shows correctly in the boundary review title.

## 2026.11.2.54

- Every map shows satellite imagery only; the Street option is gone.
- Picking a farm on the map now shows it in white, with the other farms grey.

## 2026.11.2.53

- Maintenance: shared library pin restored. Nothing changes on screen.

## 2026.11.2.52

- Maintenance: shared library update. Nothing changes on screen.

## 2026.11.2.51

- A selected paddock is now bright yellow on every map, as in Farm, so it no longer looks like a crop or an unsent change.
- Paddock names on the map are white with a dark edge everywhere, as in Farm, and read on satellite imagery.

## 2026.11.2.50

- Tapping a button twice no longer saves, imports or connects twice.

## 2026.11.2.49

- Paddock names on the map are never smaller than 11 px, so they can be read over the satellite picture.

## 2026.11.2.48

- Behind the scenes: one stylesheet per style. On the farm map, the page code at the bottom is now styled like the rest of GSM.

## 2026.11.2.47

- Every office page opens with the same heading style.

## 2026.11.2.46

- Buttons on the map look and behave like every other button in GSM, and are easier to tap.

## 2026.11.2.45

- If your sign-in has expired, a save now tells you so instead of looking saved; a button that cannot work says so.

## 2026.11.2.44

- Error and success messages look the same on every page, and screen readers now read them out.

## 2026.11.2.43

- Page names in the top bar and the browser tab now match, with no stray dashes (for example "Map" instead of "Map —").

## 2026.11.2.42

- The maps load their map software from the PaddiSense box itself, so a weak signal is less likely to leave a map page blank. The map's + / − and popup close buttons are bigger on a phone.

## 2026.11.2.41

- Some warning, error and status text on the map and its panels was hard to read; it is darker and clearer now.

## 2026.11.2.40

- On a tablet, the office map no longer squeezes the map into a thin strip when a side panel is open.

## 2026.11.2.39

- The grower map has one Layers button: Satellite or Street, and the paddock, crop, event and label layers, all in one place. Tap anywhere on a row to switch it.

## 2026.11.2.38

- Small buttons on the phone pages (close, arrows, GPS, chips) are bigger and easier to hit with a thumb.

## 2026.11.2.37

- Every map now shows the full credit for the map pictures.
- The last-mile route map also tells you when its pictures do not load.

## 2026.11.2.36

- When there is no signal and the map pictures do not load, the map now tells you, instead of just going grey. Your paddocks are still shown.

## 2026.11.2.35

- On a phone, tapping into a box to type no longer zooms the whole page in.

## 2026.11.2.34

- Pages keep their normal light colours on a phone set to dark mode.

## 2026.11.2.33

- The office paddock map shows paddock and farm names exactly as typed, and says plainly when it cannot load.

## 2026.11.2.32

- Messages that pop up at the bottom of the page all look the same now and are read out by screen readers.
- A message that something did not work is shown in red, so it cannot be mistaken for "saved".
- Near Me: recording an event no longer gets stuck after it has been saved.

## 2026.11.2.31

- Questions such as "Delete this paddock?" now open inside the page, so they work in the Home Assistant app too.
  Growers see no change on their own boxes.

## 2026.11.2.30

- A double tap on Save no longer saves twice, and a page left open too long now says to reload instead of showing a
  bare error. Growers see no change on their own boxes.

## 2026.11.2.29

- When something does not save or load, the message now says why in plain words instead of an error code. Growers
  see no change on their own boxes.

## 2026.11.2.28

- Staff pages no longer show internal reference numbers. Growers see no change.

## 2026.11.2.27

- Staff pages show dates and times in local time (AEST/AEDT) instead of UTC. Growers see no change.

## 2026.11.2.26

- Text on the Sampling, Near Me and home pages is easier to read: no more pale text on pale backgrounds.

## 2026.11.2.25

- The staff "Farm layout" map opens the phone map on a phone. Growers see no change.

## 2026.11.2.24

- On the grower map, the tab you are on is now clearly marked, and the tab labels are larger.

## 2026.11.2.23

- On the staff map, a sample point the server refuses is no longer shown as saved. Growers see no change.

## 2026.11.2.22

- Staff are asked to confirm before a clean-up, a delete or a retire on the Grower Services admin pages. Growers see no change.

## 2026.11.2.21

- Splitting a paddock on the staff map now saves every piece or none, so area can no longer go missing. Growers see no change.

## 2026.11.2.20

- Every email from Grower Services has an unsubscribe link that takes effect straight away.

## 2026.11.2.19

- Staff on a farm are asked, after a while, whether it is a grower visit, so visits get recorded. Growers see no change.

## 2026.11.2.18

- Staff can send growers emails and texts that respect each grower's opt-out. Growers who reply STOP or unsubscribe are not messaged again.

## 2026.11.2.17

- Staff see a farm's key facts (header, dog on farm, best time to visit and more) and recent visits from the paddock on their phone. Growers see no change.

## 2026.11.2.16

- Staff can keep a log of every call, visit and meeting with a grower, and see who has not been in touch lately. Growers see no change.

## 2026.11.2.15

- Staff get a "last mile" map on their phone that still works where there is no signal. Growers see no change.

## 2026.11.2.14

- Staff can record the way in to a farm by driving it with their phone; GSM suggests the turns that matter. Growers see no change.

## 2026.11.2.13

- Staff can draw the best way in to a farm on the map and send it to Google Maps with the right turns — growers see no change.

## 2026.11.2.12

- Staff can now record where to go on each grower's farm — the house, main shed, pump site — with driver notes and a gate code that is only shown on request, with every showing recorded.

## 2026.11.2.11

- Groundwork for saved access routes to growers' farms (pins, preferred ways in, gate codes kept for staff only). Nothing new on screen yet.

## 2026.11.2.10

- New: grower segments in the office CRM — pick growers by region, how they like to be contacted, whether they can be messaged, rice history and when they were last contacted; save the list and open it again any time.
- The paddock panel on the map is clearer: Info, then one row per type of event in the season.
- Each business record has a Consent & preference page: record whether they agreed to SMS and email, how, and their preferred way to be contacted. Every change is kept.

## 2026.11.2.9

- Clicking a paddock on the map now highlights its farm (orange, others grey), the same as picking it in the tree.

## 2026.11.2.8

- The new office map now has every tool from the current map, arranged like Farm's map: tabs choose the tools, the details sit on the right, paddocks, bays and crop zones look as they do in Farm.
- Clicking an owner highlights all of their farms (both maps).
- The map's layer list is back, so event, crop-zone, sample and NDVI layers can be switched on again.

## 2026.11.2.7

- New office map: clicking an owner highlights all of their farms and lists them.

## 2026.11.2.6

- The office map has a "New map (Farm layout)" button on its top bar to open the new layout.
- The street map background loads again.
- Home page: quick links first; the Admin connection figures and Sibling Licences moved to the Admin settings.

## 2026.11.2.5

- A new office map layout that works like Farm's map (being tried beside the current map): paddocks, bays and crop zones drawn as Farm draws them, a tree of owners, farms and paddocks, and details on the right.

## 2026.11.2.4

- Farm plan on the office map: draw land cover, development zones, slope, trees and infrastructure (channels, pumps, fences, sheds, houses and more) for a farm, with the details for each.

## 2026.11.2.3

- The office map can show growers' events as the bay, paddock or area they were recorded on, as it was on the day. Turn each event type on in the layer panel and pick a season or recent period.

## 2026.11.2.2

- What's Near Me on the phone: paddock outlines, labels and details are now easy to read on the satellite map.
- Tapping a paddock or a farm shows everything GSM holds: the paddock record, the farm, its owners, and its people (owners,
  managers, agronomists and other contacts), one card each. Swipe through them; phone numbers and emails can be tapped.
- The phone home page shows the quick links first, above the day's numbers.

## 2026.11.2.1

- Behind the scenes only: page titles in GSM's admin screens. Nothing a grower sees changes.

## 2026.11.2

- Security update: the link from the PaddiSense Admin console now accepts only its newer, stronger signature. Nothing you use changes.

## 2026.11.1

- Security update: two supporting packages updated past published security advisories. Nothing you use changes.

## 2026.10.81.15

- Signing in to, or out of, the GSM map now takes you straight to the next page, instead of a blank one.

## 2026.10.81.14

- Behind the scenes: the shared phone recorder keeps every detail when a pending machine event is confirmed (used by Farm; no change to GSM screens).

## 2026.10.81.13

- Behind the scenes: the shared phone recorder now marks each save, so pressing Save again after a lost connection cannot record the same event twice.

## 2026.10.81.12

- Editing an event keeps the unit it was recorded in (a rate entered in mL/ha no longer turns into L/ha).
- The event-type buttons in a narrow side panel no longer break words in half.

## 2026.10.81.11

- Behind the scenes: each new GSM build now picks up the latest security fixes for the system it runs on, instead of reusing an older copy.

## 2026.10.81.10

- When you merge, split or retire paddocks in Farm, GSM now follows the change. A SunRice record only changes after staff have looked at it.

## 2026.10.81.9

- Behind the scenes: GSM now remembers which of your farm's paddocks each of its paddocks is, by a permanent id, so a renumbered paddock can't be confused with another.

## 2026.10.81.8

- Behind the scenes: code tidy-up. Nothing changes on GSM's screens.

## 2026.10.81.7

- Records sent from a grower's box now always land on the right paddock in GSM, even when two paddocks share the same number.

## 2026.10.81.6

- Behind the scenes: the shared event-recording screen is up to date with the other add-ons. Nothing changes on GSM's screens.

## 2026.10.81.5

- Staff screens: a business's or farm's details are now split into separate pages (Identity, People, Farms, …) instead of tabs.

## 2026.10.81.4

- Behind the scenes: the shared event-recording screen is up to date with the other add-ons. Nothing changes on GSM's screens.

## 2026.10.81.3

- On a phone, the Events screen now lets you pick a business, then a farm, then a paddock — it only offers ones that have events — and the list is grouped by business and farm.

## 2026.10.81.2

- Behind the scenes: the shared event-recording screen is up to date with the other add-ons. Nothing changes on GSM's screens.

## 2026.10.81.1

- Behind the scenes: GSM now takes its look-and-feel from the shared PaddiSense package, so it can never drift from the other add-ons. The side menu is easier to read.

## 2026.10.81

- Security updates to two building blocks GSM uses (certificates and image handling). Nothing changes on screen.

## 2026.10.80

- On a phone, opening a grower's farm on the map no longer gets stuck on "Loading map data".
- The phone grower pages are for looking and recording: adding farms stays on the computer, and each farm has a Record an event button.
- Opening a farm on the map no longer asks for your location; tap the GPS button when you want it.

## 2026.10.79

- On a phone, GSM now opens on the same dashboard as the computer: today's events, rice area, businesses and farms, your field
  shortcuts, and the Real Time Rice numbers.

## 2026.10.78

- The map opens showing every region, so nothing is hidden until you narrow it down.
- When you pick a farm in the list, it turns orange and the farms around it go grey, so you can see its edges.
- Paddock and farm names on the map are easier to read, and you can make them smaller or bigger.
- The map loads faster and no longer jumps twice when you change region.

## 2026.10.77

- A grower who opens the map without signing in is sent to the grower portal's sign-in page (it showed a "not found" page).
- On a phone, the menu button no longer sits on top of the Home button.
- The Hey Farmer lists (event options, products, varieties, applicators) are easy to use on a phone: one card per item, big buttons,
  and the move-up / move-down arrows are visible.

## 2026.10.76

- Behind the scenes: shared paddock-matching code kept identical with Farm. Nothing changes in GSM.

## 2026.10.75

- **Lists:** severity and effectiveness match Farm's wording, and staff can keep a list of applicators.

## 2026.10.74

- **Recording:** staff forms use GSM's own lists, and events from Farm show their proper names.

## 2026.10.73

- **Self-test:** the database-password check now gives the correct steps to fix it.

## 2026.10.72

- **Look and feel:** every GSM page uses the current PaddiSense theme again; error messages show in red.

## 2026.10.71

- **Self-test page:** sections open and close again, and the page uses the current PaddiSense look.

## 2026.10.70

- **Security:** request limits can no longer be dodged by faking an address, and the console stays locked if the database briefly fails.

## 2026.10.69

**Security fix:** requests relayed through Home Assistant now carry only the information GSM needs, closing a way to reach an admin-only health page.

## 2026.10.68

**Database password check:** Self-test now warns when the database superuser password is still a well-known default, and says how to change it.

## 2026.10.67

**Security updates:** the add-on now picks up the latest operating-system security fixes when it is built.

## 2026.10.66

**Admin-only actions:** deleting a person, resetting a grower's two-factor sign-in, switching a grower's portal account off or on, linking a grower's box to a business, and committing or undoing a SAP import now need an admin. Other users no longer see those buttons. Everything else they did before — businesses, farms, paddocks, people, owners, events — works as it did.

## 2026.10.65

**Regions:** a user limited to some regions can now only change things in those regions on the map — deleting an event, adding a business, starting a sample campaign — and only sees those regions' sample campaigns.

## 2026.10.64

**Tighter doors:** importing an RTR spreadsheet now needs an admin sign-in, the same as the other bulk imports. A user limited to one region can no longer change a sample point the system cannot place in a region.

## 2026.10.63

**Staying signed in:** a brief network hiccup on the server could send you to the login page when opening GSM from Home Assistant. GSM now rides through it.

## 2026.10.62

**A security hardening behind the scenes** — the link between your farm and PaddiSense services now refuses a class of malformed web addresses outright.

## 2026.10.61

**Reliability:** an unusual web request can no longer make GSM pause while it writes its log.

## 2026.10.60

**Record form:** crop names and weather readings are always shown as plain text.

## 2026.10.59

**Buttons and fields on your phone follow the new PaddiSense look** — larger, easier to tap.

## 2026.10.58

**Applying a grower's paddock no longer retires its neighbours.** A neighbouring paddock that only overlaps the new shape at the edge is now left as it is. Only a paddock the new shape actually replaces is retired, and it stays in history.

## 2026.10.57

**Security update underneath.** The system software this add-on is built on is refreshed with current security fixes. Nothing changes on screen.

## 2026.10.56

**Recording an event on the map is tidier.** A fertiliser no longer asks for water rate, products are picked from the product list, and the boxes sit several to a row.

## 2026.10.55

**Opens reliably from Home Assistant.** A brief network hiccup on the box could stop this add-on opening from the Home Assistant
sidebar for up to five minutes. It now recovers within seconds.

## 2026.10.54

- Security: tightened which licence signing keys GSM will trust.

## 2026.10.53

- Stopped a false "Self-test run had failures" alert that repeated every 6 hours once paddocks had been redrawn in Farm.

## 2026.10.52

- Removed leftover references to SugarSense, which is no longer part of PaddiSense.

## 2026.10.51

- Security: one shared check now decides whether a grower may see a farm or paddock, with tests proving one grower can't see another's.

## 2026.10.50

- Security: an old, unused data address that answered without a login has been removed.

## 2026.10.49

- On a phone, GSM's home screen has the same top bar as every other page. Its MAIN button goes straight back to the PaddiSense
  start page, with no reload. Other pages say Home when they go back to the home screen and Back when they go up one level.

## 2026.10.48

- What's Near Me no longer flashes "Loading": it opens where you last were, shows your saved paddocks straight away and
  refreshes quietly.
- A blue dot shows where you are and follows you; "find my location" centres on it. If the phone cannot give a
  location, the map says why.

## 2026.10.47

- Record Event on the phone is now the same step-by-step wizard Farm uses: what happened, when, details, notes, review.
- The event form on the office map fits a phone screen.

## 2026.10.46

- Phones and tablets: a field hub (Near Me, Record Event, Events, Growers, Sampling) showing the current season.
- Record Event on the phone uses the same form as the office map, with photos from the camera.
- No signal? Records and sample results are kept on the phone and sent automatically when the signal returns; a badge
  shows how many are waiting. Near Me shows your region's paddock outlines without signal.
- Events on the phone open on the current season, with Mine and Machine filters. Growers can be searched, called or
  emailed with one tap, and opened on the map.

## 2026.10.45

- Seasons can be hidden from the map tree (Admin → Seasons, "Hide in tree"); their events stay.
- The home page is three rows of same-size square tiles: today's events and stats, quick links, then Real Time Rice.

## 2026.10.44

- Seasons now keep themselves current: each crop year runs 1 May – 30 April (CY27 = 1 May 2026 – 30 April 2027), the same as Farm, and this year's events show in the map tree.

## 2026.10.43

- No change to what growers see.

## 2026.10.42

- No change to what growers see (shared form update).

## 2026.10.41

- Security hardening between Admin and GSM (no change to what growers see).

## 2026.10.40

- Staff access hardening (no change to what growers see).

## 2026.10.39

- Bigger buttons on touch screens; a very large upload can no longer slow GSM down for everyone.

## 2026.10.38

- Security hardening for event photos and event uploads.

## 2026.10.37

- Security hardening: GSM's internal performance figures no longer record identifiers.

## 2026.10.36

- Security: another grower can no longer take over your box's connection to GSM.

## 2026.10.35

- Your records only ever go onto farms your box is allowed to sync.

## 2026.10.34

- Merging paddocks on the GSM map keeps the merged-away paddocks' records in history instead of deleting them.

## 2026.10.33

- Your farm records now only ever go onto your own paddocks; a record whose paddock could not be found stays unassigned rather than landing on a neighbour's.

## 2026.10.32

- The product list now also learns products named in older recorded events (a start-up step that had been failing silently).

## 2026.10.31

Behind-the-scenes only: the fleet's automatic page check can now read GSM's health and performance figures. No grower, business or contact data is reachable that way, and nothing on screen changes.

## 2026.10.30

- Recording an event: a list with only one choice now starts with it selected.

## 2026.10.29

- The paddock panel on the staff map is now shared with Farm, so both maps show it the same way.

## 2026.10.28

- Health check: the public status reply now carries only what the fleet reads.

## 2026.10.27

- Paddocks: two names on the same ground are now one paddock (e.g. "K12" and "Keoghs 12"); a boundary file is matched to paddocks by where they are, never by what the file calls them.

## 2026.10.26

- Map: Record event opens a full form in the left panel — every event type with its own fields (products and rates, crop and variety, stage …), on a paddock, a bay or a crop zone; click more on the map to add them. Photos can still be attached.

## 2026.10.25

- Products: every product named in a recorded event joins the product list once, however it was spelled; each spelling is kept. The products page shows the APVMA number and withholding period, and can merge two entries that are the same product.

## 2026.10.24

- MapRice import: a paddock retired after a Farm merge stays retired — a re-import no longer redraws it.

## 2026.10.23

- Events: every page now records the full detail of an event (products, rates, stage) — not just the grower's own sync. The portal's crop-stage and irrigation buttons save again.
- A fertiliser mix keeps every product, and a crop-stage event keeps its stage.

## 2026.10.22

- Map tree: opening a farm uses the whole panel, with a breadcrumb to step back.

## 2026.10.21

- Health check: two false alarms on the self-test page are gone (housekeeping checked while it was still running; a paddock merge now keeps the old paddock in history, as intended).

## 2026.10.20

- Map: bays now show as a white dashed outline, easy to tell apart from the paddock's colour.

## 2026.10.19

- Map tree: a farm opened under the current season lists its paddocks again; the search boxes and filters stay on screen while the tree scrolls.

## 2026.10.18

- Map: clicking a paddock opens the tree on the left to that paddock's farm.

## 2026.10.17

- A paddock re-sent from Farm with a new name or for a different GSM record is always reviewed again.

## 2026.10.16

- Accepting a grower's push can no longer remove one of their other paddocks that it overlaps.

## 2026.10.15

- One set of bays per paddock: when your farm's own bays reach GSM, they replace the MapRice bays on the same ground (MapRice's ids are kept with yours).

## 2026.10.14

- GSM recognises your paddock by where it is, not what it is called: the same ground under a new name updates the paddock (and its name).

## 2026.10.13

- Sending one paddock to GSM no longer clears the other paddocks waiting for GSM review.
- Paddocks GSM replaces now stay in its history instead of being deleted.

## 2026.10.12

- When a grower merges paddocks in Farm and sends the result, GSM's farm review now lists the GSM paddocks the merge replaces.
  Accepting it updates the merged paddock and retires the old ones; they stay in the season history.

## 2026.10.11

- Boundary review: the normal paddock colours are switched off while you review a farm, so the review colours (clash, new, changed, missing) stand out. They come back when you close the review.

## 2026.10.10

- Boundary review: clicking a paddock clash now shows both paddocks on the map — red is the one that would be retired, green the one that stays — and the button says exactly what it retires.
- Business page: ticking "Holds unmatched farms" now saves, or tells you why it can't (a business with a SAP number can't hold them).

## 2026.10.9

- Choosing "All regions" on the map now zooms to Australia. South America and Other paddocks are still shown, they just no longer pull the view out to the whole world.

## 2026.10.8

- Self-test page: shows which time zone the database is using, so date problems are visible without a terminal.

## 2026.10.7

- Internal test fix; no change you will see.

## 2026.10.6

- Security update to a networking library; no change you will see.

## 2026.10.5

- Internal: the security-alert intake now protects itself against a flood from a single box. No visible change.

## 2026.10.4

- Internal: security alerts from PaddiSense Farm are now received and recorded for the PaddiSense operator. No visible change.

## 2026.10.3

- Internal hardening; no change you will see.

## 2026.10.2

- The Water page loads its charts and history again.

## 2026.10.1

- Fixed: dates GSM works out on the server ("today", the day a record was closed) now follow your local calendar. Before 10 am they could land on the previous day.

## 2026.9.78

- Internal: GSM checks its own status report against the shared format before PaddiSense Admin reads it. No visible change.

## 2026.9.77

- Internal: a failing self-test about business SAP numbers now names the business and links straight to it.

## 2026.9.76

- Knowledge Bank updates reach PaddiSense boxes when the box checks for them (the push notification never worked and is removed).
- Self-test alert emails now name the failing test and how old the result is; running the self-test from the admin page clears the alert once it passes.

## 2026.9.75

- Internal: updated a core library so GSM and PaddiSense Farm check boundaries with the same version. No visible change.

## 2026.9.74

- Boundary sync with PaddiSense Farm is checked against one shared, typed format on both sides; a malformed boundary is refused and named instead of half-read.
- A grower box can only update bays on its own farms, and the farm review only offers a grower's pushes on farms that grower syncs.
- Re-adding a farm owner on the same day you removed them no longer errors.
- The CRM paddock map colours each business again.

## 2026.9.73

- Internal: a security check on the Sibling Addons page's GSM connection box now sees its admin check. No visible change.

## 2026.9.72

- A boundary export downloaded early in the morning is now named for today's date, not yesterday's.

## 2026.9.71

**Paddocks stay matched between PaddiSense Farm and GSM.** When Farm sends a paddock GSM already knows, GSM now updates that same paddock and uses the grower's name for it, instead of creating a second copy; only a paddock whose shape has changed waits for staff review. When GSM merges or removes a paddock, Farm is told where it went. Bays that MapRice recorded as separate paddocks can be tidied into bays of their paddock by staff. On the Sibling Addons page, PaddiSense Farm's card now has a place to paste its GSM connection code. GSM now keeps every change to a paddock, and each season in the map explorer shows the paddocks as they were at the end of that season, so retired paddocks no longer appear in the current season.

## 2026.9.70

**Bays are now stored with their shape and shown under their paddock.** In the map explorer, tick Bays under a paddock to draw its bays on the map above it. Bays drawn in PaddiSense Farm now reach GSM exactly as drawn, and every change to a bay is kept in its history.

## 2026.9.69

**The map explorer now starts with the season.** Under each business, pick a season to see its farms and paddocks and that season's events, grouped by type. The tree is larger and easier to read, with bigger arrows, and a checkbox on each season colours the paddocks by crop.

## 2026.9.68

**Applying a grower's paddock from boundary review now only ever changes that grower's own paddocks.** Before, Apply and Sync all could rename or remove an overlapping paddock belonging to someone else. Sync all now also leaves any paddock that overlaps more than one of the grower's paddocks for you to check and apply by hand. Housekeeping gains a check for a farm that lists the same owner twice; it shows each case and changes nothing until you choose Merge.

## 2026.9.67

**Folded sections inside an open card keep their border** — no more cards with a missing bottom edge.

## 2026.9.66

**GSM now pairs with Admin by itself after a Home Assistant restart** — it waits for Home Assistant Cloud to connect instead of giving up.

## 2026.9.65

**Admin can now see which of GSM's self-checks is failing**, not just how many, and GSM starts faster after an update.

## 2026.9.64

**Farm can file paddocks from GSM again.** GSM now installs the map extension Farm's database needs, so accepting a GSM paddock on Farm's paddock-match page works, and Farm's bays and map-feature tables are created at its next restart.

## 2026.9.63

**Farms that share a number no longer carry each other's paddocks.** Housekeeping removes leftover copies of paddocks
that belong to another farm, and a MapRice import now moves any paddock sitting on the wrong farm to the one SunRice's
export names. The import preview shows how many will move before you confirm.

## 2026.9.62

**The map's tree now shows which record is which.** Businesses show their SAP number and farms their Farm Ref, so two
farms that share a number are no longer identical in the list. Housekeeping lists any farm record holding paddocks
from farms far apart, so they can be sorted.

## 2026.9.61

**A person's farms now come from their businesses.** Assign someone to a business and every farm it holds shows on their
page; if SAP moves a farm to another business, it leaves their list by itself. This is for staff viewing only — it does
not change what anyone can see in the grower portal.

## 2026.9.60

**Picking a paddock in the map's tree now shows which one.** It is highlighted on the map and its details open. The map
also does less work while you zoom: the Crops layer no longer downloads everything a second time, and labels draw only
for what is on screen.

## 2026.9.59

**One awkward farm no longer stops a SAP import.** A farm whose shares don't add up now imports anyway, each owner with
the share SAP lists, and is named so you can check it. A farm SAP describes two different ways is skipped and named; the
rest of the file goes in. The preview also lists every row that needs a look, not just the first 200.

## 2026.9.58

**No visible change.** A self-test row that had been wrongly red since 2026.9.55 now reads green; it carries everything in 2026.9.57.

## 2026.9.57

**SAP imports that span seasons now read the newest season.** When the SAP file lists a farm for several crop years,
the latest year decides who owns it and in what shares; older years show as "superseded" in the preview and change
nothing. **Farms MapRice knows but SAP does not yet** can now be held under a business you declare in the CRM
(Owners → the business → "holds MapRice farms with no SAP row yet"), and the MapRice preview lists every farm it keeps
out, with the reason. **Connecting to Admin is only the code now:** the four old single fields are gone from the
Configuration page; paste the connection code from this box's card in Admin and nothing else.

## 2026.9.56

**Connecting to Admin is one paste.** The connection code Admin gives you now carries everything, including the Admin
API key and this server's id, and this server tells Admin how to reach it back. Nothing is typed on either end but the
code. After updating, restart Home Assistant once on this box so the updated proxy loads.

## 2026.9.55

**Farm lists in Admin say more.** Each farm now shows its region, how many paddocks it holds, and whether the business is the senior owner or a co-owner.

## 2026.9.54

**No visible change.** A build-check fix so this version can ship; it carries everything in 2026.9.53.

## 2026.9.53

**Finding a business is easier.** The business search in Admin now matches any word of the name in any order, and a SAP business number or part of one.

## 2026.9.52

**The restore proof works.** It restores the newest backup into a scratch database with the rights that needs, and when something does fail it reports the real cause.

## 2026.9.51

**The rebuild page opens straight away.** It used to take a minute to gather its figures, longer than the Home Assistant panel waits, so the button appeared to do nothing.

## 2026.9.50

**Every paddock lands on a farm with an owner.** A farm shared by several growers in the SAP file is now one farm with each grower as an owner and the SAP-named senior in charge, instead of a string of ownership changes. A paddock whose farm is not yet in SAP is kept under a declared SunRice holding entry, with its farm reference and boundaries, and moves to its grower the moment a later SAP file names it. Re-importing the same paddock file no longer reports every paddock as removed.

## 2026.9.49

**Cleaner farm data, truer maps.** Businesses and farms now come only from SAP; the paddock map export supplies boundaries only and can no longer invent a business or a farm. Paddock outlines are served at the detail your zoom can show, so shapes no longer look distorted when you zoom in, and multi-part paddocks draw whole on the phone map.

## 2026.9.48

**Admin link diagnostics.** The Home Assistant proxy now lets Admin's link check through; restart Home Assistant once on the GSM box after this update.

## 2026.9.47

**Admin link diagnostics, both sides.** Admin can now ask GSM for its own view of the link (version, clock, key fingerprint, recent refusals).

## 2026.9.46

**Admin link diagnostics.** When Admin's call to GSM is refused, GSM now records why and shows it on its dashboard, so an operator can fix the cause instead of guessing.

## 2026.9.45

**One paddock, one record.** GSM no longer creates a second copy of a paddock that already exists on the same farm under the same name on the same ground, whichever way it arrives (Field-Ops import, a file, the map, or a push from your box). Where two different paddocks on a farm share a name, your box is told, so it links by identity and never by name.

## 2026.9.44

**Housekeeping.** Fixes from the first run: every duplicated farm reference is now listed for a ruling, and the check no longer reports a failure it cannot act on.

## 2026.9.43

**Housekeeping.** GSM now runs its own clean-ups at start-up and daily, records every run, and shows them on a Housekeeping page where anything that needs a human decision is ruled with a button. Carries everything in 2026.9.42.

## 2026.9.42

**Farm reference repair.** The repair can now merge a farm that appears under two SAP numbers of the same grower, keeping both as owners. Carries everything in 2026.9.41.

## 2026.9.41

**Farm references with leading zeros.** A farm entered as `34319` and the same farm imported as `0034319` were two farms — one owned by you with no paddocks, one parked with all the boundaries. References are now always stored as 7 digits, a repair merges the existing twins, and the start-up check reports any that remain. **Sync ledger.** The paddock sync ledger on the business page now names every farm and paddock that was sent, when (local time), in which direction, and which farms of the business have no boundaries to send — and says plainly when two paddocks with the same name were both sent.

## 2026.9.40

**Self-check fix.** The new start-up check that a box's two business records agree no longer flags a box whose licence has simply been revoked. Carries everything from 2026.9.39.

## 2026.9.39

**Farm and paddock sync is now one set of rules for a grower with more than one business.** Which business a box belongs to is answered the same way whether the box is pulling boundaries or pushing them, and a box that is bound to two businesses is stopped with a message rather than guessed. The farms a box may sync are the farms its owner actively owns — a farm you co-own now syncs — and a licence with no farm list means that one business only. A pushed farm is matched by its id, and by name only when the name is unambiguous; a paddock name that appears on several farms is no longer matched to one at random. Every push is now recorded on the business page beside the pull record, so "which paddocks did the box send, and which were not placed" has an answer. Carries everything from 2026.9.38.

## 2026.9.38

**Farm records now use SunRice's own field names on every screen.** Wherever you add or edit a farm — the CRM, the map's edit panel, the boundary import — the fields are Farm Number, Farm Ref (7 digits, the farm's identity) and Farm Vendor (6 digits), and each is checked before it is saved. Previously two of these fields were labelled the wrong way round and could silently overwrite a farm's identity. A business without a SAP number must now be declared as such when it is created; a paddock edit or an import can no longer create a business by mistake.

## 2026.9.37

**Start-up no longer fails when two farm records share a Farm Ref.** A database holding duplicate farm records (left by an old import) stopped the app from starting at all. It now starts, the self-check shows how many duplicates there are, and a repair tool merges them. Carries everything from 2026.9.36.

## 2026.9.36

**Build fix only.** A test could not run on the build server; no change to the app. Carries everything from 2026.9.33 to 2026.9.35.

## 2026.9.35

**Startup self-check updated** for the renamed farm fields. No visible change.

## 2026.9.34

**Internal naming tidy-up.** The farm lists sent to Admin now name the owner's SAP number unambiguously. No visible change.

## 2026.9.33

**Farm records now use SunRice's own terms.** Each farm is identified by its Farm Ref (the number that never changes), shows its short Farm Number and Farm Vendor, and if a farm changes hands the previous owner is kept in its history instead of being overwritten. The SAP import shows any change of owner before you commit it.

## 2026.9.32
**Every farm in a business now syncs.** A business whose name was spelt two ways in the source could end up split in two, with some farms left out of the sync. Farms are now matched on the business number, and the affected farms are moved back where they belong.

## 2026.9.31

- Product rows on the tablet event screen now wrap onto a second line instead of squashing when the window is narrow.

## 2026.9.30

- Security update to a networking library used by the server. No change to how anything works.

## 2026.9.29

- Every action that changes data is now recorded in the audit log, including Real Time Rice imports and bug reports, which were previously missed. Primary (blue) buttons have white text again after the shared theme update.

## 2026.9.28

- Internal code-quality milestone: every function in the server now carries type annotations, and the checker enforces it. No visible change.

## 2026.9.27

- Internal code-quality work across the server. No visible change.

## 2026.9.26

- Internal code-quality work on the admin pages and database helpers. No visible change.

## 2026.9.25

- Internal code-quality work across the server modules. No visible change.

## 2026.9.24

- Internal code-quality work on the admin, portal, map and analysis modules. No visible change.

## 2026.9.23

- Internal code-quality work on the self-test module. No visible change.

## 2026.9.22

- **Shared button styles.** Buttons across the app now come from one shared definition. No visible change on its own.

## 2026.9.21

- **Theme dial.** The shared theme now derives every colour from fourteen base values, so a change to the greys, the text inks or what blue, green, red, pink and amber mean flows through every page. No visible change on its own.

## 2026.9.20

- **Map layers, charts and pop-ups now follow the shared theme too.** Paddock outlines, event markers, crop and campaign colours, and the water and RTR charts take their colours from the one theme file at display time.

## 2026.9.19

- **Theme refinements:** delete and danger buttons are red with white text again, map labels are readable over imagery, and pop-up messages use dark text on their grey background. All colours still come from the one shared theme.

## 2026.9.18

- **Every page colour now follows the shared theme.** Sign-in hints, status pills, event dots and banners, and the import page's cancel button all take their colours from the one theme file, so a theme change reaches all of them.

## 2026.9.17

- **New PaddiSense palette: light grey pages, black text, blue highlights.** Every page follows it, and every surface/text pairing is now checked for readability automatically. Selected tabs and buttons show as white with a blue edge; buttons are grey; warnings and errors keep their colours as text and borders.

## 2026.9.16

- **Readability fixes across the map, hub, events and near-me pages.** Page text on the dark background is now white everywhere it should be, and every card states its own text colour, so nothing renders white-on-white or dark-on-dark after a theme change.

## 2026.9.15

- **Map page (GIS) colours now follow the shared PaddiSense theme.** Toolbars, menus, banners and buttons on the map page take their colours from one place, so a theme change reaches them. No behaviour changes.

## 2026.9.14

- **Security: the map's "Print" export now requires you to be signed in to the map.** Previously the PDF generator could be called without a session. Nothing else changes for users.

## 2026.9.13

- **Fixed: the "Link grower" row on a business page now fits a narrow browser window.** Its two drop-downs and the Link button flow onto a second line instead of being squeezed together when the window is not full width.

## 2026.9.12

- **Scheduled jobs now run on the box's local time.** The nightly backup, security scan and data cleanup are timed by the box's local clock instead of UTC, so they fire at the intended local hour year-round — previously they drifted an hour over daylight saving, and the "3 am" cleanup actually ran at 1 pm. Backups are also named for the local date.

## 2026.9.11

- **Fixed: map paddock and campaign actions no longer look successful when they fail.** Creating a sampling campaign, saving a new paddock, or deleting a paddock now shows an error if the server rejects it, instead of silently appearing to have worked.

## 2026.9.10

- **Fixed: forms no longer default to yesterday's date first thing in the morning.** Creating a map event, marking a sample collected, or logging a paddock event before about 10 am pre-filled the previous day's date. The default now follows the box's local calendar.

## 2026.9.9

- **Housekeeping, no visible change.** When the add-on stops or restarts, its background jobs (nightly backup, security scan, status reports) now finish cleanly before the database connection closes.

## 2026.9.8

- **Housekeeping, no visible change.** On development boxes the add-on now registers its update sources with the read-only access key only, never the full-access one, so rotating the full-access key can't break add-on updates.

## 2026.9.7

- **Housekeeping, no visible change.** Tidier error message when a webhook URL is rejected, and a documented list of the credentials this add-on holds so staff know what needs rotating.

## 2026.9.6

- **Paddock sync ledger on each business.** CRM → a business → Growers now lists that grower box's recent boundary syncs: how many paddocks were sent, which were held back and why (no boundary drawn, farm not on the licence, farm belongs to another business), and which paddocks arrived or disappeared since the previous sync.

## 2026.9.5

- **New Audit log screen (admins).** Admin → Audit log shows every request GSM received — who sent it, what it was, and whether it was accepted or refused, with the reason for a refusal. Filter by sender, path, status or date. Useful for checking whether a grower's sync arrived.

## 2026.9.4

- **Map: adding a farm now needs its business.** If a farm is created on the map without choosing the business it belongs to, you now get a clear "missing field" message instead of an error. Farms are still normally created in CRM.
- Behind the scenes: log masking now also hides longer secret names, and the build is checked against the same tool versions the release uses.

## 2026.9.3
- **Regional permits now apply to every map action.** Staff whose login is limited to particular
  regions could previously open, edit, accept or reject some records outside those regions by
  addressing them directly. Every map endpoint now checks the region first; out-of-region
  requests are refused. Staff with unrestricted access are unaffected.

## 2026.9.2
- **Event photos are now kept somewhere an uninstall cannot delete.** Photos attached to events
  were stored inside the add-on's private data area, which is wiped if the add-on is ever
  removed and is not part of any backup. They now live in the Home Assistant config area, which
  survives reinstalls and is included in Home Assistant backups. Any photos already uploaded are
  moved across automatically the first time the add-on starts, and the built-in self-test now
  checks every photo is still where its record says it is.

## 2026.8.110
- **Fixed a health check that had been reporting a false failure.** The add-on's built-in
  self-test checks that every knowledge-base pack still has its file on disk. That check had a
  fault and could never run, so the self-test showed one failure on every start-up regardless of
  whether anything was actually wrong. The check now works, and if a pack ever does go missing it
  names which one.

## 2026.8.109
- Internal improvements — no user-visible changes.

## 2026.8.108
- Internal improvements — no user-visible changes.

## 2026.8.107

**A maintenance script bundled with the add-on no longer falls back to a well-known default
database password. No action needed.**
`pii-sweep.sh` is a diagnostic script that ships inside the add-on and is run by hand. If no
database password was configured, it used to quietly fall back to the factory default — a value
that is public knowledge — and connect with full administrator rights. It now stops with a clear
message naming the missing setting instead of connecting at all. Normal day-to-day use of GSM is
unaffected; this hardens a maintenance tool, not the running service.

## 2026.8.106

**Sending paddock boundaries to GSM now works from every connected box. No action needed.**
Boxes could receive boundaries from GSM but not send their own back — the attempt was
refused with a permissions error that looked like a connection problem. Sending was
governed by a per-licence setting that was fixed to "receive only" when the licence was
issued and could not be changed. That setting has been retired: any connected box may now
both send and receive. Re-connecting or re-issuing a licence is not required.

## 2026.8.93

**Licence Remove and Paste on the Deploy page work again. No action needed.**
Removing or pasting an add-on licence from GSM's Deploy page had started returning
"Forbidden" against up-to-date add-ons — a side effect of this month's security
hardening that removed network-position trust. The Deploy page now authenticates
those actions properly, so both buttons work as before.

## 2026.8.92

**The business list now shows every business. No action needed.**
Admin's grower pages were cutting the business picker off partway through the
alphabet once the South American dataset arrived — the list stopped around the
letter S. The server now returns the full list (all 566 and room to grow).
Also quietened a false "provisioning" alert that could email repeatedly on
boxes where PaddiSense Core manages the database roles — those boxes were
healthy; the alert now recognises that setup and stays silent.

## 2026.8.91

**Map labels that follow your search. No action needed.**
Three new switches at the top of the map's Explorer tree — Farm, Paddock and
Area (ha) — put names and sizes right on the map. They follow whatever you've
narrowed to: search down to a single farm and only that farm shows its
labels, instead of the whole map lighting up.

## 2026.8.90

**Boundary export page rebuilt. No action needed.**
The boundary export picker now matches the rest of the app (side navigation
included) and is much faster to use: a one-click **Select all**, ticking a
business ticks all its farms, a running "farms · paddocks selected" count, a
search box to filter big lists, and each farm row shows its farm number,
region, paddock count and hectares. Exactly the farms you tick are what
downloads. Every page also now spots when the addon has updated underneath an
open tab and offers a reload.

## 2026.8.89

**Map tree zoom at every level. No action needed.**
Clicking a business or a farm in the map tree now zooms straight to its
land, the same way clicking a paddock always has.

## 2026.8.88

**Imported boundaries protected from MapRice refreshes. No action needed.**
Boundaries loaded through the import wizard are now explicitly protected, so a
MapRice re-import can never overwrite them. Also silences the repeated
self-test alert email this gap was triggering.

## 2026.8.87

**Import safety fix + tidier map. Recommended update.**

- When a boundary file contained several farms with same-named paddocks
  (like "1" or "3"), one farm's boundaries could overwrite another's during
  a single import. Boundary matching now stays inside each paddock's own
  farm, so this can no longer happen.
- The map's browse tree now lists only farms that actually have mapped
  boundaries — farms that exist only as records (no geometry yet) no longer
  flood the tree. They remain visible in the CRM pages as before.

## 2026.8.86

**Boundary import: farm number decides where boundaries go. No action needed.**
When an imported boundary file names a farm number that GSM already knows,
the boundaries now attach to that farm and its real owner — even if the
file's owner column says something else (common in bulk exports where
everything is labelled with a head-office owner). The preview shows when
this happened, and anything ambiguous still asks instead of guessing.

## 2026.8.85

**Boundary import pages get the standard GSM look. No action needed.**
The boundary import wizard now uses the normal GSM navigation and layout
(the pages previously rendered bare, with overlapping text on some screens).
The match step shows only the fields for the mode you've chosen, and the
dry-run preview lists every value that will be imported for each paddock.

## 2026.8.84

**Boundary imports now read the file's own business & farm columns — and the SAP
Excel import keeps every column. No action needed.**

- When a boundary file (Shapefile/KML/GeoJSON) carries business and farm details,
  the import wizard now maps those columns (auto-detected, adjustable) and files
  each paddock under its OWN business and farm — matching by farm number, the same
  key the SAP spreadsheet uses, so spreadsheet-then-boundaries imports link up.
  Unknown businesses/farms are created; nothing is ever guessed between
  same-named entries; everything is previewed before commit as before.
- The SAP Excel import previously discarded the Farm Vendor column after preview
  and had no home for Farm Reg — both are now saved with the farm.
- Behind the scenes: fresh installs now set up the second (least-privilege)
  database role automatically.

## 2026.8.83

**File imports fixed — uploading boundaries and SAP spreadsheets works again. No action needed.**

- The boundary import (Shapefile/KML/GeoJSON) and the SAP Excel import both rejected every
  file chosen in the browser with "choose a file" even though you had chosen one. Uploads now
  go through and stage for preview as designed. (Exports were unaffected.)
- On some tablets and the Home Assistant app, the file picker refused to let you select a
  file at all; the pickers now accept the proper file types everywhere.
- Behind the scenes: automated tests now exercise the real upload path end-to-end so this
  class of fault can't ship silently again, and internal housekeeping (shared library and
  theme re-sync) rode along.

## 2026.8.81

**Sign-in page tidied, and password reset now emails you — plus a batch of behind-the-scenes fixes. No action needed for most sites.**

- The GSM sign-in page had misaligned username and password boxes; they now line up cleanly (and the same fix carries across the reset and change-password pages).
- "Forgot password?" now sends the reset code by email, and if email hasn't been set up on your box the page tells you so plainly instead of silently doing nothing. The Resend email key and alert recipients can now be set on the add-on Configuration page, so you can prepare them before you ever need a reset.
- Internal reliability: the operator-alert checks no longer raise a false alarm on the box's own start-up self-checks, the start-up self-test is now self-contained, and the "do you have a recent backup?" check no longer mistakes a small (but real) backup of a light database for a missing one.

## 2026.8.57

**Security fix — revoking access now takes effect everywhere, immediately. No action needed.**
When a licence was revoked, GSM correctly stopped the revoked site on one of its two sign-in
routes but not the other, so a site that still held its original credentials could re-register
itself and resume sending data. Revocation is now checked on every route — registration,
event and boundary — so a revoked site stays shut out until it is deliberately re-licensed.
Legitimate first-time registration is unaffected.

Also included: an internal safeguard that proves GSM's start-up self-test leaves no test data
behind on a live database.

## 2026.8.55

**Faster diagnosis when the database isn't set up right — no action needed.** GSM now raises
a clear alert the moment it can't manage the other add-ons' database access (for example, if
the database superuser password is blank or wrong), instead of letting an add-on quietly fail
to start. If a sibling add-on ever won't come up, the alert now tells you why in one line. GSM
also refuses to connect on a factory-default database password rather than doing so silently.

## 2026.8.53

**Security hardening — no action needed.** Two internal access paths were tightened: the
cloudhook receiver can no longer be tricked into reaching an internal page it should not, and the
Real Time Rice data routes now accept requests only through Home Assistant, not from other add-ons
on the box. Nothing changes in day-to-day use.

**Also new since your last update:** the GIS map's Explorer panel (search farms and paddocks, and
narrow the map by sub-region) and per-paddock NDVI imagery now render from the cached snapshots.

## 2026.8.35

**A farm can now confirm every paddock it sent actually arrived.**

When a farm box sends its paddock boundaries, GSM's reply now states how many it received. Until
now the reply listed only what changed, so a farm had no way to tell "47 sent, 45 arrived" from
"47 sent, 47 arrived, 45 unchanged" — and a partial sync could look like a quiet success.

> **Correction to the 2026.8.34 note.** That release told you to reload the GSM Proxy integration
> from its ⋮ menu. That does not work — Home Assistant keeps running the previous copy of the
> integration's code until it is **restarted**. The correct step, after any update that mentions
> the GSM Proxy: **update the add-on first, then restart Home Assistant.** Restarting before the
> update just loads the old copy again.

## 2026.8.34

**Boundary syncs from farm boxes work again**, and reviewing them no longer drags in the
whole farm.

> **One step after updating: restart Home Assistant.** Part of the fix below lives in the GSM
> Proxy integration, and Home Assistant keeps running the previous copy of it until it is
> restarted. **Update the add-on first, then restart** — restarting before the update just
> loads the old copy again. Reloading the integration from its ⋮ menu is *not* enough: that
> reloads its settings, not its code.

### Paddock boundaries sent from a farm now arrive
Boundary pushes from a farm box were being refused. GSM's own proxy was reformatting the
data on its way through, which broke the security signature that proves the data came from
that farm — so GSM correctly rejected it, and nothing said why. The data is now passed
through untouched and lands in the review queue as expected.

### Accepting a few changes stays a few changes
Accepting 5 changed paddocks on a 97-paddock farm used to queue the other 92 for review as
well. A sync is now judged by how much of the farm it covers rather than how many paddocks
it names, so a small change stays small. A genuine whole-farm sync still asks about any
paddocks that were left out of it.

### A refused sync now says what happened
A rejected push previously left nothing behind but a failure code. The activity log now
records the reason and what GSM actually received, so a problem can be traced to the system
that caused it instead of guessed at.

## 2026.8.25

**A large update — the first since 2026.7.60.** It adds two new ways to get data in and
out of GSM, a new way to explore your regions on the map, and a consistent look across
every page. No action is needed on your part beyond the usual update.

### Import SAP farm and grower data

A new **Data Management → Import SAP Data** wizard takes the SAP farm/grower spreadsheet
straight from Excel:

- Upload the file — the column layout is detected for you and can be corrected.
- **Preview before anything is saved.** Every row shows what would happen: create a new
  business, create or update a farm, or flag it for review. Nothing is written at this step.
- Commit the import in one go, then **undo the whole batch with one click** if it isn't right.
- **Import history** lists every run by date with its counts, so you can see what was
  brought in and when.
- **Saved mappings** — save a column layout once and load it next time the same report comes
  through.
- A new **Region mapping** page lets you maintain how SAP regions and localities translate
  to GSM regions, instead of that list being fixed in the software. Anything unrecognised is
  flagged for you rather than guessed at.

Rows missing a farm or SAP number are skipped rather than guessed, and a backup is taken
before a commit is applied.

### Paddock boundaries in and out

- **Export** — pick businesses or farms and download their paddock boundaries as a
  Shapefile, with the full attribute set.
- **Import** — a wizard accepts a zipped Shapefile, KML or GeoJSON: preview what's in the
  file, choose the target business and farm, then see exactly which paddocks would be added,
  replaced or created before committing. The previous boundary is kept so an import can be
  undone.
- Anything ambiguous, and any boundary currently maintained from a grower's own box, is
  **skipped unless you explicitly choose to apply it** — the grower box stays authoritative
  by default.
- Import and export now live together under **Data Management**; the boundary tools have
  been taken off the map, which is for paddock matching.

### Explore your regions on the map

The GIS map gains an **Explorer** panel down the left: filter by region and sub-region, see
live totals across owners, farms, paddocks, area and events, search owners, and expand a
Business → Farm → Paddock → Events tree. Clicking any item flies the map to it.

### Everyday improvements

- **Times are shown in local time** (AEST/AEDT) everywhere, instead of UTC.
- **A consistent look** across all pages, matching the rest of the PaddiSense range, plus a
  notice when the page you're looking at is behind a newer version.
- **Alerts** — the email delivery key can now be set on the Alerts page instead of needing a
  technician, a history of alerts that fired and cleared is shown, and alert emails say which
  box they came from.
- **Farm detail** — the "Owners" tab is now **Business Owners**, and its column reads
  **Business**, so it isn't confused with the owner's contact person on the People tab.
- **A grower boundary you've accepted is now protected.** Previously a routine bulk re-import
  could quietly overwrite a boundary staff had reviewed and accepted, with no error and no
  record. It no longer can.
- **Settings and setup** — the add-on configuration page is now grouped and labelled with
  guidance on each field, and connecting a box to PaddiSense Admin takes a single pasted
  connection code instead of six separate values. If a connection is refused you now get the
  reason immediately rather than silent failure.

### Reliability and security

- **Security update.** Third-party cryptography libraries updated to close three published
  vulnerabilities, and a round of fixes from an independent security review — including
  tighter checks that a user restricted to certain regions cannot reach data outside them.
- **A fault that could stop a box restarting has been removed**, along with a check that
  detects and reports it on any box already affected.
- **Daily backups and security scanning** now run inside the add-on, so they survive a
  restart and report honestly when they haven't run.
- Assorted fixes to status reporting so that "nothing found" and "nothing checked" can no
  longer look the same.

## 2026.7.60

**"Trust this device" login, and backups that survive a restart.**

- The staff and GIS logins gain a **Trust this device** option — tick it and you stay signed
  in on that device across restarts and browser closes instead of signing in every fortnight.
  Leave it unticked and the session ends when the browser closes.
- **Daily backups now run inside the add-on**, so they restart with the box. Backups are
  encrypted; an operator must set a backup passphrase for them to run.
