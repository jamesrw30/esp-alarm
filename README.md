# esp-alarm

Software updates for a home alarm companion box.

Update files are attached to the [releases](../../releases) on this page. The
box checks each file against the long code (SHA-256) listed with it before
installing it, and goes back to the old version if the new one doesn't work.
There is no source code here.

## What changed in each version

Newest first. Send `/status` to the bot to see which version the box has.

### v0.1.6 (24 December 2026)

The latest update file.

- `/log` sends one file with everything needed to find a fault from afar: status,
  network, settings, events and the log. It has no PIN or passwords in it.
- The log now survives a crash or restart (not a power cut).
- After a crash, the box records what went wrong and where.
- Restarts show their time in the history, instead of "boot+0s".

### v0.1.5 (24 December 2026)

- `/update` on its own finds the newest version, so there's nothing to copy.
  Links from anywhere but the alarm's own updates page are refused.
- An alarm is repeated every minute, up to 10 times, until someone taps
  "Seen it".
- After an alarm has been turned off, Status and Arm say it needs resetting at
  the keypad. Before, they said it was still going off, or something was open.
- Status no longer says "something's open" while the alarm is on, and shows no
  panel readings when it can't see the alarm.
- Easy PINs such as 1234 are refused.
- On the setup page, adding a person takes a second tap instead of a pop-up,
  which some phones block.

### v0.1.4 (24 December 2026)

Put on by cable, so there is no update file for it.

- When a loose wire is fixed, the box says how the alarm stands now. Before, an
  alarm or power cut that began while the wire was off was never mentioned.
- More replies in plain English.

### v0.1.3 (24 December 2026)

Put on by cable, so there is no update file for it.

- The replies after changing a setting are in plain English.
- The PIN can be removed with a cable plugged into the box. It can't be removed
  from Telegram.

### v0.1.2 (24 December 2026)

- The bot's messages are rewritten in plain English.
- The bot tells you when it has dropped your last request because you sent
  something else instead of the PIN or code.
- When updating, it says it will tell you once the new version is working.

### v0.1.1 (24 December 2026)

A test only, since removed: built to fail on purpose, to check that the box
goes back to the old version by itself. It did.

### v0.1.0 (24 December 2026)

The first version.

- Telegram messages when the alarm goes off, is armed or disarmed, is tampered
  with or loses power.
- Arm and disarm from the phone, with a PIN or an authenticator app.
- A setup page on the box, where people are added by tapping their name.
- A warning if the box can't see the alarm, such as a loose wire.
- Network cable, with Wi-Fi as the backup.
- Updates over the internet, which undo themselves if the new version fails.
- An optional Healthchecks.io check-in.
