# Discipline OS — Handoff Brief

## Working rules (from the user, non-negotiable)
- **Ask questions before building. The user decides. Do not assume.** If anything is unclear, ask, even if it takes many questions. The user's motto: "I will spend 2 hours answering your questions rather than 20 hours fixing predictable errors."
- Full control is approved for development and pushing to GitHub (`UDAAI/discipline-os`). Keep commits small and well described, and test before each push.
- After each push, summarise in plain words what changed.

## The app
- A single file: `index.html` (~1750 lines, plain HTML/CSS/JS). Hosted on GitHub Pages at `https://udaai.github.io/discipline-os/`. The user opens it on an iPad from the home screen (Safari, "Add to Home Screen").
- Tabs: Today (time-aware schedule, checklist, score out of 10), Workout (audio trainer with rep counting, timers, rest alerts, quotes), Food (protein tracker), History (streak, week chart, monthly calendar).
- **User data is in the iPad's localStorage under the key `disciplineOS`.** Never change the storage format in a way that loses history or streaks. Migrate safely if the structure must change.
- **Broken images:** `BASE_URL = 'https://udaai.github.io/discipline-os/images/'`, but there is no `images/` folder in the repo, so exercise images fail silently (`onerror` hides them). Ask the user how to fix this.

### Key code locations (approximate line numbers)
- `getWorkoutDayIndex()` (~434): rotates the 7-day plan by calendar date. This is to be replaced.
- `REST_TIMES`, `BILATERAL` (~550): rest times per category, and which moves are done per side.
- Exercise image map (~554–586).
- `WORKOUT_PLANS` (~614): the 7-day split plus `OFFICE MORNING`.
- Exercise library for swaps (~1293).
- `speak()`: the audio trainer.
- Some exercise targets still say "16kg kettlebell". The real kettlebell is **12 kg**.

## Scope of this change
- **Change only the workouts.** Leave the food, score, history, daily schedule and 10:30 PM office prompt as they are.
- **Replace the 7-day split with one fixed full-body session**, done every time the user trains. It comes in two lengths, chosen at session start (confirm with the user):
  - **Normal:** about 35–40 min
  - **Good day:** about 60 min
- **Keep the separate 20-min OFFICE MORNING session unchanged.**
- **Progress by sessions completed, not by calendar weeks.** The user is inconsistent and will miss days, so missed days must not break the plan. Proposed levels (confirm):
  - Sessions 1–10: 2 rounds, 30 s work / 30 s rest
  - Sessions 11–25: 3 rounds, 40 s / 20 s
  - Sessions 26+: 4 rounds, 45 s / 15 s, with harder variations

## About the user
- Sedentary job, 10–12 hours a day at a desk. Lean, with a slight belly.
- Anterior pelvic tilt (APT), general stiffness, and forward head/neck posture.
- **Past shoulder pain** from lifting heavy at the gym with poor form, which kept them out for weeks. Forearms, wrists and shoulders need building up before any load is added.
- Often feels lethargic and wants exercise to bring energy back.
- Goals: be light on the feet, core and stability, mobility, posture.
- The previous version of Discipline OS worked for about 4 weeks before life got in the way.
- Delhi air quality is bad until about March, so there is no outdoor running and everything is indoors. They used to run about 10K, mostly socially.
- Session feel: start slow, but the second or third block must be active to switch the mind on (sessions are often right after waking). It should be a bit exciting, not boring.

## Equipment (nothing more will be bought)
- Kettlebell: **12 kg adjustable (Decathlon multi-weight). Two hands only.** No one-handed moves, no cleans or snatches. Two-handed swings and goblet squats are fine.
- Dumbbells: 2 × 5 kg and 2 × 1.5 kg
- Skipping rope
- A step-like object
- Tennis ball
- Maroon open Pilates/resistance band. Blue and yellow loop bands were mentioned in an earlier plan; confirm the user still has them.
- Door-frame pull-up bar (confirmed still available)

## Agreed session structure (Normal version)
1. **Wake-up mobility (5 min, slow):** cat-cow, chin tucks, wrist circles, hip circles, world's greatest stretch
2. **Rope switch-on (3 min):** 3 × 45 s skipping / 15 s rest
3. **Shoulder, neck and wrist prehab (6 min, light):** band pull-aparts, band external rotations (maroon band), wall angels, wrist curls and reverse wrist curls (1.5 kg), scapular pulls on the bar
4. **Strength circuit (about 14 min, rounds set by level):** two-handed KB swing (12 kg), goblet squat (12 kg), push-ups with hands on the step (progress to the floor), one-arm dumbbell row (5 kg), step-ups, negative pull-ups, suitcase carry (**5 kg dumbbell**, not the kettlebell)
5. **Footwork finisher (3 min):** pogo hops, quick toe taps on the step, lateral line hops
6. **Core and APT (4 min):** dead bug, side plank, bird dog
7. **Stretch (5 min):** tennis ball under the feet and on the upper back, hip flexor stretch, hamstring stretch with the band, doorway chest stretch, gentle neck stretch

**The Good day version adds:** 2 more rope rounds, one extra strength round, prone Y-T-W raises (1.5 kg), a farmer carry (5 kg dumbbells), and a 10-min stretch including pigeon pose and a dead hang.

## Shoulder safety rules
- **Overhead pressing is paused** (left shoulder clicks overhead, no pain). It is not in the daily session. After 15 sessions the Workout tab shows an overhead retest card (no weight, 5 slow reps). Only a "smooth" answer adds the 1.5 kg light press back (`state.overheadOk`); "still clicks" or "pain" re-asks after 10 more sessions. Overhead moves in the swap pool are labelled paused. Extra shoulder-blade/upper-back work replaces it: wall angels, scapular push-ups, band pull-aparts, tennis-ball release on the wall.
- The prehab block always comes before strength work.
- Increase load only when form is clean.
- If pain is reported, swap out pushing and hanging moves for that session and suggest seeing a physio if it persists.

## Open questions: ask the user before building
1. **Form and posture features.** Offered options (the user has not chosen yet):
   - Spoken form cues before and during each exercise
   - Form cards with an image and a "do / don't" list
   - Record-and-review using the iPad camera
   - A shoulder pain check-in after prehab that auto-swaps moves
   - A posture photo every 10 sessions, compared side by side
   - Live AI pose detection (a bigger build; suggested for later)
2. How should Normal vs Good day be chosen: a toggle at session start, or something else?
3. Confirm the progression thresholds above, and when to reintroduce overhead pressing.
4. How to fix the missing exercise images.
5. Should the old 7-day split be kept anywhere (for example, in the swap library) or removed?
6. How should the session count be shown in the app (on the Today tab, or the Workout tab)?
