# Linecast

Linecast puts your Android phone's screen on your Windows PC over a USB cable, with sound, and lets you use your PC's mouse and keyboard on the phone. I made it to play phone games on a big screen, but it works just as well for anything else you do on your phone.

Everything goes through the cable. Nothing is sent over the internet.

**[Download the latest version](https://github.com/SreerajSK990/linecast-releases/releases/latest)**

## What you need

- A Windows 10 or 11 PC
- An Android phone with Android 11 or newer
- A USB cable that carries data (some cheap cables only charge)
- adb, Google's small tool for talking to Android phones (see below)

## Getting started

### 1. Get adb

Download **SDK Platform-Tools for Windows** from Google: https://developer.android.com/tools/releases/platform-tools

Unzip it, and copy these three files into the same folder as `Linecast.exe`:

- `adb.exe`
- `AdbWinApi.dll`
- `AdbWinUsbApi.dll`

If you already have adb installed (with Android Studio, for example), you can skip this. Linecast will find it.

### 2. Turn on USB debugging on your phone

You only do this once.

1. Open **Settings**, then **About phone**, and tap **Build number** seven times. The menu for this can be in a slightly different place on your phone; searching Settings for "build number" finds it.
2. Go back to Settings and open **Developer options**.
3. Turn on **USB debugging**.

### 3. Put Linecast in a folder of its own

Make a folder like `Documents\Linecast` and put `Linecast.exe` (and the adb files) in it. Don't use Program Files: Linecast updates itself, and Windows doesn't let it change files there.

### 4. Open it

The first time, Windows may say **"Windows protected your PC"**. That's because Linecast is new and isn't signed with a paid certificate yet. Click **More info**, then **Run anyway**.

Plug in your phone. It will ask whether to trust this computer: tap **Allow**. When Linecast shows your phone's name, press **Start stream**.

## Two ways to stream

You pick one on the **Stream** page.

- **Phone app.** Linecast installs its own small app on your phone and streams through it. Android asks you to tap **Start now** every time a stream starts.
- **No app.** Nothing opens on your phone and Android doesn't ask anything. This works best on Android 13 and newer.

Both look the same on the PC. Try No app first; if it gives you trouble on your phone, use Phone app.

## Quality

The **Quality** page has three presets, measured for your phone the first time you connect it:

- **Smooth**: the highest frame rate your phone can keep up with.
- **Balanced**: a middle ground.
- **Sharp**: the biggest picture at 60 frames a second.

**Custom** lets you type your own size, frame rate and bitrate. If your phone can't do exactly what you typed, Linecast picks the closest thing that stays smooth and tells you what it changed.

**Shape** decides the shape of the picture. Leave it on **Phone's screen** unless you need something else, and you won't get black bars.

## Mouse and keyboard

On the **Mouse & keys** page:

- **Touch**: your mouse acts like a finger. Click to tap, drag to swipe. Right click is Back, middle click is Home, and Ctrl + drag pinches.
- **Device**: the phone sees a real mouse and keyboard, as if you'd plugged them in. Click the video window to capture the mouse, and press **Right Alt** to get it back.

You can change the keyboard shortcuts on the **Shortcuts** page.

## Updates

Linecast checks for a new version a few times a day. When there is one, it downloads it in the background and tells you it's ready. You can restart right away or carry on and get the new version the next time you open Linecast. After an update, it shows you what changed.

Every update is signed. If a download doesn't carry my signature, Linecast deletes it instead of running it. You can turn automatic updates off on the **Video & sound** page.

## If something doesn't work

**"No phone" even though it's plugged in.** Check that USB debugging is on, try a different cable or USB port, and unlock your phone.

**"Allow this PC".** Unlock your phone and tap Allow on the message about USB debugging. If you don't see it, unplug the cable and plug it back in.

**"adb is missing".** Copy the three adb files next to `Linecast.exe` (see step 1).

**The picture is choppy or the frame rate is low.** Close any other screen mirroring app, on the PC and on the phone. They hold on to the phone's video encoder even when they're in the background, and Linecast then has to use a smaller setting. If it's still choppy, try the Smooth preset.

**No sound.** In Phone app mode, make sure Linecast is allowed to record audio on your phone. Some apps don't allow their sound to be captured at all.

**The phone's screen stayed in a strange shape.** That only happens if Linecast closed in the middle of a stream while "Phone matches this shape" was on. Open Linecast again and it puts the screen back.

## Questions and problems

Open an issue on this page and tell me your phone's model and what happened. A copy of `%LOCALAPPDATA%\Linecast\linecast.log` helps a lot.
