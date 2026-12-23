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

> **About the video and screenshots.** They come from an offline demo build running in the iOS Simulator: the chats
> and people are fictional, the incoming messages are scripted, and a demo clock stands at Friday 19:30. Waiting time is
> cut out, some motion is sped up, and still lists are held long enough to read. The simulator does not receive real pushes, so **real push notifications were not
> tested**. The demo mode exists only behind a launch flag; see [Demo-only code](#demo-only-code).

## How you use it

1. Long-press a folder tab and choose **Folder Focus** (next to Mute All).
2. Switch it on and pick the working days, the hours (From / To) and the time zone. The default is Monday to Friday,
   10:00 to 19:00, in the device's time zone.
3. Optionally add people to **Always Allow**. Their direct chats notify during the quiet hours of every folder.

While a folder is quiet:

- the tab shows a moon, and a panel above the chats says **Quiet until Mon 10:00**;
- new messages in its chats are delivered without sound and without a banner, in the app and as pushes;
- the unread badges of its chats are gray, as for muted chats, and are not counted on the Chats tab, the app icon or a
  chat's Back button; nothing is marked as read;
- chats of people on Always Allow stay blue and counted, and the tab shows how many of them are unread next to the moon;
- tapping the panel unmutes the folder for one hour (**Notifications on until 20:00**); tapping again resumes the
  quiet hours.

When the quiet hours end, or while the folder is unmuted, everything looks and counts as before. Chats you muted
yourself behave as they always did.

## How it works

- **`submodules/FolderFocus`** (new, no dependencies). The schedule engine: a pure function of the config and the
  time that says whether a folder is in working or quiet hours, when that next changes, and what the panel should
  say. It handles days that wrap past midnight, time zones and daylight-saving changes, and the one-hour override.
  It also holds the counting rule for quiet chats. 33 unit tests.
- **Storage** (`TelegramUIPreferences`). `FolderFocusSettings` keeps one schedule per folder and the global Always
  Allow list in the account's local preferences (a new `ApplicationSpecificPreferencesKeys.folderFocus` entry).
  Schedules of folders deleted here or on another device are pruned. A clock signal fires exactly at each schedule
  edge, so the UI flips at 19:00 without polling.
- **Pushes** (`Telegram/NotificationService`). The notification service extension already opens the account's
  Postbox. It now also reads the Folder Focus settings and the chat folders, and if the push's chat is in a quiet
  folder (and not on Always Allow) it delivers the notification with no sound and the `.passive` interruption
  level, which puts it in Notification Center without a banner. If the extension runs out of time, the quiet
  version is what iOS shows. The badge number it sets leaves out quiet chats, by the same rule as the app.
- **Unread counts** (`FolderFocusShared.swift`, `RenderedTotalUnreadCount.swift`, Postbox). See
  [What the counting costs](#what-the-counting-costs).
- **In-app notifications** (`ApplicationContext`). In-app banners and sounds for chats in a quiet folder are
  suppressed by the same rule.
- **UI** (`ChatListUI`, `ChatListV2Screen`, `HorizontalTabsComponent`). The menu item, the settings screen, the moon
  on the tab, the quiet panel above the list, and a row in the folder editor. The gray rows are
  decided per row by the same rule, at once, so a new message in a quiet chat never flashes blue. Both the classic and
  the new chat list are covered.
- **Folder matching** (`TelegramCore`). The predicate that decides whether a chat belongs to a folder was moved out of
  the chat list code into `ChatListFilterPredicate.swift`, so that the notification extension uses exactly the same
  rule as the chat list.
- Strings are in `Localizable.strings` under `FolderFocus.*`.

The setting is stored on the device, per account. Syncing it across devices would need server support.

### What the counting costs

- While no folder is quiet, nothing extra runs: the stored total is used as before.
- While one is, a change of the unread total triggers one background pass over the chat list index, at most five times a
  second. It reads cached read states and looks closer only at chats that are unread and not muted. The result is
  computed once per account and shared by the tab bar, the app icon, the folder tabs and the Back button.
- Measured in a debug build in the simulator with 1,006 chats, 506 of them unread: 3 to 10 ms to read and 2 to 4 ms to
  count, per pass.
- The total and the chats are read in one database transaction, so the number does not flicker.

## Applying the change

The patch is made against Telegram-iOS commit
[`4334a025cfdfcbf10ed5d98d5f07914797e7c19f`](https://github.com/TelegramMessenger/Telegram-iOS/commit/4334a025cfdfcbf10ed5d98d5f07914797e7c19f).
It touches 49 files (+3585 / −148 lines) and does not change any submodule pointers.

```sh
git clone --recursive https://github.com/TelegramMessenger/Telegram-iOS.git
cd Telegram-iOS
git checkout 4334a025cfdfcbf10ed5d98d5f07914797e7c19f
git submodule update --init --recursive
git apply --check /path/to/changes.patch
git apply /path/to/changes.patch
```

Then build as described in the Telegram-iOS README. For the simulator we used:

```sh
python3 build-system/Make/Make.py build \
  --configurationPath=<your build configuration json> \
  --codesigningInformationPath=build-system/fake-codesigning \
  --buildNumber=1 --configuration=debug_sim_arm64
```

(Add `--overrideXcodeVersion` if your Xcode is newer than the one the repository pins.)

The schedule tests are the `//submodules/FolderFocus:FolderFocusTests` target; the push-side tests are in
`Telegram/NotificationService/Tests/NotificationFolderFocusTests.swift`.

## Running the demo

The demo needs no Telegram account and makes no network requests.

```sh
xcrun simctl launch booted ph.telegra.Telegraph --folder-focus-demo
```

It opens a fictional account with a Work folder (Folder Focus off, no days ticked, 08:00–17:00) and a Personal folder,
with the demo clock at Friday 19:30. These are demo values; the feature's own defaults are listed above. An orange **DEMO** label at the bottom shows the demo clock; add
`--folder-focus-demo-no-label` to hide it for recording. Events are sent from the Mac:

```sh
xcrun simctl spawn booted notifyutil -p ffdemo.clock.before   # demo clock to Friday 18:59:52, to watch 19:00 pass
xcrun simctl spawn booted notifyutil -p ffdemo.clock.start    # demo clock back to Friday 19:30:00
xcrun simctl spawn booted notifyutil -p ffdemo.msg.group      # a message in the Design Team group (Work)
xcrun simctl spawn booted notifyutil -p ffdemo.msg.max        # a direct message from Max (Work)
xcrun simctl spawn booted notifyutil -p ffdemo.msg.anna       # a direct message from Anna (Work)
xcrun simctl spawn booted notifyutil -p ffdemo.msg.mom        # a direct message from Mom (Personal)
xcrun simctl spawn booted notifyutil -p ffdemo.icon.badge     # ask for permission to show the app icon badge
```

The status bar time in the video was set with `xcrun simctl status_bar booted override --time …`.

### Demo-only code

Everything below runs only when the app is launched with `--folder-focus-demo`; without the flag the app behaves as
stock Telegram with the feature added. These files can be dropped from a production merge.

- `submodules/TelegramCore/Sources/OfflineDemo/OfflineDemo.swift`: the offline account and its fictional chats.
- `submodules/TelegramUI/Sources/FolderFocusDemo.swift`: the fictional people, the demo clock, the DEMO label, the
  Darwin events above, and dismissing the contacts and notifications permission reminders for the demo account.
- The `OfflineDemo` hooks in `Network.swift`, `Account.swift` and `AppDelegate.swift`, and `offlineDemoMerged` in
  `ApplicationContext.swift`.

## What was tested, and what was not

Tested:

- The whole app builds with the patch (`debug_sim_arm64`).
- In the iOS Simulator (iPhone 18 Pro, iOS 27.3), in the demo build: setting the schedule up from off (switch, days, both
  time pickers), adding a person with the Always Allow picker, gray badges and the total going 12 → none → 1 → 2, a group
  and a direct message arriving silently, the banner for the excepted person, the one-hour unmute (total 15) and
  resuming, the Back button count inside a chat, and the app icon badge on the home screen
  (checked earlier with one more unread chat outside the folder; set by the running app, not by pushes; not
  shown in the video).
- The 33 unit tests pass (schedule engine and counting rule).
- The patch applies cleanly to the base commit.

Not tested:

- Real push notifications on a physical iPhone with a real account, including the badge number set by the notification
  extension. The extension code builds, but it was not run against real pushes. iOS may still decide how a passive
  notification is presented.
- The notification-extension unit tests were not run (they need a simulator runtime that was not installed).
- The time-zone picker and the classic chat list were built but not exercised on screen.

Known limits:

- While the app is suspended or closed, the app icon badge changes only with the next push or launch, not at the exact
  start or end of quiet hours. If the extension runs out of time, the server's number is shown.
- An archived chat that also shows in another folder's list is judged there as if it were not archived.
