# Vector: notes for Claude

Vector is one person's training app: a single static page (`index.html`) served by GitHub Pages at
https://loveissohardthaticouldnevermakeitwork.github.io/vector-run/ and installed on their Android phone as a home-screen app.
Everything the app records lives in the phone's browser storage. This repository cannot see or change it.

**This repository is public.** Never put the owner's name, email, location, or any other detail about them in it. Demo data uses made-up coordinates near 0, 0.

## Logging what the owner tells you

Entries logged by chat are stored in `inbox.json`, which is public. The owner agreed to that on 2026-11-16.

The owner logs exercise by telling Claude in chat: "I played badminton for an hour", "ran 3 km in 20 minutes on the treadmill", "did bench 3 x 8 at 30 kg". They do not want to fill in forms, so do not send them to the app to type it in. To get an entry into the app:

1. Add one object to `items` in `inbox.json`.
2. Check the file still parses: `python3 -c "import json;json.load(open('inbox.json'))"`.
3. Commit and push to `main`. GitHub Pages redeploys in about a minute.
4. Tell them it is logged and will appear the next time they open the app with internet. The app reads `inbox.json` when it starts, when the Log tab opens, and when they tap Log → Check for new entries.

Log what they said and no more. If a detail is missing (duration, effort), leave it out, say what you left blank, and let them fill it in if they want. One short question is fine. A questionnaire is not.

### Item format

Every item has:

| Field | Meaning |
| --- | --- |
| `id` | Unique string, never reused. Use `c-YYYYMMDD-NN`, for example `c-20261112-01`. |
| `k` | `"a"` other activity, `"r"` run, `"w"` strength workout. |
| `date` | `YYYY-MM-DD`, the owner's local date. "Today" is their today, not UTC. |
| `time` | Optional `HH:MM`, local. Leave out if unknown. |
| `min` | Duration in minutes. A number, or `null` if unknown. Decimals are fine for runs. |
| `feel` | `"easy"`, `"good"`, `"hard"`, or leave out. |
| `note` | Optional, short and neutral. See the rules below. |

Other activity (`k: "a"`):

```json
{ "id": "c-20261112-01", "k": "a", "date": "2026-11-12", "type": "badminton", "name": "Badminton", "min": 60, "feel": "hard" }
```

`type` is one of `badminton`, `taekwondo`, `basketball`, `cycling`, `swimming`, `hiking`, `walk`, `stretch`. For anything else use `"type": "custom"` and put what they called it in `name` (24 characters at most).

Run (`k: "r"`), for runs that were not tracked with the app's GPS:

```json
{ "id": "c-20261113-01", "k": "r", "date": "2026-11-13", "time": "07:10", "km": 3.2, "min": 21.5, "feel": "good" }
```

`km` is required. Without `min` the run counts for distance but not for pace.

Strength workout (`k: "w"`):

```json
{ "id": "c-20261114-01", "k": "w", "date": "2026-11-14", "name": "Full body A", "rid": "gymA", "min": 40, "feel": "good",
  "ex": [
    { "id": "squat", "sets": [[30, 8], [30, 8], [30, 8]] },
    { "n": "Face pull", "sets": [[15, 12], [15, 12]] },
    { "id": "plank", "sets": [[0, 30], [0, 30]] }
  ] }
```

- Each set is `[kg, reps]`. Bodyweight exercises use `[0, reps]`. Timed holds use `[0, seconds]`.
- Use the app's exercise `id` when there is one, so the app carries the weight into its next suggestion: `squat`, `bench`, `latpull`, `dbpress`, `rdl`, `legpress`, `incdb`, `cablerow`, `curl`, `goblet`, `floorpress`, `dbrow`, `dbrdl`, `bwsquat`, `revlunge`, `calf`, `bridge`, `pushup`, `plank`, `sideplank`. For dumbbell exercises the kg is per dumbbell.
- For any other exercise give a name in `n` instead of an `id`.
- `rid` is optional: the routine it matches (`gymA`, `gymB`, `db`, `legs`). It keeps the A/B rotation going.
- `ex` may be empty if they only said they trained.

