# LineageOS for PCs: updates

This repository is where an installed LineageOS for PCs finds its updates. The **System updates** app
(Settings > System > System update) reads `updates.json` from here, compares it with the system that is
running, and offers what is newer.

## How updating works

There are two kinds of download, both a single `.tar` file signed by the project:

- **Updates** replace the whole system, its kernel and its boot files. They are published on SourceForge
  ([capivaos/OTA](https://sourceforge.net/projects/capivaos/files/OTA/)), one file per edition: with Google
  services (`gapps`) or with microG (`microg`).
- **Patches** are small fixes for one specific version, usually for a reported issue. They are published as
  releases of this repository. A patch only applies to the version it was made for, and an update removes
  all patches (their fixes are part of the next version).

To update:

1. Open **Settings > System > System update** (or the **System updates** app).
2. Tap **Check for updates**. The app downloads the file and checks its size and checksum. You can also
   download the file yourself and use **Install from a file**.
3. The app checks the file's signature, then prepares the new system next to the current one. Your apps,
   files and accounts are not touched.
4. Restart. While the computer starts, a screen with the capybara says the system is being updated. This
   takes a few seconds.

If something goes wrong after an update, pick **previous system** in the boot menu (under the LineageOS
entry's more options): it starts the version you had before, with its own kernel. The previous version is
kept until the next update.

A patch is applied the same way (Patches > Apply a patch, or Check for updates). If any patch fails to load
at boot, none of them is used and the system starts as it was, without them. Patches can be removed from the
same screen.

## Changelog

### 20261218-1727

- **Install ISO**: lineage-pc-combined-20261218-1727.iso, also at https://download.capivapp.com.br/ISO/lineageos-pc-latest.iso. For Google apps, install the Google apps add-on during setup or later from System updates
- **Security**: Android security patch level 2026-12-01, with the December fixes from LineageOS.
- **Lid**: closing the lid with a monitor connected moves the desktop to the monitor again, and PCs without a lid (desktops) keep every screen on (#279).
- **CPU**: Intel and AMD processors get their microcode updates at boot (#422).
- **Battery**:
  - A MacBook Air with a worn battery shows 100% when it is full (#408).
  - SSDs keep the power saving state their firmware gave them on battery (#410).
- **Touchpad**: pinch to zoom starts at a natural finger distance (#410).
- **Tablet mode**: folding a convertible turns on tablet mode from the first fold after each start, with the on-screen keyboard (#414).
- **Bar**:
  - Changing the bar layout no longer asks for the PIN again.
  - The panel of the single bar has the right height (#410).
  - The keyboard language chip follows the selected language (#369).
  - The network speed indicator takes the look of the clock and keeps its width.
- **Notifications**: the close button of a pop-up notification stays while the pointer is over it (#419).
- **Screenshots**: the taskbar stays in place while a screenshot or recording is set up (#423).
- **USB Wi-Fi**: dongles that start as a driver CD switch to Wi-Fi more reliably (#418).
- **Apps**: an app whose helper process fails to start no longer holds up every other app start.
- **Key mapper**: fire and aim at the same time with the aim key held (#290).
- **CapivaConnect**: file transfers show progress, completion and failure notifications.
- **Memory**: dumpsys meminfo shows each app's Java and native memory again, instead of counting it as unknown.

### 20261218-0710

- **Install ISO**: lineage-pc-combined-20261218-0710.iso, also at https://download.capivapp.com.br/ISO/lineageos-pc-latest.iso. For Google apps, install the Google apps add-on during setup or later from System updates > Add-ons.
- **Linux apps**:
  - New containers come with sound and graphics ready: PipeWire with the Pulse server, and Mesa for OpenGL, Vulkan and video. Older containers can add them from the Terminal.
  - Apps opened from Start, the taskbar or Open with follow Android's VPN, like the ones started from the Terminal.
  - A window opens on the screen it was launched from, and an app typed in the Terminal opens on the Terminal's screen.
  - Dragging from a Linux app shows the app's icon.
- **Intel**: hardware video decoding and encoding on older Intel GPUs (Sandy Bridge, Ivy Bridge, Haswell, Bay Trail).
- **AMD**:
  - Screen recording and video calls work on older AMD GPUs with VCE 2 (#279).
  - PCs with two AMD GPUs draw and decode video on the GPU that drives the screen (#398).
- **Touchpad**: the ALPS DualPoint pointer no longer shakes (#403), and taps work on the Dell Chromebook 11 3189 (#396).
- **Sound**: Chromebooks with the RT5650 codec play sound (#395).
- **Mouse**: wireless mouse receivers with media keys no longer go to sleep every few seconds on battery (#416).
- **Live USB**: the live session starts the system of its own ISO when an older install is on another disk (#290).
- **Bar**:
  - With the single bar, a swipe down closes the notifications and quick settings panels (thanks, postadelmaga).
  - The hidden top bar no longer shows a strip of its icons at the top edge.
- **Diagnostics**: the logs carry per-thread CPU use and a short trace, to find what keeps a PC busy (#351).
- **Translations**: Simplified Chinese across the system apps (thanks, zeroxsama).

### 20261217-1600

- **Install ISO**: lineage-pc-combined-20261217-1600.iso, also at https://download.capivapp.com.br/ISO/lineageos-pc-latest.iso. For Google apps, install the Google apps add-on during setup or later from System updates > Add-ons.
- **Google apps add-on**: the Play Store and Google's Clock no longer close on PCs that were already in use before the add-on was installed (#409).
- **Install**: installs on a FAT32, exFAT or NTFS partition work (#410).
- **Bluetooth**: the bars show the battery of connected Bluetooth mice, keyboards and headsets (#357).
- **Keyboard**: the language chip in the bar shows right after signing in, without a restart (#369).
- **Settings**:
  - Power opens again.
  - Internet lists every Ethernet port with its real state and name, in order, and each one has its own IP settings.
- **Memory**: a custom zram size in Settings is now applied (#326).
- **Sleep**: PCs whose NVMe disk is slow to suspend no longer stay frozen at sleep (#351).
- **NVIDIA**: older NVIDIA GPUs (Kepler) using nouveau recover from a GPU hang instead of restarting the session (#340).
- **Wi-Fi**: the first Mobile Demand Flex10 tablet gets Wi-Fi (#407).
- **ARM apps**: apps that use TensorFlow Lite or LiteRT, such as TikTok, no longer close a few seconds after start (#402).
- **Terminal**: Simplified Chinese translation (thanks, zeroxsama).

### 20261217-0910

- **Install ISO**: lineage-pc-combined-20261217-0910.iso, also at https://download.capivapp.com.br/ISO/lineageos-pc-latest.iso. For Google apps, install the Google apps add-on during setup or later from System updates > Add-ons. PCs with the Google apps edition get this update with the add-on in the same step.
- **Virtual machines**: installs and starts on Proxmox and VMware disks behind virtio-scsi or VMware's SCSI controllers (#358).
- **Touchscreen**: Settings > System > Touchscreen turns off the built-in touchscreen, for a screen that reacts to touches you did not make. It stays off after sleep and restart (#400).
- **Touchpad**:
  - It can turn off while a mouse is connected (#357).
  - A three-finger swipe sideways switches desks. Touchpad settings can set it back to Back (#351).
- **Desks**: "Move to new desk" in the window menu, and "Open in new desk" in an app's menu on the taskbar (#351).
- **Users**: someone added on the login screen or in Settings > Users gets the PC setup on their first start.
- **Linux apps**: the window's close button and Alt+F4 close the app again (#399).
- **Key Mapper**:
  - The aim fires and frees the mouse like BlueStacks: set a fire point, hold the fire button while aiming, and press X to free the mouse (#2).
  - Clicks outside the game (taskbar, Start, other windows) stay mouse clicks (#383).
- **Apps not responding**: the "isn't responding" dialog no longer comes back after the app was closed (#229).
- **NVIDIA**: laptops with an NVIDIA GPU that has no display outputs no longer hang at start (#357).
- **AMD**: the pointer has no artifacts on older AMD GPUs (Radeon R5 and others with a DCE 8 display engine) (#279).
- **Vulkan**: Intel (Haswell and Broadwell) and AMD report Vulkan 1.2 and 1.3 instead of 1.1.
- **Intel**: holding the power button works on PCs whose power button goes through Intel HID (#405).

### 20261216-1607

- **Google apps as an add-on**: the install ISO is now a single combined image, lineage-pc-combined-20261216-1607.iso. For Google apps, install the Google apps add-on during setup or later from System updates > Add-ons. The add-on brings Play services, the Play Store, Chrome and the Google apps, the same set as the Google apps edition.
- **One update for everyone from now on**: this is the last update built in two editions. From the next one, PCs with the Google apps edition get the same update as everyone else, with the Google apps add-on installed in the same step, so nothing changes for you. Older versions first update to this one and then continue.
- **Version**: Settings > About and System updates show the full version with date and time, for example 20261216-1607.
- **Latest ISO link**: the newest install ISO is always at https://download.capivapp.com.br/ISO/lineageos-pc-latest.iso.
- **Files**:
  - Google Drive, OneDrive, Dropbox and Nextcloud in the Network section. Each one has steps on screen to connect it, and you sign in through the browser.
  - Keep a cloud folder offline, synced on Wi-Fi, with both copies kept when a file changed on both sides.
  - Cloud folders show in other apps' file pickers.
  - Network shares (SMB, NFS, SFTP, FTP, WebDAV) stay connected for every user, not only the first one. `DOMAIN\user` and `\\server\share` work as typed (#388).
- **Fans**: Settings > System > Power > Cooling has a fan mode (Automatic, Quiet, Balanced, Performance or your own curve) on PCs whose fans can be controlled, and a "Fan now" row with the current temperature and speed (#283).
- **Memory**: Settings > System > Power > Memory can turn compressed memory (zram) off, leave it automatic, or pick 25%, 50% or your own size (10 to 100% of RAM). It applies after a restart (#326).
- **Sound**:
  - The output you pick in the output switcher is remembered after a restart and when you plug it in again (#317).
  - Headphones on Dell laptops with a combined jack no longer play on the speakers at the same time, and sound no longer stops (#387).
- **Shortcuts**: in Settings > System > Keyboard > Physical keyboard > Keyboard shortcuts you can change, add a second key, turn off or reset any system shortcut. A key already in use asks first (#376).
- **Windows**:
  - Always on top from the window menu or with Win+Shift+T.
  - Maximized windows resize when you switch the taskbar's auto hide (#387).
- **Taskbar and panels** (#346):
  - The clipboard history no longer takes focus from the open window.
  - With a single bar, quick settings and notifications open over their icons.
  - A new option makes the floating bar opaque while a window is maximized, in Settings > System > Taskbar, under Transparency and blur.
- **Phone mode**: Settings > System > Device for Play Store > Apps has All apps, with a list of apps that keep seeing this PC. System apps and Google services always do (#351).
- **Digital Wellbeing** is included with Google apps (the Google apps edition and the Google apps add-on).
- **Touchpad**: tap and then drag to move windows or select text is on by default. You can turn it off in the touchpad settings.
- **Touchpad**: the fold keys of the Lenovo Flex 5 no longer leave the touchpad off. The update turns the touchpad back on once (#357).
- **Sleep**: closing the lid sleeps again when an app left a hidden virtual screen open (#351). The three finger swipe up opens Overview every time (#351).
- **Graphics**:
  - Chrome no longer flickers on older Intel graphics (Haswell, Broadwell) (#387).
  - Vulkan apps report the real Vulkan version of the GPU, and Vulkan stays on for Intel and NVIDIA after boot (#378).
  - PCs and virtual machines without 3D graphics draw the screen much faster (#358).
  - Older GPUs without Vulkan use the right graphics path for apps that ask for it (#229).
  - Screen recordings on NVIDIA cards with nouveau no longer get diagonal streaks. Kepler GPU stalls now write diagnostic lines to the logs (#340).
- **Power button**: PCs whose firmware sends power button presses along with USB wake events no longer shut down or sleep by themselves (#381).
- **Ethernet**: the Ethernet port on battery no longer stays without a link after the cable goes in (#389).
- **Linux apps**:
  - An app installed both as a package and as a Flatpak shows twice, with "(Flatpak)" on one of them and each with its own icon.
  - A new container can have its own home folder, with your Android files in /mnt/android and the Linux home visible in Files.
  - Arch Linux containers set up their package keys on the first start.
- **Key mapper**: hold the fire button and move the mouse to aim and control recoil, like other emulators do. "Mouse clicks as touch" for games that ignore the mouse (PcKeyMapper #2, #383).
- **Diagnostics**: logs include the Intel GPU error report after a GPU hang (#387).

### 20261215-1639

- **Start**: Linux apps keep their own icons and names in Start and in All apps (#368). The Start menu opens smoothly with blur (#370).
- **Top bar**: the keyboard language shows on the bar again, with its language code (#369). The calendar closes without leaving a blur behind, and in two-bar mode it drops from under the bar like the other panels (#346, #370). The clock gets a rounded highlight on hover (#370).
- **Taskbar**: choose how many pinned apps fit before the rest go into a folder: 10, 15, 20 or Automatic (#357).
- **Files**: on a touchscreen, a long press selects with checkboxes, dragging after it selects several items, and selected files can be dragged into other apps (#357).
- **CapivaConnect**: on by default. Turning it off in Settings keeps it off.
- **Wi-Fi**: Broadcom cards that need b43 firmware, such as the BCM43228, download it on the PC the first time it's online on a network that isn't metered (#367).
- **MobileDemand Flex10A**: the screen starts in landscape and touch follows the rotation (#294).
- **USB DACs**: a DAC connected at a cold boot plays without replugging (#317).
- **Sleep**: with Sleep trace on, the PC still goes to sleep (#326).
- **Key mapper**: aim keeps the virtual finger down and follows the mouse past the screen edges, as in emulators (PcKeyMapper #2).
- **AMD laptops**: overlay planes on the built-in screen are off again, which stops the resets some AMD laptops had in 20261215-1116 (#351).

### 20261215-1116

- **Media controls on the bar**: hovering the media chip slides in previous, play or pause, and next. A click on the title still opens the player.
- **Panels**: the clipboard history, the calendar and the media player drop from the top bar with two bars and rise from the bottom bar with one, all with the same motion. The Start menu rises from the taskbar. Closing the clipboard no longer flashes the bars (#346).
- **Taskbar**: the button that hides the taskbar no longer sends you to the lock screen (#298).
- **Overview**: swipe a window up to close it, or right-click, long-press or press Shift+F10 on it to get App info, Screenshot and Close. A window can be dragged with the mouse (#357).
- **Bubbles**: long-press an app in the launcher to open it as a bubble (#357).
- **Live updates**: the arrow on a live update expands it instead of opening the app, and the card follows the app's updates (#357).
- **System updates**: a What's new button shows the changes before you update (#364).
- **Installer**: makes a boot partition on MBR disks too, and shows free space on a disk as a tile you can install into. A folder install now checks for the space the unpacked system really needs (#361).
- **Virtual machines**: Proxmox's Standard VGA and VirtIO-GPU without 3D show the desktop (#358).
- **NVIDIA on nouveau**: texture clears no longer hang the GPU, and a lost GPU channel no longer crashes SurfaceFlinger with a jump back to the login screen (#340).
- **Intel and AMD laptops**: Vulkan runs on the GPU that drives the built-in screen, so Vulkan apps no longer show stripes (#233).
- **USB DACs**: with bit-perfect on, the volume keys set the DAC's own volume, so the signal stays untouched and the level still goes down. Hardware volume controls follow the dB scale (#355).
- **Sound**:
  - The ASUS T100TA and other Bay Trail PCs with an RT5640 codec play through the speakers and the headphone jack (#350).
  - On sound cards with front and rear mic jacks, the mic you plugged in last is used, based on a patch by WANID01 (#342).
- **Touchpad**: the Surface Pro 7+ Bluetooth Type Cover touchpad works (#354).
- **Linux apps**: the mouse keeps moving after a game captures the pointer, such as Roblox in Sober (#353).
- **Sleep**:
  - A PC on AC power no longer wakes up seconds after going to sleep (#323).
  - Diagnostics > Logs has a Sleep trace switch. If the PC hangs in sleep, the next start names the device it stopped at (#326).
- **Wi-Fi**:
  - A new Wi-Fi power saving switch in Network preferences, on by default. Turn it off for game streaming (#325).
  - Wi-Fi no longer keeps waking a sleeping PC when it can't scan with the screen off (#351).
- **Battery**:
  - NVMe power saving stays on on battery, except on the one Samsung SSD that needed it off.
  - AMD panels save power on battery (ABM).
  - The built-in screen uses overlay planes when it is the only display, so open windows cost less to draw.
  - The camera no longer copies each frame through the GPU.
  - AMD screens with variable refresh can switch to video rates without a blank.
  - The Diagnostics app updates its numbers less often (#351).
- **Hard disks**: the system image is read with direct I/O, and on a spinning disk the login screen's apps wait for you to sign in, so the first minutes after boot are less slow (#229).
- **Chromium apps**: Chrome's sandbox can use Landlock (#229).
- **Key mapper**: aim responds to small moves right away, and the mouse comes back after a match even if the key mapper stopped while aiming (PcKeyMapper #2, #3).
- **Diagnostics**:
  - Logs include a power report, a display report and the ACPI tables.
  - Volumes are no longer hidden as locations, and addresses from the geocoder are hidden.
- **Languages**: Russian in the installer and Diagnostics, thanks to abdurrohmanc1k-usm.

### 20261214-1847

- **Media player**: a new player opens from the bar's media chip and sits in the notification shade. It takes its colors from the album art, has dots to switch between apps that play, a wavy progress line, the output in use and the next items of the queue. The chip is now a small pill with a moving equalizer and the title. Quick settings no longer repeat the player.
- **Status bar icons**: a new icon set for Wi-Fi (5 levels), VPN, battery and the other status icons.
- **Taskbar**: optional button to hide the taskbar, next to Back, Home and Overview (#298). Separate auto hide switches for the taskbar and the top bar (#313). The bar no longer crashes after a monitor is unplugged with auto hide on (#337). The Start button keeps its space from the screen edge in the classic layout. The right-click menu opens just above the bar, the Start menu opens without a flash, and its search box stays round (#346). No faint strip behind the taskbar in Overview (#205). Taskbar sizes are now named Small, Medium and Large.
- **Start search**: one Enter opens the top result, and Settings pages and your files show up under the apps (#348).
- **Keyboard**: Win+V opens the clipboard history, Win+A opens quick settings, and the Copilot key opens the assistant (or the list to pick one) instead of turning the touchpad off (#345, #347).
- **Glass**: the calendar and the clipboard panel are frosted like the other panels when Transparency and blur is on.
- **USB sound**: a USB DAC that only plays is no longer reconnected at boot. With bit-perfect on, the volume keys no longer change the signal, and 24-bit audio stays bit-perfect (#317). A USB DAC stays connected next to USB microphones, the microphone follows a KVM switch, and a remote's microphone ranks below a real one (#335).
- **Speakers**: the speaker amplifier gets the real volume on HDA sound cards, such as the Huawei HZ-W19 (#322). Sound on Bay Trail and Cherry Trail tablets with the Intel DSP, such as the Chuwi Hi12 (#328). Speaker and levels on the MobileDemand Flex10A (#294).
- **Display**: pick the refresh rate in Settings > Display (#317). Auto rotation works on PCs with an accelerometer (#273), and the built-in screen has its manual rotation option again (#341). NVIDIA cards on nouveau no longer freeze the screen on monitors such as 1680x1050 (#340).
- **Huawei HZ-W19**: volume buttons work, Wi-Fi that did not come up at boot gets a second try (any PCI device), and the Bluetooth firmware is downloaded on the PC (#322).
- **MobileDemand Flex10A**: the dock keyboard no longer falls asleep, and the touchscreen works with its firmware downloaded on the PC (#294).
- **Sleep**: a PC put to sleep with the lid or the power button goes into deep idle at once, and Android can read why the PC woke up (#323, #326). Apollo Lake: in Default mode the power limit goes back to the firmware's value on battery (#304).
- **MacBook**: the Wi-Fi of a MacBook Air scans only the channels Android asks for, so games and streams no longer lag every few minutes (#325). The FaceTime HD camera logs each sleep and wake, and a stuck device during sleep is named in the next boot's log (#326).
- **AMD**: no more boot loop on CPUs with a faulty RDRAND, such as the Athlon 3150U.
- **Files**: phones and cameras on USB (MTP and PTP) are listed under Devices, and the USB notification opens for the user who sees it (#344).
- **Diagnostics**: logs now include alarms, wake locks and wake reasons, and hide the Wi-Fi network name (#323, #338). Google apps edition: a button in Diagnostics > Google certification clears the Google data and asks for a new ID (#331).
- **Screen reader**: eSpeak voices reach every user without opening any window.
- **Root**: PcRoot ignores overlays and no longer passes root to a reinstalled app (#329).
- **Key mapper**: separate X and Y sensitivity (#324), repeat fire, key labels over the game, scroll, drag, pinch and free look, up to 8 layouts per game, gamepads, and MOBA style skills.

### 20261213-1828 (microG edition)

- The same changes as 20261213-1504, for the microG edition.

### 20261213-1504

- **Taskbar**: opening Task Manager or Taskbar settings from the right-click menu no longer leaves the screen ignoring clicks (#318, #313). Apps that are open but not pinned show their window preview on hover, with the arrow pointing at the icon (#315, #320). Auto hide works next to the dock.
- **New taskbar options**: separate notification and quick settings panels, floating bar on or off, and a floating bar that attaches to the edge while a window is maximized (#315).
- **Full screen**: full screen from the window menu or F11 keeps the window in its desktop, hides the bars, brings the title bar back at the top edge and keeps the app in the taskbar (#315, #313).
- **Windows and desktops**: Alt+F4 closes the focused window. Drag a window onto another desktop in Overview. The Overview buttons no longer overlap a window on small screens. In the app drawer, a mouse drag moves apps into folders (#315).
- **Notifications and menus**: the close button of a pop-up notification no longer covers the expand button, the Switch user icon matches the other power icons, and the two-bar calendar opens under the bar (#315).
- **Login screen**: new Settings > System > Login screen page to hide Guest and Add user, pick a default user and go straight to its sign in (#313).
- **Linux apps**: closing a window asks the app first, so it can offer to save; a hung app gets a "not responding" dialog. Games that switch to full screen get it. Flatpak installs and runs apps without sudo. The Terminal has back buttons on its pages (#315).
- **Web apps**: "Install app" in Chromium installs the site as an app with its own icon and window.
- **Sound**: the built-in microphone works on AMD laptops with a separate microphone card (#303), and a headset microphone on the 3.5 mm jack is used when plugged in (#292).
- **Play Store**: updates install on a data folder install whose partition lacks fs-verity (#311). Phone profiles now apply to the apps they mark (#229).
- **Displays**: "Use only the external display" turns the built-in screen off and moves the bars to the monitor, and a Steam Deck's own screen is no longer listed as external (#283). External monitors on Intel plus NVIDIA laptops no longer lag.
- **Video**: AV1 videos no longer crash the video decoder in Chrome (#296).
- **Sleep**: the ELAN touchpad of the ASUS E402NA works after sleep without a reset (#301), and the sleep mode setting applies at once.
- **ISO**: boots from Ventoy again.
- **Security**: a lock by the screensaver can no longer be skipped by a restart of the system interface.

### 20261212-2227

- **Login screen**: after you sign in with a PIN, password or pattern, the lock screen no longer asks for it a second time when your account uses another taskbar layout.

### 20261212-2023

- **Screen reader, Google apps edition**: Ctrl+Alt+Z starts TalkBack on the login screen and on a PIN lock screen.
- **HDMI and DisplayPort sound**: sound reaches the monitor (#283). It shipped as a patch for 1256 and is now built in.
- **AMD**: a display that dropped out with DMUB timeouts, or failed link training with a pen display, stays up (#300). It shipped as a patch for 1256 and is now built in.
- **ASUS E402NA**: the ELAN touchpad works after sleep (#301).
- **Steam Deck**: the built-in accelerometer and gyroscope work, so the screen rotates and games can use motion (#283). A USB or Bluetooth gamepad no longer becomes the PC's rotation sensor.
- **Taskbar**: a new right-click menu in light and dark, Taskbar settings opens the Taskbar page, and the navigation buttons hide in gesture mode (#285).

### 20261212-1256

- **Login screen**: a new design with a PIN or a pattern on the panel, the lock screen wallpaper and an optional shuffled PIN pad. The screen reader on the login screen uses Backtalk.
- **Keyboard**: the Japanese 109A layout is listed for an English keyboard too (#287).
- **MacBook with apple_gmux.igd=1**: sound works and the PC powers off (#277).
- **Display**: a monitor that lists its own resolutions offers only those in Display size; scaled sizes stay for single-mode panels (#278). Random black flashes on some GPUs are gone (#296). New option to use only the external monitor (#283).
- **Rotation**: only the PC's own screen follows the rotation sensor, not an external monitor (#273).
- **Wi-Fi in live mode**: Intel cards such as the Dual Band Wireless-AC 7265 work from the USB stick again (#290).
- **ASUS T100TA dock**: the keyboard and touchpad of the dock work, and the SDIO Wi-Fi comes up at boot (#288).
- **Mobile Demand Flex10A**: Wi-Fi and Bluetooth work (#294).
- **Mobile data**: an LTE modem gets its IP address and reconnects after a drop (#238).
- **Root Manager**: an uninstalled app no longer stays in the list (#295).
- **Terminal**: TalkBack and Backtalk read the screen, what you type and the new output (#292).

### 20261211-1911

Everything from the withdrawn 20261211-1508 (below), plus:

- **AMD**: Radeon RX 5000 graphics start again; the screen no longer restarts in a loop at boot (#282). The pointer stays clean on the other AMD GPUs (#279).
- **Intel**: video that an app reads itself (Call of Duty Mobile login background) no longer shows as stripes (#281).
- **Screen reader**: Ctrl+Alt+Z works on the lock screen and the login screen from the first use; the login screen has a screen reader button, and a reader turned on there stays on for the person who signs in.
- **Power**: a PC on the mains no longer shuts down when a worn battery reads 0% (#284).
- **Sleep**: a wake alarm no longer lights the screen on laptops such as the Dell Latitude 7490 (#286).
- **Steam Deck**: sound from the speakers and headset, touch follows the rotated screen, and the taskbar fits the screen (#283).
- **Files**: a long press opens the item menu.
- **Full screen**: an app that hides the system bars also hides the taskbar.
- **Taskbar**: the Start button no longer touches the screen edge in the Classic layout, and a right click on an empty spot opens Taskbar settings and Task Manager (#285).

### 20261211-1508 (withdrawn)

- **Withdrawn**: on Radeon RX 5000 graphics the screen restarts in a loop at boot (#282). The next version carries everything below plus the fix.
- **Display**: Settings > Display has Scale (Automatic, 100% to 200%) and Resolution with the modes the monitor offers (#278).
- **Taskbar**: a size option (Normal, Large, Larger) in Settings > System > Taskbar (#248).
- **Power**: apps that start or are touched get a short boost, games can ask for one (hint sessions), Balanced on AMD answers faster, Power saving lets the CPU go to its lowest speed, and a Quick Settings tile switches the power mode.
- **Intel**: video that an app reads itself (Call of Duty Mobile login background) no longer shows as stripes (#281), and Task Manager shows the GPU load.
- **Windows**: apps no longer open as a blank white window after Settings was closed several times.
- **Desktop**: the launcher no longer crashes in a loop at boot while the screen is locked; the Files quick viewer works again.
- **Hard disks**: less disk work at boot (#229).
- **microG edition**: the eSpeak NG voice speaks (from 20261211-1233).

### 20261211-1233 (microG edition)

- **Accessibility**: the eSpeak NG voice speaks again. Its native library was missing and its voice data was never unpacked; both are now in place from the first start, also in the live system from the USB drive (Russian included).

### 20261211-0956

- **Screen**: laptops whose built-in panel stayed black after 20261210-1618 start normally again (#276).
- **NVIDIA**: playing a video no longer restarts the screen on cards with the nouveau driver (#229).
- **AMD**: no more noise beside the mouse pointer (#279).
- **Surface Go 2**: sleep no longer fails because of the Type Cover, and the tablet no longer wakes up by itself (#270).
- **Wi-Fi**: Wi-Fi comes back by itself after the hotspot is turned off (#268).
- **Root**: Start Shizuku in Root settings starts Shizuku, and the Root manager no longer lists itself under Apps (#268).
- **Accessibility**: Ctrl+Alt+Z turns on the BackTalk screen reader again in the microG edition; PcViewer is the image editor and the quick viewer in Files again.
- **Mobile mode**: Googlebook device profiles, and This PC keeps Chrome for desktop.

### 20261210-0952

- **NVIDIA**: Vulkan on NVK for RTX 20 / GTX 16 and newer, with the GSP firmware those cards need (#257).
- **Single bar**: Auto hide bars no longer makes the screen flicker, and a bar option that keeps crashing the bar turns itself off (#261, #267). The clock sits before the status icons by default; Settings > System > Taskbar > Clock before the network icon turns it back (#249).
- **Video**: HEVC streams with WPP play on the hardware decoder (#259, #266).
- **Linux apps**: apps opened from the desktop get the current network's name servers (#262).
- **Desktop**: a new desktop starts with apps at the top left, the clock and date at the top right and the Trash at the bottom right (#195).
- **Keyboard**: Japanese (OADG109A) layout for physical keyboards (#263), and the laptop's touchpad key turns the touchpad off and on (#260).
- **Wi-Fi hotspot** works (#268).
- **Installer**: Encrypt data is back for a fixed size data file and for a data folder on ext4 (#186).
- **Old apps**: Settings > System > Install old apps, and 32-bit ARM apps such as Eloquence load their libraries (#208).
- **Surface Go 2**: the Type Cover touchpad on the 09B5 cover (#238). **Dell Latitude 7490**: power limits, Wireless debugging after a restart, Bluetooth during sleep.
- **Root**: `su` accepts the options libsu passes.

### 20261209-2232

- **Glass**: the taskbar, the top bar, the app library and the shade are translucent with blur, in your palette's colors. Settings > System > Taskbar > Transparency and blur turns it off (#248, #164).
- **Taskbar**: Back, Home and Overview show with gesture navigation too, the Start button has its pill and a divider, the navigation buttons can sit at the left or the right of the two bars, the single bar sits closer to the bottom edge, and the media player can be centered (#249, #164).
- **Overview**: Clear all at the top right, the windows' own pictures on the cards, no dark corners and no crash on the touchpad swipe (#205).
- **Shade**: the notification list no longer stays empty after the screen wakes (#245), clicks inside it and Clear all no longer close it on the single bar and the classic layout (#253).
- **Desktop**: choose the grid's columns and rows (#239), third-party icon packs, touch swipes start only at the screen edges (#243), games open as resizable windows (#240), and a video player in full screen stays in full screen when it shows its controls (#255).
- **Fonts**: choose the system font, or add your own, in Settings > Display > Font.
- **External displays**: Mirror built-in display on each display's tab (#242).
- **HDMI and DisplayPort audio** can be chosen as the output (#250).
- **Date and time**: Hardware clock in local time, for dual boot with Windows (#252).
- **Login screen**: an admin can remove a user from its pod (#256).
- **Video**: HEVC videos with WPP no longer crash the hardware decoder (#259).
- **Linux apps**: the Android keyboard types into them, file choosers, links, notifications, screenshots and printing go through Android (portals), Chrome for Linux decodes video in hardware, and windows fit their content without a black strip.
- **Legion Go 2**: controller and trackpad (#236). **Surface Go 2**: LTE modem and every APN field (#238).
- **NVIDIA**: the pointer and the screen buffers on nouveau (#229).
- **Startup menu**: your own kernel options that every update keeps, labels that never break inside a word (#203), and a UEFI install on GPT also boots in Legacy mode when it can (#237).
- **Logs**: the privacy filter hides every Wi-Fi name and MAC address.

### 20261209-1303 (Google apps edition)

- 20261209-1019 restarted in a loop on the Google apps edition: the Googlebook Clock had no permission allowlist. Fixed (#241).

### 20261209-1019

- **New look for the taskbars**: solid colors, the single bar floats with Back, Home and Overview at the left, the Start button and the apps in the middle and the status area at the right. **Dock mode** (Settings > System > Taskbar) centers the single bar or the two bars' taskbar and sizes it to what it holds. The classic layout has an icon-only Start button. Changing the layout keeps your windows open, in their place and size.
- **Overview works like GNOME's**: every window spreads over the whole screen in its order on the desktop, with its app icon under it, the title and close button on hover, Clear all at the top right, and arrow keys, Enter and Delete (#205).
- **CapivaConnect**, off by default (Settings > Connected devices): pair your phone over the local network with the CapivaConnect app. A phone button on the taskbar opens its battery, media, photos, messages and notifications, with replies from the PC. Files, links and the clipboard go both ways.
- **Linux apps**:
  - each app has its own taskbar icon (#227), with a jump list, App info, Uninstall, search keywords and categories;
  - Files offers Linux apps in Open with, and links and files opened in Linux go to Android;
  - Linux notifications show in Android, with their buttons and progress bar;
  - language, time zone, dark theme, accent color and pointer size follow Android;
  - Android's fonts, emoji and every script included;
  - AppImages run;
  - sound from several containers at once and the microphone;
  - touch, pinch on the touchpad and pen pressure;
  - apps that draw their own title bar, like VS Code, get only their own buttons (#226).
- **32-bit ARM apps** (armeabi-v7a) install and run, next to the 64-bit ARM ones (#208). **Install old apps** (Settings > System) lets apps made for very old Android versions install.
- **Google apps edition**: Google's Text, Calculator, Clock, Calendar, Photos and Viewer from the Googlebook replace ours, and Android doesn't ask which app to use after the update (#204).
- **Setup**: the location step asks for Google Location Accuracy on the Google apps edition and for microG's online location service on the microG edition (#224).
- **Desktop**: choose the icon size, and the grid follows the screen (#223). The Trash takes dropped files again and its icon is a plain grey can (#132, #165).
- **Files**: drag a tab out in any direction to its own window, or onto another Files window's tabs.
- **Updates**: an update that doesn't finish starting twice goes back to the previous system by itself. Patches made for another version are left out instead of stopping the start (#232).
- **Hybrid laptops with an Intel and an AMD GPU** draw with the GPU that drives the screen, which fixes the white or scrambled screen and the restart loop at startup (#192, #209, #233).
- **Settings** no longer closes in App languages (#219).
- **Surface Pro 9**: the IR camera works (#228), the front camera sends frames again (#130), and swipes keep going when the finger rolls (#222).
- **MacBook Air 7,2 speakers and microphone** work (#161).
- **Hard drives** use the BFQ scheduler, which keeps the desktop responsive on spinning disks (#229).

### 20261208-1001

- **Chrome, Brave and other Chromium browsers** draw pages again (#167, #196, #210).
- **High CPU use at idle** is gone: the network shares service kept a core busy, and Files can now connect to it (#212, #162).
- **Bluetooth on the Intel 7260** stays connected: the adapter no longer sleeps between uses, and a stray controller event no longer crashes Bluetooth (#167).
- **Hybrid laptops with the screen on the Intel GPU and an AMD GPU** draw with the GPU that drives the screen, which fixes the white screen with bands (#192).
- **Tablet mode** keeps the volume keys working, and **the screen locks as soon as it turns off**.
- **Terminal** has a scroll bar for the scrollback.
- **"Previous system"** in the startup menu boots with matching Wi-Fi and other drivers after a kernel patch (#189).
- **System update** can reinstall the startup menu, and the startup menu gets larger text on HiDPI screens and a new theme, both from the new ISO (#200, #203).

### 20261208-0310

- **MacBook Pro with two GPUs**: the panel stays on the Radeon at boot again, which fixes the black screen on the MacBookPro11,5. The Intel GPU switch is now an experimental startup menu entry (#189).
- **Hyper-V**: the drivers for Generation 1 and 2 virtual machines are included (disk, network, keyboard, mouse and display) (#202).
- **Full screen videos** in the desktop go back to their window when they leave full screen, without the bars on top or a separate card in Overview (#205).
- **Calendar in the status bar clock** opens events and days in your calendar app, or the store when there is none (#107).
- **Desktop Trash** takes files dragged from Files (#132), and **Overview** lines window contents up with their frames (#135).
- **Brydge 12.3 Pro+ touchpad**: tap to click and pointer speed stay right after suspend (by klaudi30i, #166).
- **Updater**: when the disk is full it says which partition and how much space it needs, and offers to remove the previous system (#206).
- **Sleep**: only the keyboard, power button and lid wake the PC, so touchpads, sensors, mice and network cards no longer wake it by themselves.
- **Samsung Galaxy Book 12**: speakers, OLED brightness and a Bluetooth address of its own (#154).
- **GApps edition**: Google's desktop Camera app replaces Aperture. Aperture no longer crashes on microG (#204).
- **Wallpaper picker** no longer closes when zooming the preview.
- **Diagnostics > Save logs** also hides Wi-Fi names and MAC addresses from Wi-Fi scan lines.

### 20261207-1737

- **Network shares in Files**: connect to SMB (Windows and Samba), NFS, SFTP, FTP and WebDAV servers. A connected share shows up as a folder in `mnt` of your storage, so every app can use it.
- **Pointer style** in **Settings > System > Touchpad & mouse > Mouse**: default, white, with a tail or with a tail in white. Linux apps that ask for a named cursor now show Android's pointer (#165).
- **Desktop Trash** has a symbolic icon (#165).
- **Notification center**: the Clear all button responds again, and the classic taskbar's apps button is bigger (#164).
- **Touch screens** no longer stop responding after a touch that never lifts (#136).
- **Chrome for desktop** no longer closes a few seconds after it starts (#196).
- **Speakers on SoundWire laptops** (Dell Latitude 7320 and others) play after the sound card shows up late (#162), and **built-in microphones** that need two channels record (#197).
- **USB webcam microphones** that need quirks are probed again with them (#141).
- **TalkBack** works on the user selection screen (#194).
- **MacBook Pro with two GPUs**: the panel moves to the Intel GPU at boot and the Radeon turns off when it can, and idle AMD discrete GPUs on other laptops can sleep (#189).
- **Surface Pro 9**: the front camera link is fixed (#130), and the touch screen has its own iptsd settings, like the Surface Pro 7 (#198, #199).
- **FaceTime HD**: the firmware download works (#185).
- **The installer** hides the data encryption option and the startup menu no longer remembers the last choice, both until they are fixed (#184, #200).

### 20261207-0932

- **Auto hide the bars**: a new switch in **Settings > System > Taskbar**, next to Single bar. The bars hide and come back when the pointer reaches the screen edge, and apps and maximized windows use the whole screen (#182).
- **Classic taskbar**: it stays on the left with gesture navigation, the app menu opens on the left above its button, it no longer flickers when status icons change, and the apps button has a new icon.
- **Games and apps that go full screen at launch** no longer close right after opening: the window is resized only after its first frame (#191).
- **Sound**: playback goes straight to the sound card with a short buffer, without the delay and crackle in emulators and games (#167).
- **Bluetooth on the Intel 7260**: Classic devices show up when searching (#167).
- **MacBook fans**: the Cool fan curve in **Settings > System > Power** raises their minimum speed (#189).
- **MacBook FaceTime HD camera**: the driver is included, and **Diagnostics > Camera** downloads Apple's firmware for it (#185).
- **Surface Pro 7**: sleep no longer aborts because of the touch screen (#190).
- **Root access**: while it is off, `su` no longer exists anywhere on the system, so other root tools and root detectors don't find ours.
- **Data encryption** can be turned on in the installer for a new install, off by default (#186).

### 20261206-2336

- **The single bar's panel shows the notifications again**: with Quick Settings open, the notifications above them faded out and left an empty card (#182).
- **Speakers**: the sound levels are set once more when the boot is complete, for laptops whose speakers came up silent (#161).
- **Settings > System > Status bar** no longer shows the LineageOS options the desktop bars ignore: clock position, the clock's auto hide, quick pulldown, the brightness slider's options and the network traffic position.
- **QEMU's tablet devices work as a touch screen** in a virtual machine (by gdr2333, #169).
- **App drawer**: the App Library reads the app categories off the main thread and updates them when an app changes (by postadelmaga).

### 20261206-1743

- **The single bar has one button for notifications and status icons**, like Windows 11: it opens the quick settings with the notifications above them (#163).
- **Classic taskbar layout**: apps start at the left edge, and Back, Home and Overview sit after the status icons. Turn it on in **Settings > System > Taskbar**, which now shows a preview of each layout (#164).
- **The media player popup on the taskbar can be turned off** (#163).
- **Overview keeps every window of the desktop inside the Desktop card**, and the touchpad three-finger swipe up follows the fingers (#135, #140).
- **Tablet mode keeps the volume, power and brightness keys** of a built-in keyboard working (#152).
- **Touchscreens no longer get stuck** after a touch that never got its release (#136).
- **Sleep uses S3 when the firmware offers it** (#121).
- **Sound**: speakers on SoundWire laptops (#162), speakers that stayed silent until the volume changed (#161), and the USB webcam microphone at boot (#141).
- **Bluetooth**: Qualcomm controllers no longer crash Bluetooth (#146), and keyboards with more than one HID service, like the Brydge 12.3 Pro+, work (#166).
- **Graphics and video**: Vulkan uses the same GPU that draws the screen (#168), Intel xe GPUs play video without green frames (#160), touching a playing video no longer blacks the screen out, and the laptop panel keeps its brightness control with an external monitor.
- **Cameras**: a laptop's built-in webcam is the front camera (#172), the Surface Pro 9 camera sensors are found (#130), and the Chuwi MiniBook X keys and webcam work (#142).
- **MacBook keyboard backlight** works and keeps its level, 2015 keyboards included (#158).
- **Rotation sensors on HID sensor hubs** show up, as on the Surface Pro 7 (#174).
- **Deep Doze starts on laptops without a motion sensor**, so a sleeping laptop drains less (#177).
- **Linux apps**: two-finger touchpad scroll works (#160), and files made in the container can be read by other apps (#173).
- **Media on FAT, exFAT and NTFS drives** opens in other apps (#175).
- **Files**: dragging tabs is clearer, and files dragged to the desktop Trash land where they are dropped (#132).
- **Diagnostics**: logs hide personal information by default (#149), and the network test handles IPv6 gateways (#170).
- **The calendar button in the clock popup opens the calendar** (#107).

### 20261205-1908

- **Chrome for desktop works again in the Google apps edition**: in 20261205-1613 the system refused to install it and that edition had no browser (#155).
- **TalkBack and Google's text-to-speech voices** come with the Google apps edition, so a screen reader is available from the first screen (#156).
- **Facebook and Instagram play video** on Intel graphics: they use the software decoder, everything else keeps hardware video (#125).
- **The network traffic shows in the desktop bar** when it is on in Settings (#79).
- **Files**: a tab dragged out opens its own window, and files dropped on the desktop Trash go to the Trash (#132).
- **Task Manager** has an overview with every resource's graph, **System updates** fills wide windows, and the **startup menu** can rename entries, add copies with their own boot parameters, reorder them, hide the menu and remember the last choice.
- **App drawer**: choose the view it opens in, in Home settings.
- **USB webcam microphones** on desktops, second round (#141).

### 20261205-1613

- **Downloads come from Cloudflare R2** (download.capivapp.com.br), much faster than SourceForge. The System updates app takes the update from there.
- **Add-ons** can be installed and removed in **System updates**: the ones published here are listed with an Install button, and a downloaded add-on zip goes in with Apply a patch. Add-ons stay across updates. The first one is **Chrome for desktop** for the microG edition.
- **The Google apps edition browses with Chrome for desktop**, taken from the Googlebook, instead of our Chromium: H.264, AAC and HEVC videos play (#151). Every edition now declares the feature Google's desktop apps need, so the Play Store, or the Aurora Store on microG, keeps the desktop Chrome updated.
- **A new look for our apps**: Disks, Network, Task Manager, Diagnostics, Root manager, Key mapper, Text, Remote desktop, Viewer, Printers and scanners, Files and the installer and updates app.
- **Task Manager** has tabs like a PC's: Processes, Performance, App history, Startup apps, Users, Details and Services.
- **Files** has a + button for new tabs, a tab dragged onto another Files window joins it, and "Move to Trash" is named like the Trash (#132).
- **App drawer by category or as tiles, with folders**, next to today's A to Z grid (by postadelmaga, #145).
- **The notifications panel opens under the bell**, and the clipboard button shows after a restart too.
- **Suspend uses S3 when the firmware offers it**, which drains much less battery than s2idle on many laptops (#121). New, please tell me how it goes.
- **The screen stays off on alarm wakes** on more laptops (by postadelmaga, #127).
- **Call of Duty Mobile** no longer closes after a few minutes (the ARM translator found by postadelmaga), and with Tablet mode on games no longer see the touch screen as a keyboard or controller (#119).
- **Sound**: speakers on laptops whose sound card uses other control names (#139), and USB webcam microphones on desktops (#141).
- **MacBook touchpads** scroll and right click with two fingers (#140), and **the arrow keys** no longer turn with the screen on 2-in-1s with a portrait panel; the Chuwi MiniBook X camera is upright (#142).

The patches published for 20261205-0826 are part of this version. Updating removes them.

### 20261205-0826

- **Play Store installs** no longer stay pending (#138).
- **Surface Pro 9** suspends, and its gyroscope, magnetometer and screen rotation work, with sensors ready right at boot (#128, #129).
- **Desktop status bar** shows the network traffic and the battery percentage (#79).
- **Files** can drag a tab out into its own window, copy a file's path and open the Trash, and the desktop has a Trash icon with Empty trash in its menu (#132).
- **Three-finger swipe up on the desktop** opens the Overview with every window side by side (#135).
- **Secure Boot through the fallback loader** (`EFI/BOOT/BOOTX64.EFI`) reaches the startup menu instead of the GRUB shell (#137). New, please tell me how it goes.
- **MacBook Pro Wi-Fi** with the BCM43602 connects without the wrong password error (#100). New, please tell me how it goes.

The patches published for 20261204-1506 are part of this version. Updating removes them.

The next version comes out on December 7 at 20:00 (GMT-4).

### 20261204-1506

- **Suspend keeps the screen off.** A wake by an alarm no longer turns the screen on, so the PC goes back to sleep instead of staying awake until the screen timeout (#127, #121).
- **Tablet mode** on PCs with a touchscreen, from a Quick Settings tile or Settings > System. It turns off the built-in keyboard and touchpad and hides them from apps, so games show their touch controls. A 2-in-1 turns it on and off as it folds (#119). New, please tell me how it goes.
- **Games have sound.** Games that ask for low-latency audio, such as Call of Duty Mobile and other games built on Oboe, played nothing (#119).
- **Startup menu page** in the installer app, to choose the default system, the wait time, hide entries and remove old installs (#122). New, please tell me how it goes.
- **The Play Store updates itself.** It no longer gets stuck on "We're updating Google Play for you", and Manage apps loads (#123). Disks and the installer now format ext4 with fs-verity.
- **Linux apps can create files and folders in the home again**, so Waterfox finds its profile and programs keep their settings (#79).
- **Single bar**, the clipboard panel opens above its button (#124).
- **Taskbar window thumbnails** show whole and stay open under the pointer (#105).
- **No swap read-ahead with zram**, which keeps more apps alive when memory runs low (by postadelmaga, #126).
- **Apps that ask for fullscreen** (YouTube, games) fill the screen in a desktop window (#78), and the **Terminal** opens the on-screen keyboard on a tablet (#78).
- **Broadcom Wi-Fi** with the `wl` driver lists networks (#99), the **LTE modem and its GPS** start on Dell and other Qualcomm modules (#94), and some PCs no longer restart several times while booting (#118).
- **Speakers** play stereo to apps that set up their sound from the output (#119), and the Play Store lists apps and games that need a touchscreen (#119).
- **System updates** no longer fail with "Something went wrong" when the language has regional preferences (PcInstaller #2).

The patches published for 20261203-2145 are part of this version. Updating removes them.

The next version comes out on December 7 at 20:00 (GMT-4).

### 20261203-2145

- **Linux apps share Android's folders again**: the home folder in a container is Android's storage, so Download, Documents, Pictures and the rest show up on both sides. In recent versions it came up empty without any message (#79).
- **Copy and paste between Linux and Android apps**, for text and PNG pictures (#79).
- **Opening windows from Linux apps no longer restarts Android** on Intel graphics: the graphics buffer allocator crashed when two windows asked for buffers at the same time (#79). Not yet confirmed on an Intel PC.
- **Containers resolve names while a VPN is on**, such as Tailscale or WireGuard (#95). For sound in a container, install PipeWire in it (`sudo apt install pipewire wireplumber pipewire-pulse` on Debian and Ubuntu).
- **Taskbar**: clicking the icon of the app in focus minimizes it, the right-click menu has Minimize, and hovering a running app shows a thumbnail of each window with its title, keeping its shape; move the pointer onto a thumbnail and click it to bring that window up (#105).
- **Fullscreen** from the window's title bar is real fullscreen, like F11: the top bar and the taskbar hide and come back at the screen edge. Maximize still fits the window between them (#106).
- **Files and Text open several windows**, and Text puts the cursor in the editor when it opens (#104).
- **`Win+L` locks the session**, or goes back to the sign-in screen for a user without a PIN (#102).
- **Signing in**: a fast login with a PIN now shows the PIN screen (#90), and the app drawer keeps opening after signing in (#101).
- **The calendar in the status bar** lists your events and opens your calendar app (#107).
- **`Ctrl+Alt+Delete`** no longer resets the PC on the spot (by ArtemPozharov, #103).
- **Bluetooth turns on after a warm reboot**: when the kernel leaves the controller's interface open, the Bluetooth service closes it and takes it over, instead of failing and restarting Bluetooth in a loop (#113).
- **Kernel tuning** (by postadelmaga, #98): compressed swap in RAM (zram, half the RAM, zstd), the BORE scheduler, an MGLRU change that keeps code pages cached, TCP BBR as an option (`setprop persist.vendor.pc.tcp_bbr 1`) and amd-pstate fixes (off by default).
- **Broadcom 802.11ac Wi-Fi** (BCM4352, BCM4360 and others) through Broadcom's `wl` driver (#99). Not yet confirmed on a Broadcom card.
- **MacBook Pro 2012/2013 with an NVIDIA GPU** reaches the desktop: nouveau turns on atomic modesetting (#100).
- **Bay Trail and Cherry Trail tablets installed on their eMMC** find the disk at boot. Not yet confirmed on a tablet.
- **Chromebooks with Intel AVS sound**: the built-in microphone records (#59).
- **Vulkan on Intel Ivy Bridge to Broadwell** uses the driver that supports them. GPUs with no Vulkan driver (Intel Sandy Bridge and older) have no Vulkan at all, and Chromium needs it there: use Firefox (#1).
- **For maintainers**: `iso/remaster_iso.py` puts a kernel into an official ISO without building Android (by postadelmaga).

The patches published for 20261203-1328 (broadcom-nvidia, wayland-clipboard2, container-dns, keyguard-login) and for 20261203-1945 (bluetooth-warmboot) are part of this version. Updating removes them.

### 20261203-1328

- **Root access works**: apps get `su` again, the "Allow root access?" prompt shows on your screen, and Settings turns root on for every user (#78).
- **Password for root**, optional, in the Root manager: allowing root, and changing an app's decision, ask for it (#96).
- **Ad blocking** in Settings answers in every user, instead of saying it did not respond.
- **Key Mapper** text is readable in dark mode, and the controls placed over a game read over bright scenes (#95).
- **Mobile data and GPS** from a laptop's built-in LTE module (Qualcomm modules such as Dell's DW5829e), in Settings > Network & internet > Mobile data. First version, not yet confirmed on a laptop (#94).

The root-fix patch published for 20261203-1052 is part of this version. Updating removes it.

### 20261203-1052

- **USB for Linux**, in the Terminal app's new USB devices and drives page: share a whole USB device with a container (flashrom, Arduino and similar tools), or give a USB drive to Linux as a whole disk (`fdisk`, `dd`, `mkfs`) and give it back to Android later (#79).
- **Window buttons in Linux apps**: new containers show minimize, maximize and close in GTK title bars, such as Firefox and GNOME apps (#79).
- **Network manager** no longer closes as soon as it opens (#78).
- **Root manager**: the Log tab shows root use again, and clearing it no longer closes the app (#78).
- **Guest** on the login screen signs in instead of closing the screen.
- **System updates** shows in the app list and in Settings for every user, instead of Install LineageOS.

The patches published for 20261203-0803 (usb-linux, net-root, login-updates) are part of this version. Updating removes them.

### 20261203-0803

- **Microphone recordings no longer stutter** on PCs with HD Audio: the audio service no longer swaps parts of a recording for silence, and it reads the sound card often enough not to lose sound (#72).
- **HP laptops that rebooted during boot** start again: HP's WMI driver loads in the background instead of holding up the boot (#80). A crash in the HD Audio driver during a restart is fixed too.
- **Picking a user right after boot** on a slow PC no longer restarts the system in a loop (#90).
- **Passkeys on another device**: signing in with a passkey on your phone (QR code and Bluetooth) works (#91).
- **Adaptive brightness** on laptops and tablets with a light sensor, in Settings > Display (#93).
- **Hardware video** stays on by default. `setprop persist.vendor.pc.hwvideo 0` now turns it off completely, at once (#15).
- **Surface touch screens**: the touch service checks the devices only when they change, instead of every 3 seconds (by RayTrunk).

The patches published for 20261202-1919 (hp-boot, mic-dropouts) are part of this version. Updating removes them.

### 20261202-1919

- **Key mapping for games** (new Key Mapper app): turn keys and the mouse into touches on the screen, per game. Place controls over the game with `Ctrl+Shift+K`: taps, a joystick on WASD or the arrows, and aiming with the mouse (`F1` switches it on and off, the cursor hides while aiming). Several touches work at the same time.
- **Ad blocking**, in Settings > Network & internet: block ad and tracker domains in every app from lists you add by URL, plus your own allowed and blocked domains. It does not cover browsers that use their own DNS over HTTPS.
- **Root access**, off by default: Settings > System > Root access (with Developer options on) turns it on, and the Root manager app allows or denies each app, asks the first time and keeps a log.
- **Network manager**, in Settings > Network & internet and in each app's info page: block Wi-Fi, mobile data, Ethernet, VPN or all networks per app, or only in the background, limit an app's download and upload speed, and see which apps connect where.
- **Widgets on the desktop** again: right-click the desktop and choose Widgets (#81).
- **Linux terminal**: downloads and other files from Linux apps land in Android's Download, Movies and other folders (#79). Containers made before this version keep their old folder settings until `~/.config/user-dirs.dirs` is deleted.
- **Power on Intel**: separate energy settings for P-cores and E-cores on hybrid CPUs, less boosting and deeper idle in power saving and balanced on battery, and a lower GPU speed limit on battery.
- **Internal eMMC storage** (Chromebooks and small laptops): the system no longer takes the internal disk for a memory card, which could erase its partition table (#85).
- **Elan touchpad 04f3:009a** (Acer Chromebook Spin 11): tapping to click works (#86).

The patches published for 20261202-1346 (desktop-widgets, linux-folders, emmc-touchpad) are part of this version. Updating removes them.

### 20261202-1346

- **Hardware video:** VP8 and VP9 get enough buffers, and the decoder waits for the app instead of closing, so YouTube no longer restarts it or flashes green. On Intel graphics the picture is right (frames in the tiled layout the driver writes). Tried on a Surface Go 2 and an AMD Ryzen.
- **GPUs without Vulkan** (an Intel HD 3000, for example): the system no longer tells apps there is Vulkan, so Chromium can start. Not tried on such a PC yet.
- **USB webcams:** the camera app's video mode no longer crashes (webcams list their fixed frame rates). Not tried with a webcam yet.
- **Volume buttons on Intel HID tablets** (Surface Go, Surface Pro and others): holding one keeps changing the volume.
- **Screen lock:** Settings no longer offers Swipe, which had no lock screen.
- **microG edition:** SafetyNet and DroidGuard are on from the start, so YouTube no longer stops after 60 seconds.
- **CapivaRDP**, the RDP client, comes with the system.

The patches published for 20261201-2051 (video-intel, webcam-video, volume-hold, no-swipe-lock) are part of this version. Updating removes them.

### 20261201-2051

- **Hardware video in apps:** videos play on the GPU's video engine: H.264, HEVC, VP8 and VP9, and H.264 recording (screen and camera). It's on for every GPU, but it was only tried on an AMD Ryzen 5600G. If video breaks on your PC, please open an issue; meanwhile `adb shell setprop persist.vendor.pc.hwvideo 0` and a restart put software video back. AV1 stays in software.
- **Chromium is the browser:** the desktop build of Chromium, with extensions, replaces Jelly. Jelly's bookmarks and history are not moved. It updates with the system.
- **Several videos at once:** the screen no longer restarts when many videos or camera buffers are opened together.
- **Surface touch screen:** touch keeps working after closing the Type Cover.
- **Surface Go keyboard:** the on-screen keyboard only shows when the Type Cover is detached.
- **Desktop windows:** maximized windows follow a screen rotation or a resolution change.
- **Color palette:** a palette taken from the wallpaper survives a restart.
- **USB webcams:** camera apps can record video.

### 20261201-1530

- **Pattern lock:** 4x4, 5x5 and 6x6 patterns unlock the PC. The lock screen always showed a 3x3 grid, so a bigger pattern locked its owner out. If that's you, sign in as guest, update and restart.
- **Single bar:** in full screen the clock and icons go away with the taskbar, and they come back with it.
- **Hardware video:** the AMD driver is in the system. It was missing from 20261201-1121, which said otherwise: only Intel's was there. Apps still don't use hardware video; that comes in a next version.
- **Chromebooks with Intel AVS sound:** the speakers and the built-in microphone are set up at the start.
- **Disks:** small partitions, such as a 100 to 600 MB EFI partition, can be formatted as FAT32.
- **System updates:** an intact file is no longer refused as damaged when its image has a certain size.

### 20261201-1121

- **VMware and VirtualBox:** every screen resolution can be picked in Settings > Connected devices > Built-in Screen > Resolution and refresh rate. The list only had the current one, greyed out. Sound has a bigger buffer there, for the stutter.
- **AC'97 sound cards** (VMware's `es1371` and others) play sound. Their volume used to start muted.
- **Laptops with an NVIDIA card:** the card powers down when no driver uses it, also with the **NVIDIA** boot entry, so the laptop no longer runs hot.
- **Battery:** the level always stays between 0 and 100%.
- **Single bar:** windows start at the top of the screen (there was an empty strip there), and the right end of the bar has the same color as the rest of the taskbar.
- **Full screen:** a game or a Linux app that asks for full screen covers the whole display, without the window header and the taskbar. The window's layout menu has the **Immersive** option again.
- **Profile picture:** choosing a picture in Settings > Users opens the crop editor.
- **Terminal** always opens on the containers page, so the Android shell is there before any distribution is installed.
- **System updates** also works on computers that start through Ventoy or another boot manager. Install this version once from the USB drive.
- **Hardware video, first step:** the VA-API drivers for Intel (`iHD`) and for AMD and others (Mesa) are in the system, and `vainfo` lists what the graphics chip decodes and encodes. Apps don't use them yet; that comes in a next version.

### 20261201-0709

- **Battery:** the level follows the battery every minute, also on laptops whose battery sends no update while it drains. Batteries that report energy instead of charge now show their real capacity, so battery usage works.
- **Microphone:** recordings no longer drop out every half second.
- **Laptops with an NVIDIA card** next to Intel or AMD graphics: the system no longer starts on the NVIDIA card, where the screen kept flashing. NVIDIA cards are not supported yet. The boot menu has a new **NVIDIA** entry that turns nouveau off; on an installed system it shows under more options from the next update on.
- **Auto-rotate:** tablets whose accelerometer is mounted turned can set the right orientation with the `persist.vendor.pc.sensors.accel_mount_matrix` property (thanks, postadelmaga).

### 20261130-2136

- Tray icons of Linux apps in the status bar or the single bar, with their menus. Old X11 tray apps show there too.
- Keyboard language indicator in the status bar or the single bar, with a menu to switch, when there are two or more.
- Screen recording works (the file was empty).
- The brightness keys go as low as the slider.
- System updates works when LineageOS is installed on btrfs. On btrfs, install this version once from the USB drive.
- The ISO also boots from a stick written in Rufus's ISO mode.
- Diagnostics > Logs also saves the logs of the last three starts.
- Surface Go 4, Pro 7+ and Pro 8: kernel fix for the front camera's sensor. The cameras still need a camera HAL.
- The taskbar no longer crashes when signing in with the single bar.

### 20261130-1548

- **First start:** a new animated screen shows while the system is prepared. It also shows on the first start after an
  update, which used to stay black.
- **Boot log:** Settings > System has a **Boot log** switch. With it off, the LineageOS animation shows while the computer
  starts. The logs are saved either way.
- **Kernel panic:** a new screen with the reason in plain words, the function it happened in, the computer and the kernel's
  last messages in color.
- **Tablets and detachables:** the on-screen keyboard shows by default, as their firmware often reports a keyboard that
  is not attached. Turn it off in Settings > System > Keyboard.

### 20261130-1450

- **Updates:** the system now notices that it was updated. Before, every version had the same fingerprint, so after
  an update Android could go on with the previous version's app manifests and permissions. This update fixes it by
  itself; its first start takes longer than usual.
- **System update** in Settings opens our updater instead of the Play services screen, which closed right away or
  said that only the owner can install updates.
- **Task Manager** no longer closes right after it opens.
- **Keyboard:** Settings > System > Keyboard has **Show on-screen keyboard**, for tablets that report a physical
  keyboard that is not attached.
- **Battery:** the percentage shows after a start, without turning its switch off and on.
- **Auto-rotate** works on PCs with an accelerometer.
- **Cameras:** USB webcams open (the rule that allows it was missing). Recording video in the camera app does not
  work yet.
- **Apps panel:** an app's long-press menu opens above the panel.
- **Remote desktop:** the logs no longer contain the first keys and clicks of a session. If you shared logs from an
  earlier version after typing a password in a remote session, please change it.
- **Patches:** Android reads the apps again after a patch is applied or removed.

### 20261130-1306

- **Single bar:** the clock, notifications and status icons now show on the taskbar in the light theme too,
  follow the theme when it changes, the date is no longer cut off, the clock, notifications and quick
  settings open with a click, and the bar is applied as soon as you sign in.
- **Taskbar:** no more rounded corners on the wallpaper above the taskbar.
- **Dark theme:** text in Print and Disks is readable in the dark theme, file type icons in Files are easier
  to see, and the Terminal's colors are readable in the light theme.
- **Terminal:** with **Rooted debugging** on in Developer options, the Android shell opens as root for the
  computer's administrators.
- **Updates:** after an update, the computer starts the new system right away. Before, GRUB could stop with
  "kernel is too small" until the previous system was started once. This applies from the next update on:
  if it happens while installing this one, pick the previous system in the boot menu once, and the update
  finishes.
- **Diagnostics (Google apps edition):** a new **Google certification** page shows the device ID (GSF) and
  how to register it, for when the Play Store says the device is not certified.

### 20261130-1032

- **Terminal:** USB sticks and other external drives now show up in the Linux containers under `/media`
  (FAT32, exFAT and ext4), can be read and written by the person who owns the container, and go away when
  the drive is ejected or unplugged.

### 20261130-0804

- **Wi-Fi:** adapters whose driver has no separate Wi-Fi Direct device (seen on Atheros cards) connect
  instead of staying off, and Wi-Fi comes back on by itself after a laptop's Wi-Fi key or switch turns the radio
  back on.
- **Single bar:** a new option in Settings > System puts the clock, notifications and quick settings at the
  right end of the taskbar, so the screen has one bar instead of two.
- **Microphones:** built-in microphones on HD Audio laptops record (48 kHz stereo, capture unmuted), and the
  microphones of laptops with an Intel audio DSP (SOF), such as the Surface Pro 7, are turned on.
- **Cameras:** USB webcams show a preview on AMD graphics.
- **Surface:** the touch screen keeps working after sleep, Type Covers are recognized as real keyboards, and
  the accelerometer and light sensor (auto-rotate, adaptive brightness) have a sensors HAL.
- **Disks:** a laptop with "RAID On" (Intel VMD) in the firmware boots the installed system instead of
  stopping with a kernel panic.
- **VMware:** with "Accelerate 3D graphics" on, the desktop shows instead of a black screen, and the mouse works
  without changing the VM's settings.
- **Power:** Settings > Battery has processor and cooling controls (turbo, power limits, fan curves), and
  Diagnostics shows the GPU, the processor's idle states and the battery's power and temperature.
- **Task Manager:** a Wakelocks tab lists what keeps the computer awake.
- **Terminal:** an Android shell (like adb shell), and the Linux containers see the external drives under
  `/media`.
- **Bluetooth:** headphones, speakers and keyboards connect with the profiles of a PC.
- **Fixes:** apps no longer crash when the on-screen keyboard opens in a desktop window; the battery
  percentage toggle shows the percentage; launcher menus open above the All Apps panel; the media chip has
  its buttons; kernel panics are saved with the boot logs.

### 20261128-1800

- **Persistent live USB:** a new GRUB entry, "LineageOS (persistent: keep data on the USB stick)", keeps
  apps, settings and files on the stick. The first boot asks how many GB to use and creates
  `LineageOS/userdata.img` on the stick (Ventoy, or a stick made with Rufus; FAT32 holds at most 4 GB).
- **Microsoft Surface:** the kernel has linux-surface's patches, so the touch screen and pen (IPTS) can
  work, and Marvell Wi-Fi shows up as a normal Wi-Fi card. This one is a first try.
- **Sleep on laptops:** the touchpad and the wired network card no longer wake the computer (the network
  card aborted every sleep on some laptops), and with the lid closed only the power button or opening the
  lid wakes it (unless an external monitor is connected).
- **Videos on AMD graphics:** playing a video in YouTube or Chrome no longer restarts the whole screen
  on AMD Ryzen graphics (Radeon, Vega and newer).
- **First start:** instead of a black screen, the first start shows that the system is being prepared.
- **Files:** names and labels are readable in the dark theme.
- **Settings:** changing the device name no longer closes Settings.
- A kernel panic shows the kernel's last messages on screen instead of a blank screen.

### 20261128-1319

- **microG edition:** a microG ISO and update package are now published next to the GApps ones.
- **System updates** no longer closes as soon as a download starts.
- **Storage** in Settings shows the real size of the partition. Before, a system installed in a folder
  counted its partition twice and rounded the total up (a 40 GB partition showed as 128 GB).
- **Wi-Fi:** when a laptop's wireless key turns the radio back on, Wi-Fi turns on by itself if it was on.
- **Bluetooth on older chips** without Bluetooth Low Energy (Bluetooth 2.1/3.0, such as the Atheros
  AR3011) no longer crashes, so classic Bluetooth can start. This one is a first try.
- **Installer:** on a disk without an EFI partition it asks to start the computer in Legacy (BIOS) mode
  instead of putting the boot files on the USB drive.

### 20261128-1029

- **Power settings** (Settings > System > Power):
  - **Performance:** Balanced, Battery saving or Performance, on computers that support it. Battery
    saver switches to Battery saving by itself.
  - **Power button:** Sleep, Show power options, Shut down or Do nothing.
  - **When the lid closes** (laptops): Sleep, Lock the screen or Do nothing. It now sleeps by default,
    except while an external monitor is connected.
  - **Protect the battery:** stops charging at 80% on laptops that allow it (also in Settings > Battery).
- **Power button:** a short press puts the computer to sleep. Before, with a screen lock, it only locked
  the screen and the screen came back.
- **On battery** the computer saves power on its own: PCIe links, USB devices that are not keyboards,
  mice or audio, disks and sound go to their power saving modes, and back when the charger is plugged in.

### 20261128-0823

- **VMware and VirtualBox:** the graphics driver for their screen is in, so the system no longer stays
  on a black screen there. Turn on 3D acceleration in the VM's settings ("Accelerate 3D graphics" in
  VMware; in VirtualBox the VMSVGA graphics controller with "Enable 3D Acceleration").
- **Taskbar:** with three-button navigation, back, home and recent apps sit at the right end of the
  taskbar.

### 20261128-0419

- **New apps:**
  - **Printers & scanners:** finds network and USB printers and scanners with no driver, prints and scans.
    For a printer that needs one, it can install printer drivers on request.
  - **Disks:** every disk with a map of its partitions; mount, format, rename, create and delete
    partitions, new partition tables, disk health and disk images.
  - **Remote desktop:** turn it on in Settings > System > Remote desktop, set a password, and connect from
    another computer with any RDP app (Windows' Remote Desktop Connection, FreeRDP or CapivaRDP).
- **Desktop:** the desktop is now a real desktop. Files and folders you put in the Desktop folder show on
  it, and apps only appear when you add them (right-click an app in the taskbar, then Send to desktop).
- **Notifications** show as cards in the top right corner for 20 seconds, then go to the notification list.
- **Media controls in the status bar:** while music or a video plays, the status bar shows what is
  playing. Click it for play, pause and skip.
- **Battery percentage** can be shown next to the battery icon (Settings > Battery). Computers without a
  battery no longer show the Battery entry.
- **Videos play again** in YouTube and other apps, and the Play Store shows apps that were missing.
- **Android apps made only for ARM** (arm64) now open and run.
- **Screen:** fixes in the display driver: a video no longer switches the monitor's refresh rate, and a
  picture the graphics card cannot show is skipped instead of freezing the screen.

### 20261127-1835

- **OpenGL in Linux apps:** X11 apps now draw on the GPU (glamor, DRI3 and GLX), with the system's own
  Xwayland and Mesa, on any distribution and with nothing to install in the container. Steam opens, and
  games and browsers get hardware acceleration.
- **Steam and Proton** have what they need from the kernel (System V shared memory and semaphores).
- **No more screen restarts** when a Linux app shows a GPU buffer: those buffers now display, and one the
  graphics driver cannot use is skipped instead of restarting the Android interface.
- **Patches:** a computer with a patch installed no longer stops at boot with a kernel panic, and System
  updates keeps working with patches installed.
- **Terminal:** select text with the mouse (double-click a word, triple-click a line), copy and paste with
  Ctrl+Shift+C and Ctrl+Shift+V, a right-click menu, middle-click paste, and mouse support for programs
  like vim and htop.
- **System updates:** the download shows its size, speed and time left, resumes after an interruption,
  moves off slow mirrors, and can be cancelled.

### 20261127-1448

- **Older Intel graphics** (2nd generation and older, such as the HD 3000): no more garbled text and
  images, with Mesa 26.1.2's fix.
- **Wi-Fi** no longer turns back off right after it is turned on on some laptops (Inspiron N5110).
- **Updates:** the update screen with the capybara now shows at boot; System updates checks for updates
  online and replaces LineageOS's own updater in Settings.
- **Clipboard:** the panel opens right under its button, and the icon has the size of the icons next to it.

### 20261127-1218

- **Updates and patches:** the System updates app installs updates and patches from a file, keeps the
  previous system as a fallback in the boot menu, and shows an update screen at boot.
- **Two screens:** smoother with two monitors (AMD and other GPUs that rebuild the screen on every frame
  were limited to 30 frames per second), and the built-in screen now sets the pace.
- **Older Intel graphics** (2nd to 5th generation, such as the HD 3000) show a picture on VGA and external
  screens.
- **Linux apps:** apps in the Linux terminal can reach computers on the local network (remote desktop, SSH,
  printers); Wayland apps follow the mouse correctly at any display size, can be moved to another screen,
  and open their dialogs on the right screen.
- **Status bar:** a clipboard history button (recent texts and images), a dot on the bell for silent
  notifications, and no battery icon on computers without a battery.
- **Boot logs:** the kernel's log is saved from the first second of every boot, so a computer that stops
  with a black screen still leaves a log.
- **Web pages:** YouTube and other videos no longer close the browser in apps that use Android's WebView.
- **Sound:** the right sound card is used and its volume is raised at boot.
- **Wi-Fi:** Intel cards that only showed Wi-Fi as off now connect, and radios blocked by the laptop's
  switch are unblocked at boot.
- **Screen brightness** works on laptops.

## For maintainers

`updates.json`:

```json
{
  "format": 1,
  "updates": {
    "gapps": {"version": "20261127-1218", "build": "1795794498", "url": "https://...", "size": 0, "sha256": "..."}
  },
  "patches": [
    {"name": "two-screens", "version": "20261128-0900", "build": "1795794498",
     "description": "Smoother with two screens", "url": "https://github.com/.../releases/download/...",
     "size": 0, "sha256": "..."}
  ]
}
```

- `updates`: the latest update of each edition (`gapps`, `microg`, `none`). `build` is the new system's
  `ro.system.build.date.utc`: the app offers it when it is newer than the running system's and `url` is set.
- `patches`: fixes for one build (`build`), as release assets of this repository. The app offers the ones
  for the running build that are not applied yet.
- `addons`: optional add-ons (an `addon.zip` made by `make_addon.py`: `addon.img` and `addon.json`), published
  on SourceForge ([capivaos/addon](https://sourceforge.net/projects/capivaos/files/addon/)). After **Check for
  updates** the app lists the ones that are not installed, or installed with an older `version`, and installs
  them from there. Each entry:
  - `name`: the same as `name` in the zip's `addon.json` (the app matches installed add-ons by it);
  - `title` and `description`: a text, or an object per language (`{"en": "...", "pt": "..."}`; the app falls
    back to `en`);
  - `version`: the zip's `addon.json` `version`, compared piece by piece (`1.10` is newer than `1.9`). An
    installed add-on with no version is never offered an update;
  - `url`, `size`, `sha256`: the zip on SourceForge, as for updates;
  - `android` (`17`) and `arch` (`x86_64`): informational, pc-installd checks them again in `addon.json`;
  - `flavors`: optional, `["gapps"]`, `["microg"]` or both; the add-on is shown only on those editions
    (leave it out for every edition).
  Add-ons are not signed: the app checks `size` and `sha256` against this list, so only list files you made.
  Example:

  ```json
  "addons": [
    {
      "name": "example",
      "title": {"en": "Example", "pt": "Exemplo"},
      "description": {"en": "What it adds, in one line.", "pt": "O que ele adiciona, em uma linha."},
      "version": "1.0",
      "url": "https://sourceforge.net/projects/capivaos/files/addon/example-1.0.zip/download",
      "size": 12345678,
      "sha256": "<sha256 of the zip>",
      "android": 17,
      "arch": "x86_64",
      "flavors": ["gapps", "microg"]
    }
  ]
  ```
- `size` and `sha256` are the package file's. The package itself is signed and checked again when applied;
  this list only says where to find it.

`tools/publish_update.sh PACKAGE.tar` (in the build machine's tools) uploads an update to SourceForge and
updates this list.
`tools/publish_addon.sh ADDON.zip [--flavors gapps,microg]` does the same for an add-on: it reads `addon.json`
(`name`, `title`, `version`, optional `description`) from the zip, uploads it to `capivaos/addon` and adds or
replaces its entry in `addons`. The package format is described in the device tree,
[`docs/UPDATES.md`](https://github.com/mateusseiboth/android_device_pc_x86_64/blob/lineage-24.0/docs/UPDATES.md).
Add each published version to the changelog above.

## License

Apache License 2.0, see [LICENSE](LICENSE). Copyright 2026 Mateus Seiboth. Third-party code keeps its own
license (see Credits).
