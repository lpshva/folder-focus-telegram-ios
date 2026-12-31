# Folder Focus for Telegram iOS

Working hours for chat folders. Outside a folder's working hours its chats arrive silently, their unread badges turn
gray, and they are left out of the Chats tab total and the app icon badge. The folder's tab shows a moon, and one line
above the chats says until when it is quiet. People on the Always Allow list stay blue, stay counted and still get
through, and one tap on that line brings the folder back for an hour before the schedule takes over again.

Demo video: [`folder-focus-telegram-ios-demo.mp4`](folder-focus-telegram-ios-demo.mp4) (27 s, loops).

https://github.com/user-attachments/assets/4393b273-25fd-47ce-b0fb-be21a806bc4b

| | | | |
|---|---|---|---|
| ![12 unread](screenshots/1-unread-12.png) | ![Folder menu](screenshots/2-folder-menu.png) | ![Working hours](screenshots/3-working-hours.png) | ![Quiet folder: gray badges, no total](screenshots/4-quiet-folder.png) |
| ![Always Allow](screenshots/5-always-allow.png) | ![An exception gets through](screenshots/6-exception-gets-through.png) | ![Unmuted for an hour](screenshots/7-unmuted-for-an-hour.png) | |

> **Preview.** The 27.4-second film and the seven stills were captured in the offline simulator build of v4.
> What they show has not changed since. People and chats are fictional, incoming messages are scripted and the
> clock starts on Friday at 19:30. The video cuts pauses and speeds up some gestures. Live push delivery is untested.

## How you use it

1. Long-press a folder tab and choose **Folder Focus** (next to Mute All).
2. Switch it on and pick the working days, the hours (From / To) and the time zone. The default is Monday to Friday,
   10:00 to 19:00, in the device's time zone.
3. Optionally add people to **Always Allow**. Their direct chats notify during the quiet hours of every folder.

While a folder is quiet:

- the tab shows a moon, and a panel above the chats says **Quiet until Mon 10:00**;
- the foreground app suppresses banners and sounds for quiet chats. The extension requests passive push delivery without sound.
- the unread badges of its chats are gray in the chat list and in search, as for muted chats, and are not counted on the Chats tab, the app icon or a
  chat's Back button; nothing is marked as read;
- chats of people on Always Allow stay blue and counted, and the tab shows how many of them are unread next to the moon;
- tapping the panel unmutes the folder for one hour (**Notifications on until 20:00**); tapping again resumes the
  quiet hours.

When the quiet hours end, or while the folder is unmuted, everything looks and counts as before. Chats you muted
yourself stay muted; during quiet hours a mention in one of them is silent too. Folder Focus is about messages: calls and
story notifications work as they always did.

A chat that is in several folders is quiet while any one of them is, also if another one was unmuted for an hour. A folder
that is locked because Premium ended keeps its schedule; Folder Focus stays in its menu.

## How it works

- **`submodules/FolderFocus`** (new, no dependencies). The schedule engine: a pure function of the config and the
  time that says whether a folder is in working or quiet hours, when that next changes, and what the panel should
  say. It handles days that wrap past midnight, time zones and daylight-saving changes, and the one-hour override.
  It also holds the counting rule for quiet chats. 40 unit tests.
- **Storage** (`TelegramUIPreferences`). `FolderFocusSettings` keeps one schedule per folder and the global Always
  Allow list in the account's local preferences (a new `ApplicationSpecificPreferencesKeys.folderFocus` entry).
  Schedules of folders deleted here or on another device are pruned. A clock signal fires at each schedule edge
  (within a second), so the UI flips at 19:00 without polling. It is set to the wall clock, so time the phone spends
  asleep counts.
- **Pushes** (`Telegram/NotificationService`). The notification service extension already opens the account's
  Postbox. It now also reads the Folder Focus settings and the chat folders, and if the push's chat is in a quiet
  folder (and not on Always Allow) it delivers the notification with no sound and the `.passive` interruption
  level. iOS controls presentation. If processing times out before the chat is matched, the extension may
  deliver provisional or original content. The computed badge excludes quiet chats using the same rule as the app.
