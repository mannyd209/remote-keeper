# Changelog

## 0.3.16

- Fixes plan usage and reset times with Claude 19.39 and later: Claude's menu-bar menu now opens in a window that starts above the top of the screen, and Remote Keeper looked for the menu at a point that ended up off-screen, so reset times and limits only the menu shows stopped updating on your phone. It now looks for the menu further down as well.
- Clearer, neutral wording in alerts and setup: they say "desktop app".

## 0.3.15

- Fixes reconnecting right after Claude restarts or updates (including Install Now from your phone): every session could fail with "Claude's message box didn't get focus". Claude only describes what's in its window to other apps after it's asked, and it starts over each time it's asked. Remote Keeper asked on every check, several times a second, so a freshly started Claude never finished and no message box was found for as long as Remote Keeper kept looking. It now asks once per Claude start (and again only if nothing shows up for a while), and gives a freshly started Claude up to 45 seconds on the first look. Measured: the message box shows up about 2 to 4 seconds after asking once; with the old repeated asking it never did.
- Quieter log: "no message box found yet" is written at most every 10 seconds while waiting, not on every check.

## 0.3.14

- Exact reset times: Claude's menu-bar menu only shows rounded times ("Resets 2h"), so the 5-hour reset on your phone could be off by 20 minutes or more. Remote Keeper now also reads Claude's usage popup (the Usage button under the message box), which shows the exact times ("Resets at 10:40 PM", "Resets Wed 6:00 PM"), opening and closing it through Accessibility. Same rules as the menu: only when you open or refresh the iPhone app, the reading is missing, over an hour old or past a reset, and nobody has used the Mac for a minute. Your keyboard focus goes back where it was. The last reading is saved (claude-usage-popup.json in Remote Keeper's folder).

## 0.3.13

- Reconnects with Claude's own Remote Control switch: Claude 4.23 and later show a Remote Control switch next to each session's message box. For a session Claude is running, Remote Keeper now presses that switch instead of typing /remote-control (under a second). Sessions Claude hasn't started since it opened can't take the switch, so they still get the one short wake message (about a second and a half). Older Claude versions get /remote-control typed, as before.
- Fixes reconnecting right after a Claude update: Remote Keeper only looked for the message box in the window Claude reported as focused, which right after an update isn't always the one showing the session, so every session failed with "no message box". It now looks in all of Claude's windows.

## 0.3.12

- Fresh usage even when you're away from the Mac: Claude only checks your plan usage on its own while someone is using the Mac (and stops a day after its menu-bar icon was last opened), so your phone could show a reading from hours ago. Now, when you open or refresh the iPhone app and the reading is over 10 minutes old, Remote Keeper right-clicks Claude's menu-bar icon, which makes Claude check right away, and closes the menu again. Only when nobody has used the Mac for a minute and the screen isn't locked, at most every 5 minutes, and the pointer goes back where it was.
- Exact reset times: while that menu is open, Remote Keeper reads the reset times Claude shows there ("Resets 4h") and uses them to correct its own estimates. Limits only the menu shows, like Weekly · Fable, now reach your phone too. The last menu reading is saved (claude-menu-usage.json in Remote Keeper's folder), so the reset times survive a restart of Remote Keeper.
- Claude updates from your phone: when Claude has downloaded an update, your phone says so, and Restart Claude (also in the computer's ••• menu) quits Claude, which installs it, opens it again and reconnects all your chosen sessions, like Reconnect All. It won't restart while a session is in the middle of a reply. Your phone also gets Claude's version and its Claude Code version, for the What's New list.
- An alert on your phone when Claude has an update ready (once per version), with Install Now right in the notification.
- Scheduled-task runs (sessions Claude starts by itself for a scheduled task) no longer show up as new sessions, set off new-session alerts, or appear in Choose Sessions. Remote Control doesn't reach them anyway.
- Jump straight into a session: your phone now gets each session's claude.ai session id (the one Claude saves once Remote Control has connected it), so the iPhone app can open that exact session in the Claude app with one tap. Read-only, from Claude's own session files.

## 0.3.11

- Much faster Reconnect All: sessions Claude hasn't started since a restart now get their wake message and Remote Keeper moves straight on to the next one, while Claude turns Remote Control back on by itself (about a second each). It confirms each one from Claude's log and gives any stragglers a second try at the end. About 1–2 seconds per session instead of 10–15.
- Reconnects in the order your phone sends (set it with Reorder Sessions in the iPhone app 1.2), so your most important sessions come back first.
- Instant updates: your phone hears right away when Claude opens or quits, or a session's Remote Control changes, instead of waiting up to a minute.
- Shows Claude's plan usage on your phone (iPhone app 1.2): the 5-hour and weekly limits from the reading Claude last saved on the Mac, with estimated reset times. Read-only, from Claude's own usage file.
- Presses Escape before Return, so Claude's command menu can't rewrite what was typed. Reads only the new part of Claude's log on each check, so watching more often costs less.

## 0.3.10

- Reconnect All right after a Claude restart no longer leaves one behind: a session that fails only because Claude wasn't ready yet (no message box, or Claude didn't switch to it) is tried once more after the others, before your phone hears it failed.
- More patience after a restart: waits until Claude has been open a minute, and gives a session Claude just loaded longer to show its message box.
- If a session's message box holds only Remote Keeper's own leftover text (its /remote-control command or wake message), it clears it and carries on. Anything else in the box still means nothing is typed.

## 0.3.9

- Never types into the wrong place. Right before typing anything, Remote Keeper now checks that Claude is actually showing the session it's reconnecting, that the session's message box is empty, and that nobody is using the Mac. If any of those isn't true, nothing is typed and your phone says why. (Before, if Claude stayed on another session, the reconnect could be typed into that session, mixed into whatever you were writing.)
- Fixes long waits after a Claude restart: opening a session counted as "in the middle of a reply," so Reconnect could wait 2 minutes per session for nothing. Only a sent message counts now.
- Waits for Claude to finish starting up before reconnecting, so the first reconnect after a restart no longer fails with "message box didn't get focus."

## 0.3.8

- Never types into a session that's replying: if you tap Reconnect while a session is in the middle of a turn, Remote Keeper waits up to 2 minutes for the turn to finish before running /remote-control (finishing a turn often reconnects it by itself). If it's still busy after that, nothing is typed and your phone says to try again once it's done. Thanks to u/akhi1uuu on Reddit for spotting this.

## 0.3.7

- New sessions show up on your phone: when you start a Claude Code session on your Mac, the iPhone app and the web app show it under "New on your Mac" with one tap to add it. Not Now hides it.
- Renamed sessions update on your phone within seconds.
- Optional alert for new sessions in the iPhone app (1.1: Settings → Notifications → New Sessions). Off by default.
- Memory checked: a 4,000-check soak test (about 11 hours) stayed flat at about 20 MB.

## 0.3.6

- Fixes a memory leak: the restart watcher never freed what it read, so it could grow until macOS closed it for low memory. It now stays around 20 MB and only re-reads session files that changed.
- Stays running: it runs as a login item that macOS restarts within seconds if it's ever closed by the system or crashes. Quit from the menu still closes it.
- Offline alert: if Remote Keeper on your Mac goes quiet for 5 minutes without sleeping or being quit, your phone gets "Remote Keeper is offline on your Mac".
- If it ever goes over 400 MB it restarts itself, and the log notes when a previous run stopped unexpectedly.

## 0.3.5

- No limit on how many sessions a computer keeps connected (the web app still lets you choose 10 per computer; the upcoming iPhone app, any number). Reconnect All handles up to 50 at a time.

## 0.3.4

- Update notifications: when a new Remote Keeper is out, your Mac sends your phone one notification for that version, and the web app shows a banner at the top. Tap it to update that Mac. It shows Updating… until the Mac is back on the new version.
- Checks for updates every 4 hours.

## 0.3.3

- Reconnecting works when Claude isn't in front: Remote Keeper brings Claude forward through macOS and focuses the session's message box itself (it used to stop with "message box didn't get focus").
- Reconnects sessions Claude isn't currently running: /remote-control only works on a running session, so Remote Keeper first starts it with one short message, then turns Remote Control on.
- Logs to ~/Library/Logs/Remote Keeper.log.

## 0.3.2

- Update from your phone: the web app shows each Mac's version, and an Update button when a new release is out. The Mac installs it only if it's signed by MannyD Labs and notarized.
- Web app: rename a computer and label it Work, Personal or Hobby (kept on your phone); full computer names; an About section with support, GitHub and Buy me a coffee links.

## 0.3.1

- Knows each session's real Remote Control state (Claude's per-session switch and its log), instead of guessing from the last restart. A session you switch off by hand now shows as off.
- Alerts when any of your chosen sessions goes off, for any reason: Claude restarted or quit, or a session's Remote Control was switched off. The alert updates the app badge.
- Reconnects with Claude's own /remote-control command, which uses no Claude usage and also works for sessions that were switched off. Falls back to the short message if needed.

## 0.3.0 (first public release)

- Remote Keeper for Mac: menu bar app with a QR setup window, an Allow Typing step, and a settings popup with buttons that open the exact place in System Settings (Accessibility, Login Items) or Claude's settings.
- Phone web app: your chosen sessions (up to 10 per computer), Reconnect and Reconnect All, restart alerts, an app badge with the number of offline sessions, several computers, and an Add to Home Screen arrow that adapts to your browser.
- End-to-end encrypted relay; official builds only.
- Updates from GitHub Releases, installed only when signed by MannyD Labs and notarized by Apple.
