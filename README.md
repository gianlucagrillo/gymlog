# Gym log

A small personal gym tracker. It's a single-file PWA: install it to your phone's
home screen, it works offline, and it stores everything locally.

Live: `https://gianlucagrillo.github.io/gymlog/`

## Design (v15)

Rebuilt look, one design system for every screen: Satoshi type, a warm "ember"
palette (amber → orange gradient on near-black), frosted-glass panels over a
soft mesh gradient with a light film grain, and a floating glass tab bar with
four sections:

- **Workout** — *Today*: week strip (done days, rest days, what's next), the
  day's card with a sets ring and Start / Continue, warm-up / cool-down, and the
  exercise list with the weight to aim for today. *Active workout*: every
  exercise on one page as a glass card, the current one open with a
  Set · Previous · kg · Reps · ✓ table, −/+ steppers, a tip, warm-up sets and
  Log all; ⇄ to substitute, ⋯ for chart, stats and history (move / delete).
  Finish ends the session and opens the recap.
- **Progress** — Overview (this week, full weeks in a row, month calendar —
  tap a day for its recap — and sets per muscle vs plan), Lifts (every lift with
  est. 1RM and a sparkline, chart of the selected one), Balance (strength
  balance and rep predictor).
- **Routine** — the active routine's days as cards; tap an exercise to edit it
  in a sheet (numbers, muscle, superset, priority, alternatives, order). Change
  switches, renames, duplicates, creates or deletes routines.
- **Settings** — training cycle, rest days, rest-end sound; GitHub sync,
  export / copy / restore backup, delete history.

Motion (v16): screens fade in when you change tab or start a workout, the
exercise that opens slides in, a ticked set pops with a short vibration (on
phones that support it), and in the active workout you swipe left / right on the
open exercise to move to the next / previous one. Tapped rows and buttons give a
small press feedback. Everything is off when the phone asks for reduced motion.

Progression coach (v17): instead of a "too easy" flag, the app reads the last
session of each exercise and decides — double progression: every working set at
the top of the rep range → go up one step (2 kg dumbbells, 2.5 kg bars and
machines; two steps if every set beat the top by 3+); the first set, or two
sets, under the bottom of the range → one step down; only the last set under →
normal fatigue, stay; three sessions at the same weight without more reps
(counting the same exercise on other days) → one step down and work back up to
the top of the range; sets at mixed weights → do them all at the heaviest; a
break of 3+ weeks → ease back in (see v56); otherwise stay and beat last
time by a rep per set. The suggested weight and rep targets are pre-filled in
the set table (the Previous column keeps last time's numbers), a line above
the table says why, and Today shows each target with ↑ / ↓.

v18 training tools:
- **Reps in reserve** — after each ticked set, tap how many reps were left
  (0 · 1 · 2 · 3+; aim 1–2 on heavy compounds, 0–1 on isolation). The coach
  uses it: top of the range with ~3 left → two steps up; 3+ left without
  reaching the top → push closer before anything else; a plateau with reps in
  reserve → push harder before dropping the weight. After the last set the card
  waits for the answer, then opens the next exercise. Can be turned off in
  Settings.
- **Exercise notes** — seat height, grip, machine settings, cues; edited from
  the ⋯ sheet or the Routine editor, shown under the exercise while you train.
  Alternatives have their own notes.
- **Plate calculator** — barbell exercises show the plates per side for the
  next set (20 kg bar, 10 kg EZ bar), updating as you change the weight.
- **Deload week** — Today suggests one when 3+ exercises have plateaued or the
  training cycle is in its last week (not again within 4 weeks). Starting it
  gives 7 days of ~15% lighter suggestions with 3+ reps left.

v19 body and weekly view:
- **Measurements** — Progress → Body: bodyweight, waist, shoulders, chest,
  arm and thigh (with how to measure each), a trend chart per measure and the
  shoulders / waist ratio ("V-taper"). Tap a row to edit or delete it.
- **Progress photos** — front / side / back, resized on the phone and kept in
  its IndexedDB only (not synced, not in backups). The first and latest photo
  of a pose are shown side by side; tap a thumbnail to pick another "before".
- **Muscle map** — Overview shows front and back silhouettes coloured by the
  sets done this week against the plan.
- **Protein** — a card on Today with +20 / +30 / +40 and −10 (tap the number to
  type it). The goal is 1.8 g per kg of the latest bodyweight, or a fixed value
  set in Settings.
- **Weekly report** — on Overview: workouts and sets, new est. 1RM records,
  muscles below plan (or still to do, for the current week), bodyweight and
  protein, and which exercises the coach moves up or down next time. Shown for
  last week, or the current one on Sundays (or when last week had no workouts).
  The backup / synced `data.json` also carries `body` and the last six weekly
  `reports`.

v20 day and variant picks:
- **Rotation restarts on Monday** — Today offers the first day of the routine
  not trained yet this week, so on Monday it is always the first day (Upper A);
  days skipped last week are dropped, not carried over. The week strip lists the
  remaining days in routine order; once all are done it keeps rotating.
- **Last-used variant first** — an exercise with alternatives opens on the one
  done most recently (e.g. the machine chest press), with its own suggested
  weight. Choosing another from ⇄, including the planned one, sticks for the day.

v21 fixes:
- **Rep targets after a weight increase** — the table is pre-filled with the
  reps expected at the new weight (from last time's reps and reps left, Epley),
  not the bottom of the range; the tip says "expect about N, do every clean rep
  up to the top". The Reps column header shows the exercise's range.
- **Last set of the day** — the workout no longer closes before the reps-left
  question: it waits for the answer, then opens the summary.
- Data fix: the 2 Nov row was a seated cable row without chest support; it now
  has its own alternative in Upper A and that session was moved onto it.

v23 photo backgrounds: Today's day card and each exercise card show a
motivational photo (running, boxing, martial arts, battle ropes, cycling,
surfing; no recognisable faces) under a dark fade, chosen by the exercise's
muscle; within a day no photo repeats. Settings → Photo backgrounds turns them
off. The photos are in `img/` (about 470 KB) and cached for offline use.
Source: Unsplash, under the Unsplash License (free to use, no attribution
required):

  - `img/run-road.jpg` — https://images.unsplash.com/photo-1502224562085-639556652f33
  - `img/hike-sunset.jpg` — https://images.unsplash.com/photo-1683009427513-28e163402d16
  - `img/rain-night.jpg` — https://images.unsplash.com/photo-1647419671408-ca9d45214595
  - `img/boxer-backlit.jpg` — https://images.unsplash.com/photo-1607702713064-0143212236ae
  - `img/boxer-blue.jpg` — https://images.unsplash.com/photo-1570877920464-4c2d38501303
  - `img/shadowbox-sunset.jpg` — https://images.unsplash.com/photo-1646270719264-2d29b44e0bea
  - `img/battle-ropes.jpg` — https://images.unsplash.com/photo-1599058917212-d750089bc07e
  - `img/cyclist-climb.jpg` — https://images.unsplash.com/photo-1790796141224-c046e9c9ff20
  - `img/surf-barrel.jpg` — https://images.unsplash.com/photo-1760755958481-076d0bf01599
  - `img/high-kick.jpg` — https://images.unsplash.com/photo-1633378453111-55462debb3f4

  Workout-day photos (v41), from Wikimedia Commons, resized:
  - `img/day-ali-liston.jpg` (Upper A) — Muhammad Ali over Sonny Liston, 1965, John Rooney / AP — public domain —
    https://commons.wikimedia.org/wiki/File:Muhammad_Ali_shouts_and_beckons_at_Sonny_Liston_AP.jpg
  - `img/day-goggins-badwater.jpg` (Lower A) — David Goggins at Badwater 2007, U.S. Navy photo by MCSN Brandon Rogers — public domain —
    https://commons.wikimedia.org/wiki/File:US_Navy_070723-N-6138R-001_U.S._Navy_SEAL,_Petty_Officer_1st_Class_David_Goggins_runs_135_miles_through_Death_Valley,_California_in_the_Kiehl%27s_Badwater_Ultra_Marathon.jpg
  - `img/day-jon-jones.jpg` (Upper B) — Jon Jones, by NomadPHY — CC BY-SA 4.0 (this resized copy is under the same licence) —
    https://commons.wikimedia.org/wiki/File:JonBonesJones.jpg
  - `img/day-kobe-drive.jpg` (Lower B) — Kobe Bryant, by Keith Allison — CC BY-SA 3.0 (this resized copy is under the same licence) —
    https://commons.wikimedia.org/wiki/File:Kobe_Bryant_Drives2.jpg
  - `img/day-ali-london.jpg` (Delts & Arms) — Muhammad Ali vs Brian London, 1966, PA — public domain —
    https://commons.wikimedia.org/wiki/File:Muhammad_Ali_fights_Brian_London_on_August_6,_1966.jpg
  Upper B (v57) shows a personal photo instead of Jon Jones when it can: it's not ours to publish, so it
  isn't in this repo. It sits in the private data repo (`img/day-hawk-arrow.jpg`), is downloaded with
  the sync token and kept on the phone (Cache Storage `gymlog-private`, kept across updates). Without
  sync, or before the first download, Upper B keeps the Jon Jones photo.

v24 colours: Settings → Colours switches between Ember (the original warm theme)
and four Petrol themes — the same deep petrol-blue base (#020F12) with a different
accent: Salsedine, Acqua luminosa, Ghiaccio or Lime. The choice is applied at once
and remembered on the phone; all colours come from CSS variables.

v27 shadows: cards have no border and cast a shadow on the background. Photo cards
also project a soft, blurred glow of their own photo underneath, so the shadow stays
visible on the dark background.

v28: the workout screen uses the same photos as Today — full photo on the closed
exercise cards, and behind the header of the open one, fading out before the set rows.

v29: no equipment icons next to exercise names (workout, Today list, Lifts, routine
editor, alternative picker); finished exercises keep the check.

v30: photo cards no longer show a faint light rim on the rounded corners (photo and
darkening are drawn as one layer, with no card fill underneath).

v31: the workout screen shows one exercise at a time, full screen, with a large photo
header. A strip at the top has one segment per exercise (tap to jump). Swiping drags
the card with your finger while the next/previous exercise slides in beside it; the
buttons at the bottom do the same. Opening an exercise from Today grows its photo and
name into the full screen (View Transitions), and the back button shrinks it back.

v32: the exercise header shows only muscle and name (no sets × reps · rest line).

v33: Android app (repo gymlog-android). Inside the app the page uses `window.GymlogApp` for
vibration, keeping the screen on while resting, a rest-end alarm that rings with the screen off,
saving backups to Downloads and the back button; it reloads itself on return when a new version
is out. Settings → GitHub sync → "Open in the app" hands the connection to the app, which loads
all the data from the sync repo. The service worker no longer touches GitHub API calls.

v34: in the app the page also fills the area around the camera; the app passes the cutout height
(`GymlogApp.topInset()` → `--app-top`) so the content starts just below it.

v35: no "This week · n of 5" pill at the top of Today (the week strip already shows it).

v36: the service worker fetches the page with `cache: 'no-cache'` (GitHub Pages allows reusing it for
10 minutes, so right after a deploy the app could reload into the old version); the app's
reload-on-return uses a fresh `?v=` address for the same reason.

v37: Today starts higher (less space above the week strip; in the app no extra top padding
besides the camera cutout).

v38: Today shows only the workout card (big, down to the tab bar) and the deload banner when
it applies; warm-up/cool-down and the exercise list are hidden (`SHOW_TODAY_LIST = false`) —
the exercises appear after "Start workout".

v39: Today is a single screen that doesn't scroll — the workout card stretches to just above the
tab bar on any phone height (`#gymlog.landing` flex layout, backup note hidden there).

v40: the workout card has no "Rest day · next up · ≈42 min" line above the title.

v41: each of the five workouts has its own photo on Today (`DAY_PHOTO`): Ali over Liston,
Goggins at Badwater, Jon Jones, Kobe, Ali vs London. The tall card darkens only top and bottom.

v42: one-off cleanup (`prefs.wipe1103`): everything dated 3 Nov 2026 — Android app tests — is removed
on the next start (sets, warm-up/cool-down, protein, measurements, progress photos, rest timer).

v43: slightly lighter background — Ember #0B0605 → #16100D, Petrol #020F12 → #08191D.

v44: the PR badge is a single accent colour instead of the gradient.

v45: no "swipe sideways…" hint under the exercise.

v46: no "Log all sets" / "Update session" button — sets are logged one by one with ✓ (unticking the
last one undoes it).

v47: the −/+ weight and reps buttons under the next set are hidden (`SHOW_STEP_BUTTONS = false`)
while a better control is designed.

v48: warm-up sets are rows of the sets table (W1, W2…) above set 1, with their own tick
(kept on the phone for today only — warm-ups are still never logged). They follow the set 1
weight and disappear once set 1 is logged.

v49: connecting with repo + token (e.g. inside the Android app) first loads the data already on
GitHub instead of overwriting it with the phone's; only an empty repo receives the phone's data.
"Open in the app" in Chrome is a real link (Chrome opens other apps only straight from a tap).

v50: the "Muscles this week" map uses real anatomical muscle shapes (front and back), each muscle
shaded from dim to full accent by sets done vs plan; muscles with the plan done glow.
Shapes from react-body-highlighter by GV79 — MIT licence, © 2020 GV79
(https://github.com/giavinh79/react-body-highlighter).

v51: the open exercise is a fixed screen, like Today — the page doesn't scroll. On shorter phones
the photo header shrinks first; if the sets still don't fit they scroll inside the card, with the
set to do next kept in view.

v52: the coach looks wider. It reads the last session of the movement wherever it was done — same
exercise name on any day, routine or alternative — in a rep range close to this one (midpoints
within 2 reps); if it was only done in a different range, it carries the strength over through the
estimated 1RM and suggests a starting weight. A session under the bottom of the range that is
clearly weaker (5%+) than the 2–3 before is treated as an off day: stay, don't drop. Besides three
sessions at the same weight without more reps, a plateau is also strength (est. 1RM, counting reps
in reserve, deload week left out) no higher over the last four sessions across 2+ weeks — unless
the weight was already lowered. Breaks are measured from the last time the movement was done
anywhere. Under each tip a small line says which session it's based on (date · day).

v53–v55: no source line under the tips; warm-up sets start a rest timer (1 min, 2 min after the
last); a setup line (grip, position) under each exercise name; barbell lifts are logged as plates
only — the app adds the bar (20 kg, 10 kg EZ) for the coach, 1RM, PRs and volume.

v56: the Aesthetic plan is 4 days — Upper A, Lower, Upper B, Delts & Arms, resting Tuesday and the
weekend. Lower B is gone and the one leg day is complete: squat, Romanian deadlift (dumbbell RDL as
its alternative), leg curl, leg extension, calf raise, abs. Coach: a 3–5 week break keeps the weight
and stops 2 reps short of last time; 6+ weeks takes ~10% off (no more), instead of one step down;
sessions logged without reps are ignored; goblet squat, Bulgarian split squat and lunges move in
2 kg dumbbell steps. Assisted pull-ups are logged as kilos of assistance: less is progress, and the
coach and PRs read it that way (load = bodyweight from Body, or 75 kg, minus the assistance).

v57: Upper B can show a personal photo kept in the private data repo (see the photo credits above).
Upper A can do the same (Dec 2026): Neil Leifer's photo of Ali over Liston, in black and white (plain Lanczos resize, no AI upscaling),
kept only in the private data repo (`img/day-ali-liston-leifer.jpg`) and on the phone; the public copy stays the AP one.

v58: Body → Scale reports. "Upload scale report" takes the screenshot from the scale's app (e.g.
FitDays) and saves it to the private data repo under `reports/` (files over 3 MB are re-encoded,
long side 2000 px); the list is in `body.reports` ({ date, path, at }) of the synced `data.json`.
Tap a report to view it or delete it (removed from the repo too). Needs sync; nothing goes to the
public repo.

v59: the app is built around a 6-month goal — 75 kg at ≤9% body fat by Sun 13 Jun 2027.
- **Today** (new first tab) says what to do today: the phase and what it means, a "get ready" list
  before the start, the morning weigh-in (plus the scale's body fat) and sleep, training or rest
  day, the day's calories and protein / carbs / fat, steps and water targets, creatine, bedtime,
  Sunday checks (waist, neck, scale report, monthly photos), "close the day" (how eating went,
  energy, hunger), what's coming and a tip. "I'm sick today" turns a day into a maintenance day and
  leaves its weigh-in out of the trend.
- **Setup** (10 short steps, Settings → Plan setup): body, goal and start date, work and steps,
  sleep, eating habits, foods avoided, drinks and eating out, supplements, dates until June (big
  meals become flex days, trips maintenance days), measuring tools.
- **Plan** (Progress → Plan): goal and current estimate (trend weight, body fat from scale +
  Navy tape formula or DEXA, lean mass, on track / ahead / behind), the 26-week timeline
  (baseline week, fat loss 8 wk, diet break, fat loss 8 wk, diet break, final 8 wk — a cut to 9% or
  a lean build at ~12%, decided at the week-5 checkpoint), today's numbers and how they're worked
  out, milestones, the checks and their cadence, and the dates.
- Engine: smoothed weight trend (15% per weigh-in), Mifflin-St Jeor (averaged with Katch-McArdle
  when body fat is known) × job factor + steps + training; from week 3 corrected by intake vs
  trend (7,700 kcal/kg). Cut days = maintenance − the phase's rate (0.6 → 0.5 → 0.45 %/week, slower
  under 13% / 11%), training days +100 kcal, rest days −130; flex days maintenance +400 with half
  the cost spread over the week. Protein 2 g/kg, fat 27% of calories, carbs the rest; steps =
  average + 1,500 (8–10.5k), +1,000 on rest days (v62); water 35 ml/kg (+0.5 L on training days).
- Navigation: Today · Workout · Progress · Settings; the routine editor moved to Settings → Routine.
  Body measurements gain the neck; Today's weigh-ins feed the bodyweight chart.
- Synced as `goal` in `data.json` (setup answers, daily log, dates, DEXA, adjustments).

v60: Garmin and FitDays, through Android's Health Connect (Android app only). Settings → Garmin &
FitDays (or the card on Today) opens the Health Connect permission screen; then, at start and every
time the app comes back (at most every 5 minutes), the last days are read: daily steps (Health
Connect's de-duplicated total), the first weight and body-fat reading of each day, sleep (awake time
left out, counted on the day you wake up). They fill the daily log (`goal.days[d].auto` marks them);
anything typed by hand wins. The steps question in the setup is pre-filled with the 30-day Garmin
average, which is also the steps baseline until the baseline week has its own.

v62–v63: the setup asks only what the app can't find out. Known values are shown as "already
known · from …" with a Change link (a changed value becomes yours and stops following the data):
average steps (Garmin, 30 days, sick or watch-off days under 2,000 left out), sleep per night
(Garmin), wake-up time on workdays (median of Garmin's main-sleep end, APK build 5+), usual training
time (median first set of the last workouts), body fat (the scale's recent readings). A step with
nothing left to ask is skipped (Sleep, usually). Unused questions (commute, sleep quality, coffee)
are gone. The bedtime tile also says when you've been falling asleep lately. When the app learns a
new Health Connect field, the next read goes back 30 days again (`goal.health.full`). Step targets:
average + 1,500 (8–10.5k), +1,000 on rest days.

v65: the 30-day Health Connect re-read also happens after an Android app update
(`goal.health.full` is now "field version.APK build"), so bedtimes and wake-up times from APK
build 5+ fill the past month instead of only the days after the update.

v66: training for the goal (decided 3–4 Dec 2026).
- Obliques: Cable woodchop (alt. Pallof press) closes Lower, Cable side bend (alt. Dumbbell side
  bend) closes Delts & Arms, 3 sets, reps per side. Leg curl and leg extension go to 2 sets (legs only
  need to be kept). A one-off change (`prefs.core1204`) applies this to the saved Aesthetic plan.
- Missed sessions: while the sessions left this week still fit the training days left, they go in
  routine order; once one has to drop, today gets the most important one (Upper A and B, then Lower
  and Delts & Arms, legs first if they were skipped last week). On a rest day Today offers the
  missed session as a make-up day.
- Short version: "Short on time? 35-minute version" keeps the day's first exercises (whole
  supersets, at least two) with all their sets, and the day counts as done (`prefs.short`).
- Planned deloads: the diet-break weeks (8–14 Feb, 12–18 Apr) are deload weeks automatically
  (~15% lighter); they can be skipped, and no other deload is suggested within 4 weeks of them.
- Plan: a Training card with the three blocks and these rules.

v67: meals (decided 3–4 Dec 2026).
- Today's Meals card replaces the generic food card: breakfast, lunch, snack, dinner and dessert of
  the day with quantities, kcal and protein, against the day's budget. Monday tuna, Tuesday–Thursday
  mackerel, Friday lunch out (kebab or Double Whopper); dinners: salmon, pizza at the parents',
  turkey piadina / protein pasta (alternate weeks, same weeks as Rhythm), baked frittata, cannellini
  and mackerel; a protein dessert every evening but Tuesday.
- The plan lives in the private data repo as `plan/food.json` (written by Scout, read with the sync
  token, cached as `gymlog-food-v1`); the same plan is built in as `FOOD_DEFAULT`. It also carries the
  flex days (Christmas Eve and New Year's Eve dinners, Christmas Day and New Year's Day free), merged
  with your own dates by `evList()`.
- Weekly budget: the same week total, spread as lower weekdays and two high days (+550 kcal),
  Saturday and Sunday. "Eating out tonight" on a weekday makes that day a high day and takes
  Saturday's extra (then Sunday's); a third one in a week costs the next three days 150 kcal each. No
  day under 1,900 kcal (`highDays`, `giveBack`).
- Weekend lunches and dinners (and a dinner out) are sized with one tap — light, normal, big, sushi —
  with an optional photo uploaded to `meals/` in the private repo for Scout's Tuesday review
  (`goal.days[d].ml`, `.ph`). The intake estimate uses the planned meals and these taps.
- Maintenance: once Garmin steps are logged (5+ of the last 14 days) the job factor is the desk one
  (1.15), since walking is already counted.

v68: coaching around the plan.
- Incline walk: once the workout is done and the steps are behind (target − steps − 1,500 for the
  evening ≥ 1,100), Today and the workout screen offer "N min incline walk, 10% at 5 km/h" (10–25 min)
  with a Start button. It runs on the rest timer (key `walk`), logs the minutes in `goal.days[d].cw`
  when it ends (or the minutes done if stopped after 3+), and the maintenance model counts them
  (~10.5 kcal a minute minus what the steps already credit, averaged over 14 days).
- Sleep tile: the sleep plan from `plan/food.json` (melatonin 20:30, lights low 22:15, bed when
  sleepy, up at 07:30 every day).
- Weekly check-in (Monday and Tuesday): last week's weight change against the aim, workouts, steps,
  sleep, meals and dinners out, with a few plain notes; this week's budgets.
- Scout's weekly review: `coach/review.json` in the private repo (`{ date, title, summary, numbers,
  good, fix, changes }`), shown on Today for a week until "Got it", and always under Plan.
- Weigh-ins of the three mornings after a flex day are left out of the trend.
- Training blocks: in block 2 the accessories (third exercise on) start from their first
  alternative; in block 3 (9% route) they lose one set (never under two).
- Measurements, the scale report and the monthly photos move from Sunday to Monday morning.

v69: night awakenings. With APK build 7, Health Connect also gives the minutes awake inside the main
sleep and how many times (`aw`, `wn`), shown next to last night's sleep; a short night now says to
keep the same wake-up time (the insomnia plan) instead of going to bed earlier. The app update
re-reads the last 30 days.

v70: no more in-app setup. The plan was set up with Scout in chat, so the "Set up / Finish setting up
your plan" banner and the "Plan set up" item of Get ready are gone; a one-off change (`prefs.setup1204`)
closes the setup with what is known (desk job, ~15% body fat, creatine and kitchen scale at home, tape
on its way, up at 07:30). Settings → Plan setup still shows the answers.

v71: test version. The same page served from https://gianlucagrillo.github.io/gymlog-beta/ (repo
`gymlog-beta`) runs in test mode: its own storage (`beta:` keys and its own photo database), no writes to
the data repo (they are pretended, so every screen works), a fresh copy of the real data on first
opening, and a TEST pill at the top to move the clock to any day and hour. Settings → Test version opens
it (inside the Android app too, with Health Connect); Settings → Real app goes back. The service worker
now only clears its own old caches, so the two versions never wipe each other's.

v72: Android app updates show up sooner. The page asks GitHub for the latest build every 10 minutes
(was every hour) and again whenever Settings opens, so a new build isn't reported as "up to date".

v73 (8 Dec 2026): the redesign tested in gymlog-beta (test versions v66–v95) becomes the real app.
Winter Arc: one orange (#FB5607) titles in Barlow Condensed caps, white buttons with black short text,
cream instead of teal. Today is one screen that doesn't scroll: the header, the card for now (Done on
every info card, or the workout photo card at gym time) and the steps and water tiles; the whole day,
the next dates, Scout's weekly review and the weekly check-in are in Progress → Plan. Three tabs (Today,
Progress, Settings): the plan picks the workout, Today's card opens it, Finish early still counts it as
done; no short version, no sets ring. Progress and Settings are titled "So far" and "The setup"; plan
setup, the route and DEXA results left Settings (Progress → Plan, Progress → Body). New muscle map
(react-native-body-highlighter shapes, MIT). Health Connect: today's steps every minute and on every
return, the last days every 15 minutes, each app's own step total (APK build 17), no GitHub save for
reads that bring nothing new. Reminders can be closed from the notification (APK build 15).
One-off (`gymlog-beta-merged-1208`): the first time the real app opens with v73, what was logged in the
test version comes across (a day, workout or measurement only it has is added; on a clash the test
copy's value wins) and is saved to GitHub; the real data as it was stays in `gymlog-premerge-1208`.

v74 (8 Dec 2026, test versions v97–v103): easier to read. Steps and water tiles with bigger, brighter
labels; the workout Now card gets the orange outline of the others. The workout screens follow the titles
rule (exercise names in orange condensed capitals, labels in small capitals, numbers in the display type,
white progress turning orange when done, a white Next once an exercise is finished). The sets: the set to do
now is a block of its own (Set n of m, last time, big kg and reps with − and +, a white Done); the others are
one line each (28 kg × 10), warm-ups are chips, and a new weight carries on to the next sets. The Now cards:
the title, a lead line, short labelled lines, ingredients with the amount apart, Done at the bottom. The
recipes of what's cooked at home (breakfast, the lunch box, weekday dinners) are left to Rhythm: the card
says "recipe in Rhythm"; the snack, lunch out, pizza and desserts keep their short list.

v75 (9 Dec 2026): training at 17:00 (plan/food.json `times.train`; the built-in default follows). When a missed
session makes the week reorder, the sessions that still fit keep their priority, but two upper days are no
longer back to back if a legs or arms session fits between them (`pickOpen`, `upperOn`): missing Monday now
gives Wed Upper A, Thu Lower, Fri Upper B, Sat Delts & Arms as a make-up.

v76 (9 Dec 2026): fix. On training days Melatonin and Lights low could not be ticked: the tick was saved but
the row stayed not done, because the workout's own done flag overwrote the day's Done ticks (`dn`) before
those evening items were built.

v77 (10 Dec 2026): the water tile's + and − add and remove a quarter litre (was half). Values with two
decimals (1.25 L) are drawn a little smaller, so they stay clear of the buttons. The widget and the
notifications' button still add half a litre.

v78 (10 Dec 2026): melatonin at 21:00 (plan/food.json `sleep.melatonin`; the built-in default follows).
Perfect squat (the gym's pendulum-style squat machine) is the squat's first alternative, counted as a machine;
a one-off fix (`prefs.perfectSquat1210`) moves the 10 Dec session logged as Hack squat onto it, so it's also
the variant offered next time.

v79 (12 Dec 2026): the workout screen, one step at a time.
- The exercise's photo fills the top of the screen behind the header; under the workout's name (no status line)
  the bar of the exercises, tap one to jump.
- Low on the screen: the muscle, the exercise's name, the coach's tip (for the whole exercise, no border), a row of
  dots for the steps (rings for the warm-ups, dots for the sets, an orange dash for now; a done set's dot opens it),
  then the step to do now in a space of fixed height. Nothing moves from step to step.
- Warm-up: "WARM-UP" and its weight × reps, big. Set: "SET n", last time, and weight × reps big, same size and the
  × always in the same place. Swipe a number up or down to change it (the weight by the exercise's step, the reps
  by 1, with a roll), tap it to type. Changing the weight moves the reps to what you can do there.
- Rest: a step of its own, with the countdown, the reps-left question on one line and the next step; +30 s and
  Skip rest at the bottom, and the next step comes by itself when it ends.
- One main button at the bottom (Done, Skip warm-up beside the warm-up's Done, Undo and Back on a done set).
- kg or lb per exercise: tap the unit. Weights stay stored in kg; an exercise in lb shows, takes and suggests
  pounds (5 lb steps, plates in pounds with a 45 lb bar).

v80 (12 Dec 2026): notes from the first Delts & Arms on v79.
- One exercise, one history: the same exercise on another day (same name, main or alternative) shares "Last
  time" (with the day's name when it comes from another day), the details' history and chart, and the PRs. The
  coach already counted them; a different rep range still counts apart (lateral raise 10–15 on Upper A, 12–20 on
  Delts & Arms).
- Delts & Arms has no supersets any more: curls and triceps one exercise at a time, with the rest after every
  set (`prefs.noSuperset1212` takes the A/B pairs off the routine).
- Overhead Swiss bar triceps extension (the gym's 13 kg multi-grip bar, logged as plates only) is an
  alternative on Upper A and Delts & Arms; a one-off fix (`prefs.swissBar1212`) moves the 12 Dec session, done
  with the bar alone and logged as the dumbbell one, onto it. 0 on a barbell exercise reads "Bar", and the coach
  adds plates to an empty bar instead of saying "slow the reps down".

v81 (13 Dec 2026): fix. Starting a workout, the photo slid in with the screen and then jumped up into place:
the workout screen now only fades in (a slide moves anything fixed to the screen along with it).

v82 (13 Dec 2026): the warm-up can't be skipped any more: its step has just Done.

v83 (13 Dec 2026): every step on one grid. The title (WARM-UP, SET n, REST), then two columns from the same left
edge, each a big value with its label under it (weight | reps; time left | next), a line, and two details in
the same columns (then | rest for a warm-up, last time | rest for a set, rest | change next set during a rest).
During a rest the line is its progress; the reps-left question takes the details' place until it's answered.

v84 (13 Dec 2026): the reps-left question as in that layout: a label like the others ("Reps left in set 1? · aim
1–2") and the four answers across the width, without a box around them.

v85 (15 Dec 2026): FitDays body fat as one line. A FitDays update moved its readings about 9 points up (14.1% to
22.9%): a jump of more than 4 points from the recent median starts a new level, shifted so it continues the line
(the morning card says what FitDays read and what the app counts); a jump that comes back within 3 readings is a
one-off and isn't counted; a DEXA re-anchors the line. Also the chest-supported row machine's starting resistance
(12 lb, 5.4 kg) is added to the plates logged, like a bar, in PRs, volume, warm-ups and swap estimates; 0 on it
shows "Empty".

v86 (2 Jan 2027, test versions up to v153): the coach, the last set and the speeches.
- The coach reads reps left: weight goes up when every set could reach the top of the range, in real dumbbell
  steps, with no false plateaus or breaks; holding in a cut counts as a win. The next set follows the answer just
  given. An exercise swapped for its alternative no longer counts as time away: the coach names what was done instead.
- Reps left is asked after the day's last set too, and when a rest runs out before the answer. On v85 the workout
  stopped there, without the question or the summary.
- Speeches during the rests: an approved mix from the private repo, in random order, whose song drops when the rest
  ends. Other apps' music pauses meanwhile (APK build 20).
- Notifications say what to do in the title and one detail at most (APK build 21).
- Waist and neck on Tuesday at 19:00; the monthly photos keep the morning on their own card.
- Abdominal crunch machine (in lb) as an alternative on Lower; a one-off fix (`prefs.crunchMachine1229`) moves the
  29 Dec cable crunch session onto it.
- The summary no longer counts the warm-up and cool-down lists while they're hidden on Today.

v87 (2 Jan 2027, test versions v154–v156): notes from the week's sessions. Same-name exercises share history, records
and coach, so two of these are just renames; no logged set changes.
- EZ-bar preacher curl as an alternative on Delts & Arms; a one-off fix (`prefs.preacherCurl0102`) moves the 2 Jan
  session onto it.
- The chest-supported row machine and the low row machine are the same one: both are Low row machine now
  (`prefs.lowRow0102`), and its 5.4 kg starting resistance counts on both days.
- The dumbbell lateral raise is always seated: one name on every day (`prefs.seatedRaise0102`), each with its own rep
  range.
- The coach still reads the last session wherever it was done, but a weaker one on another day no longer pulls a day
  down: if that day's own last session (within two weeks) was over 3% stronger, it builds on that and says so.

The details below describe the features, which are unchanged.

## What it does

- **Multi-day routine** — editable from inside the app: add, rename, reorder or
  delete exercises and days without touching the code.
- **Several saved routines** — e.g. a specialisation block and the plan that
  follows it. Start one from a template (Aesthetic: two upper days, one leg day
  and a delts & arms day; Shoulder specialization; Standard, the same plan
  without the extra shoulder work; or Lunch, built to fit a 1-hour break) or
  duplicate an existing one; exercises you keep share their history with the
  original. Reset brings a routine back to the template it started from. Each
  day shows an estimated session length.
- **Supersets** — give two exercises the same letter and they're done
  alternately: ticking one opens its partner without a rest, and the rest
  timer starts only after the round.
- **Training cycle** — set a start date and length per routine and the header
  shows "Week 3 / 6", turning red once the planned block is over.
- **Priority exercises** — flag the lifts that matter most in the block; they
  are highlighted in the workout view.
- **Sets per muscle** — each exercise has a target muscle, and the Data view
  shows sets logged since Monday against the weekly plan.
- **Per-set logging** — tick ✓ after each set: the row turns green, the rest
  timer starts on its own, and the exercise is saved once the last set is
  ticked, then the next exercise opens. Inputs are pre-filled from your last
  session; "Log all sets at once" is still there. −/+ buttons next to each
  field adjust the weight (2.5 kg, or 2 kg for dumbbells) and the reps (±1),
  starting from the previous set when the field is empty.
- **Progress header** — the day tabs stay pinned at the top while you scroll,
  with a progress bar, "Exercise 2 / 5 · 6 / 16 sets" and the session time.
  Once the day is done, tapping it reopens the summary.
- **Progression** — delta against the previous session, a sparkline of the last
  8 sessions, a line chart per exercise (est. 1RM, or reps for bodyweight
  moves; tap a point to jump to that session), and an automatic nudge when you
  hit the top of the rep range on every set (or when you tick "too easy").
- **Records** — best weight, estimated 1RM (Epley formula) and session volume,
  with a `PR` badge. Beating a record mid-workout pops a banner with confetti.
- **Workout summary** — when every exercise of the day is done: duration, sets,
  volume, PRs and the change versus the last time you trained that day.
- **Warm-up & cool-down** — a pre-workout checklist at the top of the day
  (upper or lower variant) and a cool-down checklist once every set is done;
  both show up in the summary and are included in the backup.
- **Warm-up sets** — type the set 1 weight and the first exercise for each
  muscle suggests ramp-up sets (e.g. 60 kg → 25×10, 35×5, 47.5×3), rounded to
  the plates or dumbbells available. They aren't logged, so charts and PRs
  stay clean.
- **Consistency** — a calendar of gym days over the last 17 weeks, with the
  current and best run of full weeks. Tap any gym day to reopen its workout summary.
- **Rep targets** — each open set row shows the reps your recent sessions
  predict at that weight (inverse of the Epley 1RM estimate, per set position
  so later sets account for fatigue); checked sets show how many reps you did
  above or below it.
- **Strength balance** — how much each muscle's est. 1RM has grown since the
  cycle started, with push/pull, front/rear delts, quads/hamstrings and
  biceps/triceps compared. It compares progress, not kilos, because dumbbells
  and machines can't be compared by weight.
- **Rep predictor** — "if I do 30 kg × 8 on A, how many reps at 24 kg on B?",
  using the ratio between the two exercises in your own logs, with a data
  confidence level. Same-name exercises on different days count as one.
- **Rest timer** — anchored to the clock, so it stays accurate even if you lock
  the screen or switch views. While resting, a bar pinned above the bottom
  navigation shows the countdown with +30s and Stop; tap it for a full-screen
  ring with the next set's weight and reps. Vibration and a beep when the rest
  is over.
- **Backup** — JSON export/import, via file download or copy-paste.
- **Alternatives (v13)** — each exercise can list equivalent alternatives, each
  with its own sets, reps, rest and history (Routine → "+ Alternative"). On the
  workout screen, tap the exercise name (▾) to open a menu with the planned
  exercise and its alternatives, with their last session, and pick one for
  today; once a set is logged the choice is locked for the day. Recaps, weekly
  sets and strength stats pick up whichever one was done. A session logged on
  the wrong one can be moved from its history ("Move…"). The Aesthetic template
  puts free weights and cables first, with machine versions among the
  alternatives.
- **Redesigned workout screen (v14)** — inspired by Dribbble gym-app concepts
  (BetterFit, Gym Workout App, Hypertrofit). Today's list: a Monday–Sunday week
  strip (done days, what's next in the rotation, rest days — set them in
  Routine → Rest days; tap a past day for its recap, a future one to switch to
  it), a "today" card with a sets ring and Start / Continue, and compact rows
  with an equipment icon (barbell, dumbbell, cable, machine, bodyweight) and ⇄
  to substitute. Tapping a row opens the exercise full screen: big title, last /
  best e1RM / tip, sets as large pill rows, previous/next exercise; finishing an
  exercise moves on to the next one, supersets alternate on their own. The rest
  bar is restyled with Skip.
- **GitHub sync (v12)** — optional. Data → GitHub sync: enter a private repo
  (`owner/name`) and a fine-grained token with *Contents: read and write* on that
  repo only. The full backup is written to `data.json` in that repo after every
  finished workout, when you leave or reopen the app with unsaved changes, and
  with "Sync now". The token stays in this browser and is never part of a backup.

## Where the data lives

All in `localStorage`, in that one browser. Without GitHub sync there is no
server and no sync between devices.

Which means **if you switch phone or the browser clears its storage, the data is
gone** unless GitHub sync is on: otherwise every so often use Data → "Download .json backup".
To restore from GitHub, download `data.json` from the repo and import it.

## Deploy

These files get published: `index.html`, `manifest.json`, `service-worker.js`, the `img/` folder,
`icon-192.png`, `icon-512.png`.

On GitHub Pages: Settings → Pages → Source "Deploy from a branch", branch `main`,
folder `/ (root)`. It's live about a minute later.

On your phone:

- **Android (Chrome)**: open the link, ⋮ menu → "Add to Home screen".
- **iPhone (Safari)**: open the link, Share icon → "Add to Home Screen".

## Data migration

Sessions saved by earlier versions (`gymlog-entries-v3`) are converted
automatically on first launch, adding the reps field (left empty for existing
history). The v3 key is not deleted, so it stays around as a fallback.