- **Unread counts** (`FolderFocusShared.swift`, `RenderedTotalUnreadCount.swift`, Postbox). See
  [What the counting costs](#what-the-counting-costs).
- **In-app notifications** (`ApplicationContext`). In-app banners and sounds for chats in a quiet folder are
  suppressed by the same rule. Of messages that arrive together the quiet ones are taken out first; the app then announces
  the last one left.
- **UI** (`ChatListUI`, `ChatListV2Screen`, `HorizontalTabsComponent`). The menu item, the settings screen, the moon
  on the tab, the quiet panel above the list, and a row in the folder editor. The gray rows are
  decided per row by the same rule, at once, so a new message in a quiet chat never flashes blue. Both the classic and
  the new chat list are covered. Search asks the same rule about the chats it shows, for as long as it shows them.
- **Folder matching** (`TelegramCore`). The predicate that decides whether a chat belongs to a folder was moved out of
  the chat list code into `ChatListFilterPredicate.swift`, so that the notification extension uses exactly the same
  rule as the chat list.
- Strings are in `Localizable.strings` under `FolderFocus.*`.

The setting is stored on the device, per account. Syncing it across devices would need server support.

### What the counting costs

- While no folder is quiet, nothing extra runs: the stored total is used as before.
- While one is, a change of the unread total, of the archive's total or of the read state of a counted chat triggers a
  background pass over the chat list index, and one more when other chats are counted than before; at most five times a
  second. A pass looks up the peer and the read state of every chat, which stay in memory once read, and looks closer
  only at chats that are unread and not muted. The result is computed once per account and shared by the tab bar, the app
  icon, the folder tabs and the Back button.
- Measured in a debug build in the simulator with 1,006 chats, 506 of them unread: 3 to 10 ms to read and 2 to 4 ms to
  count, per pass.
- The total and the chats are read in one database transaction, so they always agree. The Back button takes the open chat's
  share from that same read.

## Applying the change

The patch is made against Telegram-iOS commit
[`4334a025cfdfcbf10ed5d98d5f07914797e7c19f`](https://github.com/TelegramMessenger/Telegram-iOS/commit/4334a025cfdfcbf10ed5d98d5f07914797e7c19f).
This is a complete patch for that clean commit. Apply it once. Do not stack it on an older Folder Focus patch.
It does not change submodule pointers.

```sh
git clone --recursive https://github.com/TelegramMessenger/Telegram-iOS.git
cd Telegram-iOS
git checkout 4334a025cfdfcbf10ed5d98d5f07914797e7c19f
git submodule update --init --recursive
git apply --check /path/to/changes.patch
git apply /path/to/changes.patch
```

Follow the upstream build instructions for a simulator configuration and valid signing inputs. The repository
pins Xcode 27.1 and Bazel 9.2.0. The local verification used Xcode 27.3, an existing Bazel cache, and
machine-specific build settings. The example below assumes the pinned toolchain. If needed, the upstream
`--overrideXcodeVersion` option goes **before** `build`. The patch contains no local signing or toolchain changes.

```sh
python3 build-system/Make/Make.py build \
  --configurationPath="$CONFIG_JSON" \
  --codesigningInformationPath="$SIGNING_DIR" \
  --buildNumber=1 --configuration=debug_sim_arm64
```

Run the scheduler and unread tests with `swift test --package-path submodules/FolderFocus`.
The extension tests are in `Telegram/NotificationService/Tests/NotificationFolderFocusTests.swift`.

## Running the demo

Install the simulator build on a dedicated simulator. Set `UDID` to its identifier from `xcrun simctl list devices`.
Every demo launch resets only the fictional account. No Telegram login is needed.

```sh
xcrun simctl launch --terminate-running-process "$UDID" ph.telegra.Telegraph --folder-focus-demo
```

It opens a fictional account with a Work folder (Folder Focus off, no days ticked, 08:00–17:00) and a Personal folder,
with the demo clock at Friday 19:30. These are demo values; the feature's own defaults are listed above. An orange **DEMO** label at the bottom shows the demo clock; add
`--folder-focus-demo-no-label` to hide it for recording. Events are sent from the Mac:

```sh
xcrun simctl spawn "$UDID" notifyutil -p ffdemo.clock.before   # demo clock to Friday 18:59:52, to watch 19:00 pass
xcrun simctl spawn "$UDID" notifyutil -p ffdemo.clock.start    # demo clock back to Friday 19:30:00
xcrun simctl spawn "$UDID" notifyutil -p ffdemo.msg.group      # a message in the Design Team group (Work)
xcrun simctl spawn "$UDID" notifyutil -p ffdemo.msg.max        # a direct message from Max (Work)
xcrun simctl spawn "$UDID" notifyutil -p ffdemo.msg.anna       # a direct message from Anna (Work)
xcrun simctl spawn "$UDID" notifyutil -p ffdemo.msg.mom        # a direct message from Mom (Personal)
xcrun simctl spawn "$UDID" notifyutil -p ffdemo.msg.batch      # Mom, then the Design Team group, received together
xcrun simctl spawn "$UDID" notifyutil -p ffdemo.icon.badge     # ask for permission to show the app icon badge
```

The status bar time in the video was set with `xcrun simctl status_bar "$UDID" override --time …`.

### Demo-only code

Everything below runs only when the app is launched with `--folder-focus-demo`; without the flag the app behaves as
stock Telegram with the feature added. A production integration can omit the demo files and all references to their hooks together.

- `submodules/TelegramCore/Sources/OfflineDemo/OfflineDemo.swift`: the offline account, its fictional chats and the row of
  frequent contacts in search.
- `submodules/TelegramUI/Sources/FolderFocusDemo.swift`: the fictional people, the demo clock, the DEMO label, the
  Darwin events above, and dismissing the contacts and notifications permission reminders for the demo account.
- The `OfflineDemo` hooks in `Network.swift`, `Account.swift` and `AppDelegate.swift`, and `offlineDemoMerged` in
  `ApplicationContext.swift`.

## Verification and limits

- The patch applies to the pinned base commit. The native simulator target is `//Telegram:Telegram`.
- The standalone suite has 40 tests for the scheduler and unread counts. The notification suite has seven
  Folder Focus cases: passive content and sound, and which of several messages that arrive together is announced. Those
  tests do not send a live push.
- The preview shows the in-app workflow. Physical-device push delivery, the lock screen, real account data and
  badges set by a live notification extension have not been verified.
- The menu of a folder locked without Premium, and a message in an archived chat, were not seen on screen: the offline
  account has neither. The second is covered by a test.
- While the app is suspended, a badge update may have to wait until a push or next launch.
- An archived chat shown in a second folder can be treated there as unarchived. Schedules are stored locally per account.

## Changes

The feature as the film shows it is that of v4. Every later version came from a review of the one before.

### v9

- **A quiet message no longer hides one that may be heard.** With the app open, messages that arrive together (after a
  lost connection, say) are announced by the last of them. If that one was quiet, a message before it from a chat
  outside quiet hours, or from somebody on Always Allow, came without banner and sound. Quiet messages are now taken out
  first, as Telegram does with those of muted chats.
- **An archived chat is judged in the open app as in a push.** In a folder that leaves out the Archive, the open app
  took such a chat for a member and kept it silent.
- **Folder Focus stays in the menu of a folder that is locked without Premium.** The schedule of such a folder goes on,
  and there was no way left to turn it off.
- A message already read on another device no longer makes a sound in a quiet chat.

### v8

- **The row of frequent contacts in search shows gray badges too** for chats that are quiet. It was still blue.
- **Search follows the schedule while it is open.** The colors were decided when a row appeared; now they change at the
  moment quiet hours start or end, or when a folder is unmuted for an hour. The first message in a chat that had nothing
  unread is gray at once.
- **No "Tap to resume quiet hours" during working hours.** If a folder was unmuted shortly before its working day, the
  panel stayed on after the day had begun, and tapping it changed nothing. Now the unmuted hour ends where working
  hours begin.

### v7

- **Mentions are silent in both places.** During quiet hours, a push for a mention in a chat you had muted yourself could
  still ring, while the open app kept it silent. The notification extension now decides it as the app does.
- **The Back button's number stays put while you read.** The total and the open chat's share of it came from two
  sources, so a wrong number could show for a moment. Both now come from the same read; while no folder is quiet, the
  app's original single subscription is used.
- **Search results show gray badges** for chats that are quiet.
- Smaller fixes: an unread archived chat pinned in a folder is counted for that folder's tab; the timer no longer
  fires every second in the last hour of a 25-hour day; a schedule can always be switched off, even if iOS no longer
  knows its time zone; a shared signal no longer starts for a subscriber that has already left.

### v6

- **Quiet hours start and end on time after the phone was asleep.** The schedule waited on a timer that stands still
  while the device sleeps, so a phone locked before 19:00 and opened later could still show working hours. It now waits
  for the wall-clock time, and reads the time again whenever the app comes back to the foreground.
- **Unread counts follow every change of the chats behind them.** They were worked out again only when the main list's
  total changed. They now also follow the archive, and the case where one chat is read just as another one gets as many
  messages, which leaves the total as it was.
- **Two more clock-change cases.** Where the clocks go back by half an hour (Lord Howe Island), a start or end that comes
  twice is found both times. Where they go forward at midnight (Cairo, Beirut, Santiago, Havana, the Azores), a start or
  end shortly after the next midnight is no longer skipped for a day. A new test checks every clock change of 2026 and
  2027 in every time zone the system knows.

### v5

- The scheduler checks the instant the clock moves back.
- Edit Folder shows **Choose days** if the switch is on and the schedule has no days. Nothing is silenced until a day is selected.
- The offline account supplies time zones from iOS. The picker keeps its close button if search cannot start.
- Fictional chats have complete local histories. Rewinding the demo clock preserves the order of new messages.

## License

GPL v2, see [`LICENSE`](LICENSE). Telegram for iOS is developed by Telegram; this is an independent prototype, not an
official feature.
