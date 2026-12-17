---
title: User manual
lang: en
---

[日本語](../../manual/) · **English** · [Deutsch](../../de/manual/) · [Français](../../fr/manual/) · [Español](../../es/manual/) · [Italiano](../../it/manual/) · [Português](../../pt/manual/)

# ReusePhotoFrame User manual
{: id="reusephotoframe-user-manual"}

- Applies to: app 0.3.1 (in development)
- Last Update: 2026-12-10
- Screenshots: taken on an Android 9 tablet (one on an Android 4.3 tablet) with the device language set to English. The slideshow menu was taken on an Android 16 smartphone held sideways. Colors and shapes differ slightly by Android version and model. The photos and folders shown ("Samples", "Mountains", "Sea", "Flowers", `nas/photos`, `frame`) are made up for this manual. Rows whose folder name is blank had the device owner's folder names removed
- This is a translation of the Japanese manual. If the two differ, the Japanese version prevails

How to use the app that **turns an Android tablet you no longer use into a photo frame**.
It is written for the owner of the device (the person who decides where the photos are and where to place the device).

> **The app is still in development, so it can do only part of what is planned.** For now, you choose the photo locations (the folders to show in the slideshow; as many as you like), the order, the display interval and the photo transition, and the app shows those photos and videos as a slideshow.
> Photos and videos in NAS shared folders can be shown in the slideshow too (§4, §5).
> The timer stops the slideshow at set times and, at the start time, turns the screen on and shows it again. When the device is turned on during a start time slot, the slideshow appears as well (§5).
> Today's events (events and anniversaries in Google Calendar) can be shown at the top right of the photos ("Today's events" in §5).

## Contents
{: id="contents"}

