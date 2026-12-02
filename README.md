# Ride Timer

A phone web app that shows the weekly training plan and runs the cycling intervals as a voice-guided timer. It's plain HTML, CSS and JavaScript with no build step and no backend, hosted on GitHub Pages from the root of `main`.

## Using it

1. Open the site in Safari on the iPhone and add it to the home screen (Share, then Add to Home Screen).
2. In **Settings**, set the plan start date and FTP, then import the plan JSON. You can paste it or pick a `.json` file.
3. The **Week** view opens on the current week, with today's ride in the big card. Tap another ride (in the list or the day strip) to put it in the card, or tap the week title to jump to any week. **Details** shows the steps and copies the Strava title and description; **Start ride** runs the timer.
4. **Overview** shows the plan's totals with what is left from today on, and each stage's hours and weekly pattern (tap a stage to open it).

The plan, start date, FTP, the last FTP changes, voice setting and skip marks are stored only on the device. No training plan is committed to this repository. FTP changes made on the same day count as one change in the history.

Outdoor rides (`"outdoor": true`) are spoken and described by heart rate and effort only. If an outdoor step also lists `wattsLow`/`wattsHigh` (at the plan's `ftpReference`), the timer and workout screens show those watts, scaled to your FTP, for days the ride moves onto the trainer. They are never spoken.

## How it works

- **Voice:** cues are recorded clips played through Web Audio. The whole ride's cues are scheduled ahead of time on the audio clock, so they keep playing with the screen locked and the silent switch on. Phase 1 showed that built-in speech synthesis does not. Each cue is built from short phrases ("Rep 2 of 2.", "205 watts", "12 minutes"), so any FTP works. A phrase with no clip falls back to built-in speech. By default the audio session is `playback`, which works with the silent switch on but pauses other apps' music. **Settings, Play over music** switches it to `ambient`: Apple Music keeps playing under the cues (iOS gives web apps no way to lower, or "duck", other audio), but the ringer switch must be on and the near-silent keep-alive loop is not played. If iOS stops the audio (another app plays sound, or the app is left), the timer shows a yellow banner and the next tap anywhere restarts the voice.
- **Ride state:** the running ride (which ride, start time, pauses, FTP) is saved on every start, pause and resume. If iOS drops the page while it is in the background, reopening it goes straight back to the timer at the right time; a tap turns the voice back on.
- **Timing:** everything is computed from `Date.now()`. Timers only decide when to look at the clock.
- **Keep awake:** Screen Wake Lock API, with a hidden looping video as a fallback, plus a near-silent audio loop that keeps iOS treating the page as playing audio.
- **Offline:** `sw.js` caches the app and every clip. Bump `VERSION` in `sw.js` with every change; phones pick up the new version the next time the app opens, and never in the middle of a ride.
- **Openers:** `cue: "short"` steps before the first main interval (warm-up openers) get the full cues, like the main intervals. A `short` step later in a ride still gets only "Go" and "Ease".
- **Test rides:** rides whose `workoutCode` is `T`, `B` or `M` (optionally followed by digits, such as `T30`) get the plain test countdown. `V30` gets the 30/15 "Go" and "Ease" cues.

## Files

- `index.html`, `style.css`, `js/app.js`: the screens (laid out for an iPhone 13, 390 x 844 points).
- `js/plan.js`: plan validation, FTP scaling, calendar math and the Strava description.
- `js/cues.js`: the voice cue rules and the list of every phrase that needs a clip.
- `js/audio.js`: clip playback and screen wake.
- `clips/`: recorded phrases and `manifest.json`, spoken by the Piper "Ryan" voice (licensed CC BY-NC-SA 4.0, personal non-commercial use). Regenerate them with `node tools/make-clips.mjs`; the script's header says how to get the voice. Rerun it whenever you add a phrase to `vocabulary()` in `js/cues.js`.
- `test/run.mjs`: run `node test/run.mjs` to check the plan, description and cue rules against the spec's examples.

## Phase 1 results (Oct 18, 2026)

Tested on an iPhone with iOS 18.7, using earbuds.

- **Recorded clips:** all six checks passed, in Safari and from the home screen, including the locked screen, the silent switch and the pocket test. Screen wake also worked from the home screen.
- **Built-in speech:** failed with the silent switch on, even with the audio session set to playback.