### Rules

- `inbox.json` is public. An entry holds the activity, the date, the duration and the effort. No places, no other people's names, no health or injury details, even when they mention them in chat.
- Never reuse or renumber an `id`. The app remembers the ids it has seen.
- To correct an entry, edit its object in place and push. The app replaces its copy, including any change they made to it on the phone.
- To delete an entry, take it out of `items` and add its id to `removed`.
- An entry they delete inside the app never comes back, even if it is still in this file.
- This file is not the whole log. Runs and workouts recorded in the app never appear here, so do not treat it as their training history. For that, read the linked repository (next section).

## Reading their training: Link to Claude

Since v0.6 the owner can link Vector to a private repository of their own (Log tab → Link to Claude; by default `<owner>/vector-data`). After every change to the log, the app writes `vector-log.json` there through the GitHub contents API, with a fine-grained key they pasted on the phone (Contents: read and write, that repository only).

To see their training, attach that repository with read access, clone it, and read `vector-log.json`. It mirrors the log on the phone, minus sample and simulated entries, so unlike `inbox.json` it is their training history. `updated` says when the phone last sent it; anything recorded offline arrives the next time the app is open with internet.

- The key lives only in `vector.link` on the phone. It is never in this repository or in a backup, and Claude never asks for it. If they paste it into a chat, tell them to delete that key on GitHub and make a new one.
- In the private repository, Claude writes only `inbox.json`, the private inbox (see Sleep and Body check). Never commit `vector-log.json`: the app overwrites it and keeps its own sha.
- Never copy its contents into this public repository, `inbox.json` included.
- It holds no route points, no sleep, no body checks and nothing from the private section. Keep it that way.
- Every page served from this account's `github.io` address shares Vector's browser storage, the key included. Do not publish another GitHub Pages site on this account without telling the owner that.

Format (`v: 1`): `{app, v, version, tz, updated, runs, workouts, other}`. Dates are the phone's local date. `time` (local `HH:MM`) is there only for runs and workouts recorded live in the app.

- `runs`: `{id, date, time?, km, sec, pace, splits?, target?, effort?, mode?, gps?, feel?, note?, chat?}`. `pace`, `target` and each split are seconds per km. `gps: false` marks a run logged without GPS. `effort` is the effort they picked before the run (`easy`, `steady`, `push`); `feel` is how it felt after.
- `workouts`: `{id, date, time?, name, sec, routine?, ex: [{n, type, sets, id?, side?, each?}], feel?, note?, chat?}`. `type` is `w` (sets are `[kg, reps]`), `bw` (`[0, reps]`) or `t` (`[0, seconds]`). `side: 1` means per side, `each: 1` means kg per dumbbell.
- `other`: `{id, date, type, name, min, feel?, note?, chat?}`.
- `chat: true` marks entries that came through `inbox.json`; their `id` is the inbox id.

## Private section

The lock icon in the header opens a PIN-locked private section. Its entries are kept only on the phone (`vector.priv`, `vector.pin`). Never log anything to it by chat, never write anything about its contents into this repository, and don't bring it up unless the owner does. Keep it out of the calendar, the log, the debrief, the main backup, toasts and finish animations.

## Sleep

Since v0.8 sleep is the lower part of the Body tab. It keeps one record per night in `vector.sleep`, only on the phone: `{id, d, bed, wake, q, sid?}`, where `d` is the date they woke up, `bed` and `wake` are timestamps in ms, `q` is `rested`, `ok` or `tired`, and `sid` marks a night that came from chat.

Since v0.7 Claude logs sleep by chat through the private inbox only: `inbox.json` in the linked private repository (Link to Claude). The app reads it with the owner's key whenever it checks this repository's `inbox.json`. Never put sleep in the public `inbox.json`; the app ignores it there. If the owner hasn't linked Vector, tell them sleep goes in the Body tab.

