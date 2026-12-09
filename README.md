# Vector Run Tracker

A sci-fi training app for building a steady running and strength habit. It runs in the phone's browser and installs to the home screen like an app.

**Open the app:** https://loveissohardthaticouldnevermakeitwork.github.io/vector-run/

## Install on Android
1. Open the link above in Chrome.
2. Tap the ⋮ menu, then **Install app** (or **Add to Home screen**).
3. Open Vector from the home screen and allow location when asked.

New versions arrive on their own: open the app with internet on and it loads the latest one.

## What it does
- **Run:** GPS tracking, a pace dial that recommends a pace from your recent runs and tells you to ease off or pick it up, voice cues, and four run types: free, distance, time, and run/walk intervals.
- **Train:** guided workouts with sets, reps and weights, rest timers, hold timers, timed circuits and a free interval timer. Warm-up and cool-down checklists and healthy training habits.
- **Log:** a month calendar of every active day, plus a list of every run, workout and other activity. Any activity can be added to any day in a few taps: badminton, cycling, a run without GPS, or one you name yourself.
- **Log by chat:** tell Claude what you did and it lands in the app. See below.
- **Debrief:** for running, the weekly goal, distance per week, pace trend and next-run suggestion. For strength, the weekly goal, sets per week, balance between muscle areas and progress on every exercise. Both take your other activities into account when they suggest rest.
- **Body:** a daily body score from 0 to 100. Each morning you rate energy, muscles, mood, stress and appetite from 1 to 5, and the app adds last night's sleep and, if you like, a one-minute reaction test. The score comes with advice for that day's training and work, a 14-day chart, your own normal, and what pulls the score down.
- **Sleep** (in the Body tab): log when you fell asleep and woke up. It shows your 7-night average, usual times, the last 14 nights, how steady your schedule is, and what the research says about how much sleep adults need.
- **Food diary:** the Train tab opens Vector Fuel, a private page in Claude for meal photos and a daily menu.
- **Private:** a PIN-locked section behind the lock icon at the top. Its entries never leave the phone and are not in the normal backup.
- **Link to Claude (optional):** the app keeps a summary of your training in your own private GitHub repository, so Claude can see your runs and workouts without being told. See below.
- **Finish animation** after every run and workout.

Everything recorded in the app is stored on the phone. If Link to Claude is on, a summary is also kept in your private repository. Use **Log → Copy backup** now and then.

## Log by chat
Tell Claude what you did, for example "I played badminton for an hour" or "ran 3 km in 20 minutes on the treadmill". Claude adds the entry to `inbox.json` in this repository. The app reads that file when it opens and copies new entries into the log on the phone, about a minute after Claude confirms.

`inbox.json` is part of this public repository, so anyone who opens it can read the entries added this way. Each one holds the activity, the date, the duration and the effort, and nothing else.

## Link to Claude
Log by chat sends entries from Claude to the app. Link to Claude does the opposite: after every run, workout or activity, the app saves `vector-log.json` to a private repository of yours, and Claude reads it there.

One-time setup:
1. On GitHub, create a **private** repository named `vector-data`, with a README file.
2. Make a fine-grained personal access token for **only that repository**, with **Contents: Read and write** and nothing else.
3. In Vector, open **Log → Link to Claude**, check the repository name, paste the key, and tap **Link**.

The summary holds distance, time, pace and splits for runs, the sets of each workout, and your other activities. It never holds your route, your sleep or anything from the private section. The key stays on the phone, is not part of the backup, and **Unlink** removes it.

With the link on, Claude can also log your sleep and your morning body check by chat. They go into `inbox.json` in your private repository, never into the public one here. A bedtime alone fills in "Fell asleep" in the sleep form, so you only add when you woke up. A body check you make on the phone always wins over one from chat for the same day.

## Body score
The morning check takes five ratings from 1 to 5, where 5 is always the best: energy, muscles (5 is not sore), mood, stress (5 is relaxed) and appetite. Last night's sleep comes from the sleep log. The score weighs sleep 30%, energy 20%, muscles 15%, mood 15%, stress 10% and appetite 10%, and leaves out anything missing. The optional reaction test, a one-minute version of the psychomotor vigilance test, joins the score once there are 3 earlier tests, and is only ever compared with your own results. 80 and up: go hard. 60 to 79: a normal day. 40 to 59: take it easier. Under 40: rest. Body checks stay on the phone and are never part of the summary for Claude.

## Workouts
| Workout | Type | What it is |
| --- | --- | --- |
| Full body A | Gym | Back squat, bench press, lat pulldown, dumbbell shoulder press, plank |
| Full body B | Gym | Romanian deadlift, leg press, incline dumbbell press, seated cable row, dumbbell curl, side plank |
| Dumbbell full body | Dumbbells | Goblet squat, floor press, one-arm row, Romanian deadlift, shoulder press, plank |
| Runner's legs and core | Bodyweight | Squats, reverse lunges, calf raises, glute bridges, plank, side plank |
| Bodyweight circuit | Timed | 6 moves, 30 s work and 15 s rest, 3 rounds |
| Core 8 | Timed | 6 core moves, 30 s work and 10 s rest, 2 rounds |
| Interval timer | Timer | Your own work and rest seconds for any exercise |

Weights start light (the empty 20 kg bar for squat and bench). After a session where every set reaches its target reps, the app raises the weight for next time. Otherwise it keeps the same weight.

## Versions
- **v0.8** (Dec 2026): Body tab with a daily body score from 0 to 100: a morning check of five ratings, last night's sleep and an optional one-minute reaction test, with advice for training and work, a 14-day chart, your normal and insights. Claude can log the morning check by chat, privately. The Sleep tab is now part of Body, and the Train tab shows today's score.
- **v0.7** (Dec 2026): Sleep by chat: Claude can log your sleep through Link to Claude, kept in your own private repository.
- **v0.6** (Dec 2026): Link to Claude: an optional summary of your training in your own private GitHub repository, so Claude can read your runs and workouts by itself.
- **v0.5** (Nov 2026): Sleep tab with a sleep log, 14-night chart, sleep analysis and research notes. The Train tab shows last night's sleep.
- **v0.4** (Nov 2026): link to the food diary, a PIN-locked private section whose entries stay on the phone, and chat logging switched on.
- **v0.3** (Nov 2026): activity calendar, other sports and activities, runs without GPS, log by chat, and rest advice that counts every kind of exercise.
- **v0.2** (Nov 2026): guided workouts, rest and interval timers, workout log, strength debrief, workout finish animation, sound settings. Charts now show a value when tapped.
- **v0.1** (Nov 2026): first prototype with GPS run tracking, pace dial, run log, debrief and training checklists.