1. [Supported devices](#1-supported-devices)
2. [Installing the app](#2-installing-the-app)
3. [Opening the app and the settings screen](#3-opening-the-app-and-the-settings-screen)
4. [Choosing the photo and video folders](#4-choosing-the-photo-and-video-folders)
5. [Slideshow](#5-slideshow)
6. [Troubleshooting](#6-troubleshooting)
7. [Photos and personal information](#7-photos-and-personal-information)

## 1. Supported devices
{: id="1-supported-devices"}

- Tablets and smartphones with **Android 4.3 or later**. Newer devices work too
- You can find the device's version in "Settings" → "About phone" (the name differs by model, such as "About tablet" or "About device") → "Android version"
- **How you choose folders differs slightly by Android version** (§4). Up to Android 10, all the folders on the device are listed from the start. From Android 11, you first add a top folder with "Add folder"
- **The screens follow the device's language** (Japanese, English, German, French, Spanish, Italian, Portuguese; devices set to any other language show English). Change the language in the device's "Settings"

### Photos and videos the slideshow can show
{: id="photos-and-videos-the-slideshow-can-show"}

| Type | File formats |
|---|---|
| Photos | jpg, jpeg, png, webp, bmp, gif (only the first frame of a gif) |
| Videos | mp4, m4v, 3gp, webm |

- HEIC (the iPhone photo format) cannot be shown for now. Convert to jpg first
- Even among mp4 files, videos taken with newer smartphones (H.265, etc.) may not play on older devices. They are skipped and the next item is shown
- Broken or unreadable photos are skipped and the next item is shown

## 2. Installing the app
{: id="2-installing-the-app"}

Install the app from the Google Play Store.

1. On the device, open the [ReusePhotoFrame page on Google Play](https://play.google.com/store/apps/details?id=dev.suu400mh.photoframe)
2. Tap "Install"
3. "**ReusePhotoFrame**" appears on the home screen or in the app list

**When a new version comes out**, tap "Update" in the Google Play Store (on devices with automatic app updates turned on, it updates by itself). Your settings (chosen folders, NAS, timer, etc.) are kept.

## 3. Opening the app and the settings screen
{: id="3-opening-the-app-and-the-settings-screen"}

- **The first time you open the app** (when no photo location has been chosen yet), the **settings screen** opens. Choose the photo and video folders and tap "Start slideshow"
- **From the second time on, the slideshow starts as soon as you open the app** (§5). To get to the settings screen, tap the slideshow screen and choose "**Settings**" in the menu that appears

The settings screen looks like this (after the photo locations have been chosen).

<img src="images/settings.png" width="300" alt="The settings screen. The number and names of the folders in the slideshow, the number of photos and videos, and 8 buttons">

- How folder names are shown differs by Android version. **Up to Android 10, they are shown from the start of the storage, like `/storage/emulated/0/Pictures/Samples`.** From Android 11, they are shown from the added folder, like `Pictures/Samples`. A NAS is shown as `\\nas\photos`
- On Android 4.3 devices, the buttons and the background color look slightly different (the image below, on first opening)

<img src="images/settings-android43.png" width="400" alt="The settings screen on an Android 4.3 device, when the app is opened for the first time">

| What is shown | Meaning |
|---|---|
| No photo or video folder has been chosen yet | The app has been opened for the first time. Tap "Choose photo and video folders" (§4) |
| Folders in the slideshow: N | The number of folders you checked in §4. Below it, the names of the first 3 are shown (the rest as "+N"). Folders under a checked folder are not counted here |
| Counting photos and videos… | The app is reading the folders. On older devices with many photos, this takes a little while |
| Photos: N · Videos: N | The number of photos and videos to show in the slideshow (including those in the folders under the checked folders) |
| No photos or videos were found. Please choose the folders again | The checked folders contain no photos or videos that can be shown. See §6 |
| "Order: Shuffle" | The order in which photos and videos are shown. Tap it to open the "Order" list and choose one (table below) |
| "Display interval: 10 sec" | How long each photo stays on screen. Tap it to open the "Display interval" list and choose 5 sec, 10 sec, 30 sec, 1 min, 5 min or 10 min. The default is 10 sec. Videos always play to the end, regardless of the display interval (§5) |
| "Transition: Fade" | How one photo changes to the next. Tap it to open the "Photo transition" list and choose one (table below). The default is Fade |
| "Timer: Off" | Tap it to open the **timer screen**. For each day of the week, choose the time slots for showing the slideshow (a start time and a stop time; up to 4 a day) ("Timer" in §5). While the timer is in use, it shows "Timer: On" |
| "Events: Off" | Tap it to see "Show today's events on the photos?" and choose "Don't show" or "Show today's events". To show them, also choose which Google account's events to show ("Today's events" in §5). While events are shown, it shows "Events: On (account name)" |
| "Start slideshow" | Tap it to start the slideshow (§5). It can be tapped only after counting is done and there is at least one photo or video |
| "About this app" | Tap it to see the app name and version (such as "ReusePhotoFrame 0.3.0") and a list with "User manual" and "Privacy policy". Choosing one opens that document's page (on the internet) in the device's browser, in the same language as the app's screens. On devices without an app that can open the page, it shows "There is no app that can open the page. Please open the following in a browser on another device" with the page address. **On devices older than Android 7.1, before opening it shows "The browser on this device may not be able to open the page (it may say "Your connection is not private"). This is because older Android versions cannot verify the page's certificate; it is not a problem with this app. If it does not open, please open the following in the browser of a smartphone or computer" with the address. "Open" opens the browser** (§6) |

<img src="images/about.png" width="300" alt="After tapping About this app. The title shows ReusePhotoFrame 0.3.0, and the list shows User manual and Privacy policy">

Choose the order from these 3. The default is Shuffle.

| Order | How items are arranged |
|---|---|
| Shuffle | A random order. Nothing repeats until every item has been shown once (one round). After each round, the order is shuffled again |
| By date taken | Oldest first by the date the photo was taken. If the photo has no date taken, the file date is used. Videos use the file date |
| By name | Grouped by folder, in order of folder name. Within a folder, in order of file name. Numbers are sorted as numbers (IMG_2 comes before IMG_10). Folders inside a folder come after that folder's photos. NAS photos come after the photos on the device. The order between storages (internal and SD card), and between folders added with "Add folder" on Android 11 and later, may not follow the names (each is still grouped by folder) |

Choose the photo transition from these 6. The default is Fade.

| Transition | How the photo changes |
|---|---|
| None | The next photo appears at once |
| Fade | The next photo gently fades in over the previous one |
| Slide | The next photo comes in from the right and pushes the previous one out to the left |
| Zoom | Changes with a fade, then slowly grows larger while shown (the edges of the photo are cropped a little) |
| Flip | The previous photo turns over and disappears, and the next photo turns in from the back |
| Random | Picks one of Fade, Slide, Zoom and Flip at each change |

- The movement takes less than a second. **There is no movement when changing to or from a video** (the photo after a video comes in from a black screen). There is no movement either when only one photo is shown
- When you choose By date taken, it shows "To sort by date taken, the dates are read from the photos first, so the slideshow may take a while to start". Because each photo is opened to read the date it was taken, on older devices with many photos it may stay on "Reading photos…" for a long time
- The order, display interval and transition you choose take effect at once (there is no "OK" button). They apply to the slideshow when you go back to it
- The screen does not turn off while this screen is open (so that the device can stay as a photo frame)
- The chosen locations, order, display interval, transition, timer and events are kept after the app is closed

## 4. Choosing the photo and video folders
{: id="4-choosing-the-photo-and-video-folders"}

Tap "**Choose photo and video folders**" on the settings screen to open the **folder tree screen**.
Just like the screen for choosing which features to install when you install software on a computer, **check the folders to show in the slideshow. You can choose as many as you like.**

At the top of the screen it says "Check the folders to show in the slideshow. The folders under a checked folder are shown too (including ones created later). Tap a name to open it".

```
  Choose photo and video folders
  ──────────────────────────
  − [▪] Device storage
      ＋ [ ] Alarms
      − [▪] DCIM
          ＋ [✓] Camera
          ＋ [ ] Screenshots
      ＋ [✓] Pictures
      ＋ [✓] \\nas\photos
  [ Add folder ] [ Add NAS ] [ Use these ]
```

("Add folder" appears only on Android 11 and later. "Add NAS" appears on every version)

On an Android 9 device, "Samples" under "Pictures" has been checked. "Mountains", "Sea" and "Flowers" under "Samples" are checked too, and "Pictures" above is partly checked (a small square inside).

<img src="images/tree.png" width="300" alt="The folder tree screen with Samples checked">

### How to check folders
{: id="how-to-check-folders"}

| Action | What happens |
|---|---|
| Tap the square (check box) | That folder and all the folders under it are checked. Tap again to uncheck them all |
| Tap a folder name | Opens or closes the folders under it ("＋" means it can be opened, "−" means it is open) |
| Tap "**Use these**" | Keeps the chosen folders and goes back to the settings screen |
| Back button | Goes back to the settings screen without changing anything |

There are 3 kinds of check marks.

| Look | Meaning |
|---|---|
| [✓] Check mark | This folder and all the folders under it are shown in the slideshow |
| [ ] Empty | Neither this folder nor the folders under it are shown |
| [▪] Small square inside | Only some of the folders under it are shown |

- **Folders you create later under a checked folder are shown too.** For example, if "Trips" is checked and you later create "2027" inside "Trips" and put photos in it, they are shown too. Uncheck the folders under it that you don't want to show (folders created later are shown until you uncheck them)
- Folders whose names start with "." (such as `.thumbnails`, where thumbnails are kept) do not appear in the tree and are not shown in the slideshow
- Folders can be opened up to 8 levels below the top

### On Android 4.3 to 10
{: id="on-android-43-to-10"}

1. On Android 6.0 to 10, before the tree opens, you are asked "**Allow access to photos and media?**" (the wording differs by model). **Tap "Allow"**

   <img src="images/permission.png" width="400" alt="The screen asking whether to allow access to photos (Android 9)">

   - If you don't allow it, it shows "There is no permission to read photos, so the folders on this device cannot be read. You can still add NAS shared folders" and the tree opens with the device folders empty. If you use only a NAS, you don't need to allow it. To use the device's folders, see §6
   - On Android 4.3 to 5.1 you are not asked (it was decided when the app was installed)
2. "**Device storage**" appears at the top of the tree. If there is an SD card, "**SD card, etc. (/storage/…)**" appears too
3. Check the folders to show in the slideshow and tap "**Use these**"

### On Android 11 and later
{: id="on-android-11-and-later"}

From Android 11, apps cannot freely look inside the device. So, **first add a top folder, then choose the folders under it in the tree.**

1. At first it shows "Add a folder with photos using "Add folder" or "Add NAS"". Tap "**Add folder**" (for a NAS, see "Adding a NAS shared folder" below)
2. Android's file screen opens (it looks different by model and version). From the menu at the top left (≡), choose the internal storage or the SD card
3. Open the folder to use as the top folder (such as `DCIM` or `Pictures`) and tap "**Use this folder**" at the bottom
4. When asked "Allow ReusePhotoFrame to access files in ○○?", tap "**Allow**"
5. Back in the tree, the added folder appears **already checked**. Open the folders under it and uncheck the ones you don't want to show
6. You can add other top folders with "Add folder" in the same way (both `DCIM` and `Pictures`, for example)
7. Tap "**Use these**"

- **You cannot add a folder above or below a folder you have already added** (to prevent the same photos from showing twice, or showing even after being unchecked). If you try, it shows one of the following
  - The same folder: ""Pictures" has already been added"
  - A folder inside an added folder: ""Pictures/Trip" is inside the folder "Pictures", which has already been added. Check it under "Pictures" instead" → open "Pictures" in the tree and check "Trip"
  - A folder that contains an added folder: ""Pictures" contains the folder "Pictures/Trip", which has already been added. Remove "Pictures/Trip" first by long-pressing it, then add this one"
- **To remove a top folder**, long-press its name. When asked "Remove "○○" from the list?", tap "**Remove**"
- On Android 11 and later, **the top of the internal storage and the "Download" folder cannot be used as top folders** (an Android rule). Add a folder under them instead
- This app can read **only the added top folders (and the folders under them)**. It does not read photos in other folders

### Adding a NAS shared folder
{: id="adding-a-nas-shared-folder"}

Photos in a **shared folder** on a NAS (or computer) at home can be added as a photo location too. This works the same on every Android version. The device and the NAS must be connected to **the same Wi-Fi (home LAN)**.

1. Tap "**Add NAS**" on the tree screen
2. On the "**NAS shared folder**" screen, enter 3 things (if you don't know the NAS name, see "Find NAS on the LAN" below)

   <img src="images/nas.png" width="300" alt="The NAS shared folder screen, with the shared folder entered after smb:// and a user name entered. Find NAS on the LAN is below">

   - The field after "smb://" (showing "e.g. nas/photos"): the NAS name (or IP address) and the shared folder name. **`smb://` is shown in front of the field, so you don't need to type `smb://`** (it is read even if you do. The Windows way of writing, `\\nas\photos`, also works). To start from a folder inside the shared folder, continue like `nas/photos/2024`
   - "User name (leave empty for guest)": the user name for the NAS. For a guest (a shared folder anyone can read), leave it empty. If there is a Windows domain, use `domain\username`
   - "Password": that user's password
   - Japanese keyboards: if a full-width "／", "＼", "￥" or "・" ends up as a separator, it shows "It contains a full-width "／", "＼", "￥" or "・". If you meant a separator, please use a half-width "/" (if it is part of a folder name, leave it as it is)" below the field. The app does not change it (these characters can be used in folder names). If you meant a separator, change it to the half-width "/"

   **If you don't know the NAS name**, enter the user name and password first and tap "**Find NAS on the LAN**".

   1. It shows "Looking for NAS on the LAN…" and looks for NAS on the same Wi-Fi (about 5 seconds)
   2. Choose the NAS from the "**NAS found**" list (a NAS that announces its name is shown by name; others by IP address, such as `192.168.1.20`)
   3. It shows "Reading shared folders…", then the list "**Shared folders on "nas"**". Choose the shared folder with the photos, and it is entered in the field above as `nas/photos`
   4. Go on to "**Connect**"

   - If it shows "No NAS was found. Please check that the NAS is on and that this device is on the same Wi-Fi. You can still connect to a NAS that is not found by entering its name or address", check the NAS power and the Wi-Fi and tap again. If the NAS still doesn't appear, enter its name or IP address by hand
   - If it shows "Could not read the list of shared folders on "nas". Enter the user name and password and search again, or enter the name of the shared folder after the name in the field", the field already contains `nas/`. Many NAS need a user name and password to list their shared folders, so enter them and search again, or type the shared folder name after `nas/` in the field
   - If it shows ""nas" has no shared folders to choose from. If you know the name of the shared folder, enter it after the name in the field", that device has no shared folders to show (it may not be a NAS, such as a printer or computer). Choose another NAS, or type the shared folder name after `nas/` in the field
3. Tap "**Connect**". It shows "Connecting to the NAS…" and reads the NAS once to check (this can take about 15 seconds)
4. If it can be read, it appears in the tree as `\\nas\photos`, **already checked**. Open the folders under it and uncheck the ones you don't want to show (the same as device folders)
5. Tap "**Use these**"

- Opening folders on the NAS takes a moment because they are read from the NAS ("…" is shown instead of "＋" while reading)
- If the NAS cannot be reached, "(not reachable)" is shown after its name. Turn the NAS on, then tap the name to read it again
- **When you change the user name or password**, long-press the NAS name and choose "**Change user name and password**". The shared folder location cannot be changed; to change it, "**Remove**" it and add it again
- You cannot add a shared folder above or below an added NAS (such as `nas/photos/2024` after adding `nas/photos`). You are told with the same words as for device folders (such as ""`\\nas\photos`" has already been added")
- A NAS can be read if it speaks SMB1, SMB 2.0.2 or 2.1 (ordinary home NAS, Windows shared folders, Samba). A NAS set to accept only SMB3 cannot be read

Messages shown when something goes wrong.

| What is shown | What to do |
|---|---|
| Cannot read how the shared folder is written. Please enter it as device name/shared folder (e.g. nas/photos) | Only the NAS name was entered, without the shared folder name (such as `nas`). Enter the shared folder name too. "**Edit**" goes back with what you entered |
| Could not connect to "`\\nas\photos`". Please check the shared folder name, user name and password, and the NAS power and Wi-Fi | A typo in the name, a wrong password, the NAS is off, or the device is on a different Wi-Fi. Check that a computer can open the same name, then tap "Edit" |

**About the password**: the password you enter is kept inside this app (in a place other apps cannot read). However, it is not encrypted (older Android versions have no safe place for keys). **We recommend creating a NAS user that can only read the photo shared folder and signing in with that user** (§7).

## 5. Slideshow
{: id="5-slideshow"}

When you open the app (the first time, when you tap "**Start slideshow**" on the settings screen), photos fill the screen and change to the next one at each display interval (10 sec by default; for the movement when changing, see "Transition" in §3. The default is Fade). When a video's turn comes, it plays right there.

- Around the photo is black. The aspect ratio of the photo is kept (it is shown as large as fits the screen). Photos taken with the camera held upright are shown upright
- The order is the one chosen on the settings screen (Shuffle by default; §3). After one round (every photo shown once), it starts again from the beginning (with Shuffle, in a new order)
- **Photos added to the photo locations later are shown from the next round** (the locations are read again after each round)
- The screen does not turn off while the slideshow is shown. The bars at the top and bottom of the screen (the clock and the "Back" button) are hidden. Swipe inward from the edge to show them for a moment
  - On Android 4.3, touching the screen shows the bars. They hide again after about 3 seconds
- **Tap the screen to show the menu at the bottom** (it disappears after about 5 seconds, or when you tap again). On Android 4.3, the first tap only shows the bars, so tap again

<img src="images/slideshow-menu.png" width="480" alt="The menu shown after tapping the screen during the slideshow (device placed sideways)">

| Menu | What happens |
|---|---|
| "**Settings**" | Opens the settings screen. After changing the locations, order, display interval or transition, tap "Start slideshow" (or "Back") to return to the slideshow |
| "**End slideshow**" | Ends the slideshow and closes the app |

- Pressing "Back" also closes the app (if the bars are hidden, swipe from the edge first to show them)
- If you turn the screen off and on with the power button, **the slideshow continues where it was**. If you close and reopen the app, it starts from the beginning (with Shuffle, in a new order). It also starts from the beginning when you change the locations or the order on the settings screen. If you change only the display interval, it continues where it was

### Videos
{: id="videos"}

- Videos **play to the end** before moving on (they are not cut by the display interval). After a video ends, its last frame stays still until the next photo
- **There is no sound**
  - On Android 8.0 and later, music playing in another app keeps playing. Up to Android 7.1, the music stops when a video starts
- **Videos that cannot be played are skipped** (such as H.265 videos from new smartphones on older devices; §1). Videos that don't start, or stay stuck for 20 seconds, are skipped too
- The aspect ratio is kept (as large as fits the screen, with black around it)
- If there is only one video in the locations, it repeats

### NAS photos and videos
{: id="nas-photos-and-videos"}

- Photos on a NAS added in §4 are shown just like photos in device folders (same order and display interval). Because they are read from the NAS, they take longer to read than photos on the device. The next photo is read in advance, so you usually don't wait
- **Videos on a NAS play just like videos on the device** (no sound; when finished, the next item). They are played while being read from the NAS, so they are not copied to the device (no device storage is used). On slow Wi-Fi, it may take a moment to start. If playback doesn't advance for 20 seconds, it is skipped
- **If the NAS can no longer be reached** (the NAS was turned off or is asleep, or the Wi-Fi dropped), **the photos and videos on that NAS are skipped and the slideshow continues with only the photos in device folders**. After each round the app reconnects to the NAS, and once it can be reached, its photos and videos are shown again
- If the photos are only on a NAS and the NAS cannot be reached, it shows "Cannot reach the NAS. Please check the NAS power and Wi-Fi. The photos will appear once it is reachable". The app reconnects every minute, so once you turn the NAS on, the slideshow starts by itself

Messages shown.

| What is shown | Meaning |
|---|---|
| Reading photos… | The slideshow has just started and the locations are being read. On older devices with many photos, this takes a little while |
| There are no photos or videos to show. Tap the screen and choose the folders again from "Settings" | There are no photos or videos in the locations, or none can be read (played). The app reads them again every minute, so if the photos come back (for example, after reinserting the SD card), the slideshow starts by itself. See §6 |
| Cannot reach the NAS. Please check the NAS power and Wi-Fi. The photos will appear once it is reachable | There are no photos or videos to show in device folders, and the NAS locations cannot be read either (the NAS cannot be reached, a folder on the NAS was renamed or deleted, or the NAS password was changed). The app reconnects every minute. See §6 |
| Cannot open folders because there is no permission to read photos | On Android 6.0 to 10, the permission was revoked in the device's "Settings". See §6 |
| Stopped by the timer. The photos will come back at the start time | It is the timer's stop time, and the screen is black. Shown with the menu only when you tap the screen ("Timer" below) |

### Timer (stopping and starting at set times)
{: id="timer-stopping-and-starting-at-set-times"}

You can stop the slideshow at night or while you are away. Tap "**Timer: Off**" on the settings screen to open the **timer screen**.

<img src="images/timer.png" width="300" alt="The timer screen with Use the timer checked and weekdays set to two time slots, 6:30–8:00 and 18:00–22:00. Because it is a HUAWEI device, the button to open the auto-launch settings is shown">

At the top of the screen it says "For each day of the week, choose the time slots for showing the slideshow. Tap a time slot to choose its start and stop times (up to 4 a day). At the stop time the screen turns black, and it turns off after the device's screen timeout. At the start time the screen turns on and the photos come back. If the stop time is earlier than the start time, the slideshow runs until that time the next day".

| Action | What happens |
|---|---|
| Check "**Use the timer**" | The timer takes effect. Uncheck it to show the slideshow at any time (unchecked by default) |
| Check a day of the week (Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday) | Only on the checked days does the slideshow start at the start time. On unchecked days it stays stopped all day |
| The time slots to the right of the day ("**7:00–22:00**", or with two time slots "**6:30–8:00, 18:00–22:00**") | Tap to open that day's **time slot screen** (such as "Time slots for Monday") (below). By default, every day starts at 7:00 and stops at 22:00 |

On the **time slot screen**, choose the time slots for showing the slideshow on that day, and apply the same time slots to other days.

<img src="images/timer-day.png" width="300" alt="The time slot screen. Two time slots, 6:30–8:00 and 18:00–22:00, chosen for Monday, and Weekdays tapped to check Tuesday to Friday">

At the top of the screen it says "Tap the start and stop times to choose them. With "Add time slot" you can have up to 4 a day".

| Action | What happens |
|---|---|
| "**Start 6:30**", "**Stop 8:00**" | Tap to open the time picker. Turn to the time (24-hour clock) and tap "Done" ("OK" on newer versions) to change the time on this screen. Closing it with "Back" or by tapping outside it leaves the time unchanged |
| "**Delete**" | Deletes that time slot. It cannot be tapped when there is only one time slot (to not show the slideshow on that day, uncheck the day on the timer screen) |
| "**Add time slot**" | Adds one time slot (one hour from the stop time of the time slot that stops latest). Choose its times again after adding. **Up to 4 a day**; it cannot be tapped once there are 4 |
| Check days under "**Use the same time slots on**" | The same time slots are applied to the checked days too (their previous time slots are replaced. Days that were unchecked become days in use) |
| "**Weekdays**", "**Weekend**" | Checks weekdays (Monday to Friday) or the weekend (Saturday and Sunday) together. Tapping when they are all checked unchecks them together |
| "**Save**" | Applies the time slots to this day and the checked days, and goes back to the timer screen |
| "**Cancel**", "Back" | Goes back to the timer screen without changing anything |

Time slots are sorted by start time. Choosing the same time slot twice merges them into one. Time slots may overlap (the slideshow is shown while within any of them).

While the time slot screen is open, the app does not switch to the slideshow even at the start time (so the time slots you are choosing are not lost). When you go back with "Save" or "Cancel", the slideshow is shown if it is within a start time slot. If you leave the screen open, the slideshow does not start meanwhile, so go back when you are done.

The time picker (Android 9. On Android 4.3, the numbers are turned up and down).

<img src="images/timer-picker.png" width="300" alt="The time picker">

- **For example, to show it only in the morning and evening** (the image above): on Monday's time slot screen, set "Start 6:30" and "Stop 8:00", tap "Add time slot", and set the added time slot to "Start 18:00" and "Stop 22:00". Tap "Weekdays" and then "Save" to apply the same to Monday through Friday. It stays stopped from 8:00 to 18:00 and from 22:00 to 6:30 the next morning
- **If the stop time is earlier than the start time, the slot runs past midnight.** For example, setting Friday to "Start 18:00" and "Stop 1:00" shows the slideshow until 1:00 on Saturday. If the start and stop times are the same, it is shown for 24 hours from that time
- The chosen time slots take effect when you go back to the slideshow
- **At the stop time, the slideshow stops and the screen turns black.** After that, the screen turns off when the **screen timeout (sleep)** in the device's "Settings" → "Display" (the name differs by model) has passed. If the screen timeout is set to "Never", the black screen stays on. Set it to 1 to 30 minutes
- If you tap the screen while stopped, the menu and "Stopped by the timer. The photos will come back at the start time" are shown
- **At the start time (with two or more time slots, at each start time), the screen turns on even if it was off, and the slideshow is shown.** Even if you closed the app with "End slideshow", or are using another app, the slideshow screen comes up at the start time. If the screen is on, it continues where it was
- **It is shown over the lock screen.** You can see the photos without unlocking (even with a PIN). If you tap the screen and choose "Settings" in the menu, you are asked to unlock
- **When the device is turned on (also after a power outage), the slideshow is shown if it is within a start time slot** (over the lock screen). If it is within a stop time slot, it is not shown; the screen turns on and shows it at the next start time. When the timer is not in use, it is not shown when the device is turned on (open it from the app list)
  - On Android 7.0 and later devices with a PIN on the lock screen, it is not shown after turning on until the device has been unlocked once
  - On Android 10 and later, it is not shown unless "Display over other apps" below is allowed (if allowed, the screen turns on at the next start time)
  - **On some models such as HUAWEI, the device's battery-saving feature does not let apps open when the device is turned on.** As it is, the slideshow does not appear when the device is turned on, and **the screen does not turn on at the next start time either** (until the app is opened once). On HUAWEI (Android 9), in the device's "Settings" → "Battery" → "App launch", turn off the switch for "ReusePhotoFrame" (it becomes "Manage manually"), keep "Auto-launch" on in the dialog that appears, and tap "OK". On other models too, if there is a setting named "Auto-launch", "Background start" or similar, allow this app
  - Depending on the model, it can take about 2 minutes after turning on for the slideshow to appear (about 1 minute 40 seconds on a HUAWEI with Android 9)
- **To turn the screen on at the start time, some things must be allowed in the device settings** (Android 10 and later). If something is missing, the timer screen shows "To turn the screen on at the start time, please allow the following in the device settings (tap to open the settings)" with the buttons below. Tap a button, allow this app on the screen that opens, and go back to the timer screen with "Back"; the message disappears

  | Button | What it allows |
  |---|---|
  | "Display over other apps" | Android 10 and later. Without it, the screen does not open at the start time (even if the app was left open and the screen turned off). It does not open when the device is turned on either. On Android 11 and later, the button opens a list of apps: find "ReusePhotoFrame", tap it, and allow it |
  | "Alarms & reminders" | Android 12 and later. The slideshow starts without it, but may be a few minutes late |

- **On HUAWEI, HONOR, Xiaomi, OPPO, realme, OnePlus and vivo devices, while the timer is in use, the timer screen shows "On this model, battery-saving settings may stop the slideshow from appearing after a restart and the screen from turning on at the start time. On the screen that opens, please allow this app to auto-launch (on HUAWEI, in "App launch", turn off the switch for this app, keep "Auto-launch" on, and tap "OK"). If you have already allowed it, you can leave it as it is" with the "Open auto-launch settings" button** (see HUAWEI's "App launch" above). Tapping the button opens the device's auto-launch settings screen ("App launch" on HUAWEI). Allow this app and go back to the timer screen with "Back". If the screen cannot be opened on your model, this app's "App info" screen opens instead; look for an item such as "Battery" there
  - The app cannot tell whether you allowed it, so **the message stays even after you allow it**. If you have allowed it, you can leave it as it is
  - On HUAWEI (Android 9), in the "App launch" list that opens, turn off the switch for "ReusePhotoFrame" (it becomes "Manage manually"), keep "Auto-launch" on in the dialog that appears, and tap "OK"
  - On OPPO (Android 16), the button opens the "App info" screen. On the one device we tried, once the two items in the table above were allowed, nothing had to be changed here: the screen turned on at the start time, and the slideshow appeared about 2 minutes after turning the device on

- On Android 5.0 and later, while the timer is in use, an alarm clock icon is shown in the status bar (the next start time)
- The timer runs on the device's clock. Check that the device's date, time and time zone are correct
- **The app does not turn the device's power itself off or on** (apps cannot). The device can stay plugged in while the slideshow is stopped

### Today's events (Google Calendar)
{: id="todays-events-google-calendar"}

**Today's events, anniversaries and birthdays in Google Calendar can be shown in a semi-transparent box at the top right of the photos.** They are not shown by default.

1. Tap "**Events: Off**" on the settings screen and choose "**Show today's events**"
2. On Android 6.0 and later, you are asked for permission to read the calendar. Tap "Allow"
3. "**Which Google account's events should be shown?**" appears with a list of the Google accounts on this device. **Just tap the account with the events you want to show**
4. To show the events of an account that is not in the list, tap "**Add a Google account (sign in)**" at the end of the list. Android's "Add account" screen opens; sign in to Google there. When you come back to this screen with "Back", the list is shown again

- If there is no Google account on the device, it shows "There is no Google account syncing a calendar on this device. Please sign in with a Google account. Right after signing in, wait a little for the calendar to sync, then choose again". Tap "Add a Google account (sign in)" and sign in
- **Right after signing in, it can take a few minutes for the events to reach the device (sync).** If the account does not appear in the list, wait a little, then tap "Events: Off" and choose again
- **On Android 4.3 devices, you may not be able to add a new Google account** (on the one device we tried, signing in failed on Android's sign-in screen; 2026-12-10). Events of an account that is already on the device can be shown
- The events read are those that reached the device through **the device's Google account sync**. This app does not go to the internet to read them. In the device's "Settings" → "Accounts", check that "Calendar" sync is on for that account
- **Events added in Google Calendar may not reach the device by themselves.** On older tablets, the device's auto-sync may be off, or sync may have stopped for a long time (on the Android 4.3 and 9 devices we tested, events did not arrive until synced by hand). Open the device's "Settings" → "Accounts" → "Google" → that account, and tap "Sync now" to get them. If you place the device as a photo frame, **turn on auto-sync** in the device's "Settings" → "Accounts"
- Only the calendars of the chosen account that are set to "show" in the Google Calendar app are shown. To hide a calendar, turn off its display in the calendar app

The box at the top right shows items like these.

| What is shown | Meaning |
|---|---|
| All day Birthday | An all-day event (anniversaries, birthdays, etc.; yearly repeats are shown too). Listed at the top |
| 10:00 Dentist | An event starting at 10:00 today. Listed in order of start time. **Events that have ended disappear** |
| Until 6:00 Night shift | An event that continues from yesterday and ends at 6:00 today |
| (No title) | An event without a title |
| +2 | When there are many events, up to 5 are shown and the rest only as a number |
| Events cannot be shown because there is no permission to read the calendar | On Android 6.0 and later, the permission was refused or revoked in the device's "Settings". See §6 |

- **Only today's events** are shown. When the day changes (after midnight), they are replaced with the next day's events. The app reads them again every minute, so events added to the calendar are shown once they reach the device by sync
- If there are no events today, the box is not shown
- They are not shown while the timer has stopped the slideshow (black screen)
- **When the slideshow is shown over the lock screen at the timer's start time ("Timer" in §5), today's events are shown over the lock screen too.** Even with a PIN on the lock screen, anyone in front of the device can see today's events. If there are events you don't want seen, hide that calendar in the Google Calendar app, or choose not to show events
- On models without the calendar system (Google apps) that cannot open the "Add account" screen, it shows "This device cannot open the screen for adding a Google account"

## 6. Troubleshooting
{: id="6-troubleshooting"}

| What happened | What to do |
|---|---|
| "No photos or videos were found. Please choose the folders again" is shown | Check that the checked folders contain photos and videos in a format that can be shown (§1). Check the folders that do contain them |
| "No photos or videos were found" is shown after updating the device to Android 11 | The way of choosing folders up to Android 10 no longer works from 11. Tap "Choose photo and video folders", add the folders again with "Add folder", and tap "Use these". The folders chosen up to Android 10 disappear from the list at this point |
| "Cannot open folders because there is no permission to read photos" is shown on the settings screen or the slideshow (Android 6.0 to 10) | The "Storage" permission for this app was revoked in the device's "Settings". Allow it again as in the next row |
| "Cannot open folders because there is no permission to read photos" or "There is no permission to read photos, so the folders on this device cannot be read. You can still add NAS shared folders" is shown (Android 6.0 to 10) | Tap "Choose photo and video folders" again and tap "Allow". If you had chosen "Don't ask again", allow "Storage" in the device's "Settings" → "Apps" → "ReusePhotoFrame" → "Permissions" |
| The tree shows "Device storage was not found" (Android 4.3 to 10) | The device storage cannot be read. If the device is connected to a computer as "USB storage", disconnect it. Restart the device |
| The SD card does not appear (Android 4.3 to 10) | On some models the location of the SD card cannot be found. It cannot be chosen for now; please tell the developer the model name |
| Tapping a folder name only makes "＋" disappear and nothing appears | There are no more folders inside that folder (or the device's rules do not allow looking inside). If it has photos, just check that folder |
| After choosing By date taken, it stays on "Reading photos…" for a long time | Each photo is opened to read the date it was taken. With many photos, this takes time on older devices. Wait, or choose Shuffle or By name as the order on the settings screen |
| Counting takes a long time | With many photos, it takes time on older devices. Unchecking folders you don't show makes it faster (unchecked folders are not read) |
| "Start slideshow" cannot be tapped | Wait until the photos have been counted. If it still cannot be tapped after counting, there are no photos or videos in the locations |
| The slideshow shows "There are no photos or videos to show. Tap the screen and choose the folders again from "Settings"" | The photos and videos were deleted, the SD card was removed, or none of them can be read or played. Tap the screen, choose "Settings" in the menu, and check the number of photos |
| The settings screen shows "Cannot count because the NAS is not reachable. Please check the NAS power and Wi-Fi" | The photos and videos are only on a NAS, and the NAS cannot be reached. Check the NAS power and Wi-Fi, and reopen the settings screen to count (no need to choose the locations again) |
| "(not reachable)" is shown after the NAS name | The NAS is off, the device is not on the home Wi-Fi, or the NAS password was changed. Check the power and Wi-Fi and tap the name (to read it again). If you changed the password, long-press the name and choose "Change user name and password" |
| The slideshow shows "Cannot reach the NAS. Please check the NAS power and Wi-Fi. The photos will appear once it is reachable" | The NAS is off or asleep, or the device is not on the home Wi-Fi. Once the power and Wi-Fi are fine, it starts within a minute. **If it is shown even though the power and Wi-Fi are fine**, a location folder on the NAS was renamed or deleted, or the NAS password was changed. Tap the screen, choose "Settings", and choose the photo and video folders again on the tree screen (for the password, long-press the NAS name and choose "Change user name and password"; for a folder, "Remove" the NAS and add it again) |
| NAS photos no longer appear in the slideshow (only the device's photos do) | The NAS cannot be reached (same as the row above). Once it can be reached, its photos are shown from the next round |
| The screen goes black for about 20 seconds at a NAS video, then moves on | Reading from the NAS is too slow and playback does not start. On older devices over Wi-Fi, large videos (4K, etc.) may not be read in time. Make them smaller (an H.264 mp4 at Full HD or less), or remove them from the locations. If device videos play but NAS videos don't, also check that the NAS can be reached (rows above) |
| Some photos are not shown | Broken photos and photos in other formats (§1) are skipped. Check that they open on a computer |
| The screen goes black for about 20 seconds at a video, then moves on | There is a video that does not start (or freezes). The app waits 20 seconds and skips it. It tries again every round, so the screen goes black every time. Convert it to an H.264 mp4 or remove it from the locations (§1) |
| The screen does not turn off at night (after the timer's stop time) | Check whether the screen is black. If it is, the device's screen timeout is set to "Never". Set it to 1 to 30 minutes in the device's "Settings" → "Display" ("Timer" in §5). If it is not black, check on the timer screen that "Use the timer" and that day are checked, and that the device's time is correct |
| The slideshow does not appear after turning the device on, even within a start time slot | Wait about 2 minutes. If it still does not appear, the device's battery-saving feature is stopping it (HUAWEI, etc.). Tap "Open auto-launch settings" on the timer screen, or allow "Auto-launch" for this app in the device's "Settings" → "Battery" → "App launch" or similar ("Timer" in §5). Until it is allowed, open the app once after turning the device on, and the screen will turn on from the next start time |
| The slideshow does not appear in the morning (at the start time) | On Android 10 and later, check whether the timer screen shows "To turn the screen on at the start time…", and if it does, tap the button to allow it. Also check on the timer screen that "Use the timer" and that day are checked, and that the device's time is correct |
| After choosing "Show today's events", the account list or the events do not appear | In the device's "Settings" → "Accounts" → "Google", check that "Calendar" sync is on for that account. Right after signing in, wait a few minutes and choose again. If today's events do not appear in the calendar app either, the device's sync has stopped; open that account and tap "Sync now" ("Today's events" in §5). If the events appear in the calendar app but not here, check that the calendar is set to "show" in the calendar app |
| "Events cannot be shown because there is no permission to read the calendar" is shown (Android 6.0 and later) | Tap "Events: Off" again, choose "Show today's events", and tap "Allow". If you had chosen "Don't ask again", allow "Calendar" in the device's "Settings" → "Apps" → "ReusePhotoFrame" → "Permissions" |
| Events do not appear on an older device (Android 4.x) | Google account calendar sync worked even on an Android 4.3 device (2026-12-08). But if auto-sync is off, events do not arrive. Turn on auto-sync in the device's "Settings" → "Accounts", or tap "Refresh" in the calendar app's menu. Check that today's events can be seen in the calendar app. If you cannot add a new account, choose one that is already on the device ("Today's events" in §5) |
| The user manual or privacy policy in "About this app" does not open, showing "Your connection is not private" or similar (devices older than Android 7.1) | Older devices cannot verify the certificate of the site hosting the pages (GitHub Pages) (confirmed with Chrome on an Android 4.3 device on 2026-12-09. It is not a problem with the app; see the notice shown before opening). Open the same pages ([User manual](https://publicappssuu.github.io/ReusePhotoFrame-Docs/en/manual/), [Privacy policy](https://publicappssuu.github.io/ReusePhotoFrame-Docs/en/privacy-policy/)) in the browser of a smartphone or computer |
| Some videos are not shown | Videos the device cannot play are skipped (§1, §5). Older devices may not play videos from newer smartphones (H.265, etc.). Convert them to H.264 mp4 on a computer or similar |

## 7. Photos and personal information
{: id="7-photos-and-personal-information"}

For details, see the [Privacy policy](https://publicappssuu.github.io/ReusePhotoFrame-Docs/en/privacy-policy/) (it can also be opened from "About this app" on the settings screen).

- This app **only reads** photos and videos. It never changes or deletes them
- Photos and videos are not sent outside the device (to the internet)
- Settings such as the chosen locations are not included in Android backups (to the cloud or when transferring to a new device). Choose them again on a new device
- The NAS user name and password are kept inside this app (not encrypted; §4). If you sign in with **a NAS user that can only read the photos**, the photos on the NAS cannot be deleted or changed even if the credentials leak from the device
- The app talks to the NAS only inside the home LAN. Nothing is sent to the internet
- Today's events are **only read** from the device's calendar (events are never added or deleted). Events and account names are not sent outside the device. Signing in to Google is done on Android's screens, and this app never sees the password
- NAS videos are played through a relay inside the app. The relay **can be reached only from inside this device**, so other apps cannot read what is on the NAS