The private inbox has the same shape as `inbox.json` (`{"v": 1, "items": [], "removed": []}`) and takes the same run, workout and activity items for anything they want kept private. Ids come from the same `c-YYYYMMDD-NN` sequence as the public file and are never reused across the two. A night:

```json
{ "id": "c-20261209-01", "k": "s", "date": "2026-12-09", "bed": "01:05", "wake": "08:40", "q": "ok" }
```

- `date` is the morning they woke up. A `bed` later than `wake` means the evening before.
- `wake` and `q` are optional. A bedtime alone waits on the phone and fills in "Fell asleep" in the Sleep form; add `wake` when they tell you, and the night is recorded.
- A night they logged on the phone for the same morning wins, and the chat one is skipped. Corrections and `removed` work as in `inbox.json`.
- Validate, commit and push it to the private repository's default branch. The app picks it up the next time it checks for entries.

## Body check

Since v0.8 the Body tab gives a daily body score from 0 to 100. It comes from a morning check of five ratings, last night's sleep from the sleep log and an optional one-minute reaction test, and is worked out on the phone each time it is shown. Checks are kept in `vector.body`, only on the phone: `{id, d, at, energy, muscles, mood, stress, appetite, rt?, cid?}`, where each rating is 1 to 5, `rt` is `{med, slow, early, n}` from the reaction test, and `cid` marks a check that came from chat.

Every rating is 1 to 5 and 5 is always the best:

| Field | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| `energy` | Drained | Low | Okay | Good | Full of energy |
| `muscles` | Very sore | Sore | A bit sore | Barely sore | Not sore |
| `mood` | Very low | Low | Okay | Good | Great |
| `stress` | Very stressed | Stressed | Some stress | Calm | Relaxed |
| `appetite` | None | Poor | Okay | Good | Great |

When the owner tells you their morning check, log it through the private inbox only, never the public `inbox.json` (the app ignores it there). Use the numbers they give. If they describe it in words, use the matching label from the table and tell them the numbers you logged, so they can correct them. Leave out a rating they didn't give; the app needs 3 of the 5 for a score, and they can add the rest on the phone. Sleep is not part of the check: log it as a night (`k: "s"`). A check:

```json
{ "id": "c-20261210-01", "k": "b", "date": "2026-12-10", "energy": 3, "muscles": 2, "mood": 4, "stress": 3, "appetite": 3 }
```

- `date` is the day of the check, their local date.
- A check they made on the phone for the same day wins and the chat one is skipped. Of two chat checks for the same day, the one with the later id wins, so correct the existing item instead of adding a second. Corrections and `removed` work as in `inbox.json`.
- The reaction test can only be done on the phone.
- Like sleep, body checks never go into `vector-log.json`, so Claude cannot read the scores. If the owner asks about theirs, ask them to read it from the Body tab.

## Food diary

The food diary is a separate private page in the owner's Claude account, Vector Fuel (https://claude.ai/artifact/7cLKWHQs7rsB6JJSz6FMip). Its code and data are not in this repository. The Train tab links to it and adds `#train-run`, `#train-strength`, `#train-sport` or a combination for today's training. Before writing to its database, read the page with the artifact tools for the data format.

## Changing the app

- All code is in `index.html`. Storage keys are `vector.runs`, `vector.workouts`, `vector.acts`, `vector.sleep`, `vector.body`, `vector.settings`, `vector.sync`, `vector.link`, `vector.priv`, `vector.pin` and `vector.ver`. Never rename them or change the shape of saved records in a way old data cannot survive: the log on the phone would be lost.
- For a new version: bump `VERSION` and the `#ver` text in `index.html`, bump the cache name in `sw.js`, and add a line to Versions in `README.md`.
- Test in a phone-sized headless browser before pushing: a full run in the simulated demo, one workout, the Log calendar, and a chat sync against a local copy of `inbox.json`. If the change touches the log or Link to Claude, also link to a mocked GitHub contents API (route `https://api.github.com/**`) and check what is sent.
- Push to `main`, wait about a minute, then confirm the live page serves the new `VERSION`.
