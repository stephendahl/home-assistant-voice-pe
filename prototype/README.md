# Voice PE timer speech prototype

This is an experimental, opt-in change, not a deployment-ready firmware image.
To try it, set the `timer_tts_alternating` substitution to `"true"`, and import
[voice-timer-announcement.yaml](voice-timer-announcement.yaml) with your own
entity IDs in place of `YOUR_DEVICE`.

The firmware pauses the timer ringtone when speech starts, then resumes it after
the voice assistant finishes or a 45-second timeout. The accompanying Home
Assistant automation announces the timer name and its original duration once;
the ringtone continues afterward until dismissed.

The automation targets one Voice PE. Its queued runs reject a ring
session that started more than three seconds after the timer finished, but a
stop and restart within that window can still be mistaken for the same session.
Overlapping timers, delayed switch updates, failures, and regular assistant
speech while ringing need testing. The stop and speech player commands are
asynchronous, and the 45-second timeout can interrupt unusually long speech.

On 2026-12-31, a test build based on 26.12.3 was flashed temporarily. A repeated
named timer and an unnamed timer both announced correctly
and resumed ringing; dismissal during speech remained off beyond the watchdog
interval. An earlier named run stopped ringing unexpectedly. Overlapping timers,
playback failures, and the cause of the earlier stop still need investigation.
