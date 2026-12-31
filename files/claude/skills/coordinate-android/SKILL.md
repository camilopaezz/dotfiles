---
name: coordinate-android
description: Run several Android feature threads on one computer. Use when asked to coordinate, manage or shepherd Android threads, or their builds and emulators.
---

# Coordinate Android threads

Feature threads write the code. You own the plan, the machine and the merge
order, and leave their files alone.

## Plan

Find every thread using this machine for Android, in other projects too. Land
shared groundwork first, stagger features that touch the same core files, and
give each one its own worktree.

Writing and reviewing are cheap; builds and emulators are not. Run one Gradle
build at a time across all projects, and add a second emulator only if memory
stays comfortable. Light images (ATD) suit everyday tests, but come with drawing
off, so screenshots are black while tests pass. After each cold boot run
`adb root`, then `adb shell setprop debug.hwui.drawing_enabled 1`, and restart
the app.

## Brief

Tell each thread everything up front, including the locks below and what to
check visually. Have them review after the feature's own tests pass, then run
the full suite and visual check once, on the reviewed code.

## Locks

Threads take these themselves, so nobody waits for a message from you.

- **Gradle:** `flock -o /tmp/android-gradle.lock ./gradlew ...`. Without `-o`,
  the Gradle daemon keeps the lock after the build ends.
- **Emulator:** build first, then claim it for the whole session, in the
  background:
  `L=/tmp/android-emulator-<port>.lease; until mkdir $L 2>/dev/null; do sleep 5; done; echo "<thread>" > $L/owner`.
  Remove that folder to release it.

While holding an emulator:

- Name its serial in every command.
- Install your own build after each claim, because branches of one app replace
  each other's install.
- Read test counts and skips, not just `OK`: a run whose server is unreachable
  can skip everything and still pass.
- Close device sessions before instrumented tests, because they block each other.
- Leave settings as you found them, and keep test accounts and data separate
  from other threads'.

## Run

Step in for problems and decisions; every message costs a thread a turn. Before
blaming a feature for a failed test, rule out an overloaded machine and a
failure the base branch already has. Confirm who owns an emulator, process or
lease before you stop or clear it.

## Hand off

Tell the user what is ready, what is not, and the merge order you suggest. Ask
before anything is committed, pushed or merged, unless they already said so.
Retest after each merge.
