# MacMonitor

**English** · [简体中文](README.zh-CN.md)　|　[Download MacMonitor and read the release notes](https://github.com/CarbonDL/MacMonitor/releases)

MacMonitor puts a system dashboard and an on-device AI clipboard in the menu bar of your Apple silicon Mac. When the fans spin up, open the dashboard to see load, temperature and power together. When you need the link, terminal output or screenshot you copied a minute ago, press `⌥ V` to bring it back to the app you’re using.

![MacMonitor dashboard showing CPU, GPU, memory pressure and power](宣传图/GitHub-0.6.1-Crystal-Selected/en/01-overview.jpg)

**Requirements**　Apple silicon Mac running macOS 13 or later. The interface is available in English, Simplified Chinese, Japanese, Korean and French. This page shows **0.6.1**. On macOS 26 and later the panels use native Liquid Glass where available. Earlier systems use a compatible material. An older installer from Releases will have the features of that release.

## Install and get started

1. Open [GitHub Releases](https://github.com/CarbonDL/MacMonitor/releases), choose an **application release**, and download the `.pkg` under **Assets**. Releases labeled `clipboard-models` contain optional model downloads.
2. Run the installer, then open MacMonitor from Applications. The package includes the hardware monitoring helper, so macOS may ask for administrator authorization. If macOS displays a developer verification warning, check the download source and signing notes for that release.
3. Click the menu bar item to open the dashboard. Choose a layout in **Settings → Menu Bar**. Under **Settings → Clipboard**, turn on clipboard history, copy a line of text and press `⌥ V` to see your first clip.

## See what your Mac is doing

The overview brings CPU, GPU, memory pressure and power into one panel. Drill down to per-core load, temperatures, disk activity or the processes using resources. Available readings depend on the Mac and its connected hardware.

| Fan control | Network traffic |
| --- | --- |
| ![Fan strategies and separate RPM gauges for each fan](宣传图/GitHub-0.6.1-Crystal-Selected/en/02-fan.jpg) | ![Download and upload rates plotted on a shared timeline](宣传图/GitHub-0.6.1-Crystal-Selected/en/03-network.jpg) |
| On Macs with controllable fans, choose automatic, quiet, balanced, maximum cooling or manual control. Read each fan’s RPM alongside the control temperature. Fanless Macs can still use the other monitors. | See whether a spike came from a download or an upload. Expand the details for physical interface traffic and, where available, Wi-Fi signal strength and link speed. |

| Battery and power | Display controls |
| --- | --- |
| ![Power flow from the adapter to the Mac and battery, with capacity and cycle count](宣传图/GitHub-0.6.1-Crystal-Selected/en/04-battery.jpg) | ![Separate resolution and refresh rate settings for built-in and external displays](宣传图/GitHub-0.6.1-Crystal-Selected/en/05-displays.jpg) |
| Follow adapter input, battery charging power and estimated Mac consumption. Check charge, maximum capacity, temperature and cycle count alongside the diagram. | Set resolution and refresh rate per display. Turning a screen off requires another available display. A confirmation timeout triggers recovery, and the built-in panel is first in line to wake if the last external screen disconnects. |

**Storage and external SSDs.** Select a volume in the disk panel and keep the test file size, block size and read mode consistent to compare drives. External SSDs can have their own card on the temperature page when the drive and its enclosure expose SMART temperature data.

**Other desktop controls.** Set direction, speed and smooth scrolling for a mouse wheel while keeping the system trackpad behavior. On supported systems, adjust volume or mute individual apps. Enable a 20% low-battery alert for peripherals that report their charge level.

## Choose what goes in the menu bar

Keep CPU, memory, network speed or disk throughput in view with a custom layout, or use a single animated icon to save space. Switch between **Presets**, **Custom** and **Icons** in **Settings → Menu Bar → Menu Bar Style**. Clicking the item opens the same dashboard.

![Still frames of all 20 animated menu bar icons, including a cat, whale and flying saucer](宣传图/GitHub-0.6.1-Crystal-Selected/en/06-pals.jpg)

## Retrieve one clip or paste several in order

Use **Quick Clipboard** to retrieve a clip without leaving the app you’re working in. Open the **full history** to browse by type, source app or collection, preview an image, extract text from a screenshot or save a favorite. For text with several revisions, right-click to find a related clip and compare changes line by line. You can also review and merge duplicates.

| Quick Clipboard | Paste queue |
| --- | --- |
| ![Quick Clipboard on a light backdrop with text, link, image and code cards](宣传图/GitHub-0.6.1-Crystal-Selected/en/07-quick.jpg) | ![A project name, URL and note in the order they will be pasted](宣传图/GitHub-0.6.1-Crystal-Selected/en/08-queue.jpg) |
| Press `⌥ V`, search or select a card, and paste it at the cursor. | Filling out a form? Select the project name, URL and note in turn, pressing `⌃ ⌥ C` for each. Return to the form and press `⌃ ⌥ V` once per field. You can also select several history items and queue them together. |

| Action | Default shortcut |
| --- | --- |
| Open Quick Clipboard | `⌥ V` |
| Open full clipboard history | `⌃ ⇧ V` after enabling it in Clipboard settings |
| Copy the current selection into the queue | `⌃ ⌥ C` |
| Paste the next queued item | `⌃ ⌥ V` |

Customize these in **Settings → Clipboard**. The symbols stand for Control (`⌃`), Option (`⌥`) and Shift (`⇧`). Standard copy and paste still use `⌘ C` and `⌘ V`.

## What can on-device AI find?

**A picture you remember by sight.** If you’ve forgotten the filename but remember a boat on the water, search your clipboard for `a sailboat on the water`. The visual models match the description to the picture. This requires both **Image recognition** and the **Image query encoder**.

![A sailboat photo matched to the query “a sailboat on the water”](宣传图/GitHub-0.6.1-Crystal-Selected/en/09-image-search.jpg)

| Search across languages | Tell developer clips apart |
| --- | --- |
| ![An English question matched to a Chinese note about a train departure](宣传图/GitHub-0.6.1-Crystal-Selected/en/10-semantic.jpg) | ![Build output, a test report and a shell session classified separately](宣传图/GitHub-0.6.1-Crystal-Selected/en/11-terminal.jpg) |
| With multilingual search installed, ask “What time does the train leave?” to find the Chinese note “列车上午八点发车。” | Build progress, test results and interactive shell sessions may all come from the same terminal. Their structure helps MacMonitor assign a more specific category. |

**Turn a screenshot into an action you can review.** Enable **Clipboard suggestions** in Clipboard settings and copy text or a screenshot such as “Pick up the samples tomorrow at 3 pm.” When MacMonitor recognizes a task, you can edit its title, date and time before adding it to Apple Reminders. For a login screenshot, use Scan in the image preview, unlock MacMonitor’s own vault, then review the account and visible password before saving.

![Review a task recognized in a screenshot and adjust the date and time before saving](宣传图/GitHub-0.6.1-Crystal-Selected/en/12-reminder.jpg)

### Which models do I need?

Basic search, classification and suggestions ship with the app and work offline. MacMonitor’s own folder classifier was trained on **over 10 million unique samples**. Three optional downloads extend these features.

| Optional model | Download | What it adds |
| --- | ---: | --- |
| Multilingual text search | 44.0 MB | Retrieve text by meaning across languages |
| Image recognition | 88.6 MB | Extract visual features from photos and screenshots |
| Image query encoder | 92.8 MB | Match a text description to visual features, together with Image recognition |

Open **Settings → Clipboard → Optional AI models** to install a module, cancel a download, remove one module or remove them all. Downloads can switch to a fallback source on a slow connection, and you can import an official model ZIP. The app reuses an installed model of the same version. Removing a module keeps it uninstalled until you choose to install it again. Search, classification and image analysis run on your Mac.

## History, privacy and permissions

- **Recording and retention.** Pause recording or set separate retention periods for history and Recently Deleted, including Forever. Expired history is permanently removed, including favorites and pinned items. Storage management lets you sort clips by size, preview them and remove selected records. Optional model storage is managed separately.
- **Copying files vs. dropping files.** Copying a file in Finder stores a reference. Dropping a file into Clipboard saves a local copy. Dropping a folder stores a reference. Moving or deleting the original can break a reference.
- **Passwords and screenshots.** MacMonitor skips clipboard items marked confidential or transient. Once unlocked, the vault can be searched by name, account or note. Saving a login from a screenshot leaves the original screenshot in history, where you can delete it separately.
- **Permissions by feature.** Pasting into another app or copying its selection into the queue needs Accessibility access. Writing to Apple Reminders needs Reminders access. Update checks and optional model downloads use the network. Hardware monitoring and clipboard AI processing take place on your Mac.

## Common questions

**Why does Quick Clipboard open but fail to paste?** Check MacMonitor under **System Settings → Privacy & Security → Accessibility**. Return to the target app, place the cursor in an editable field and open Quick Clipboard again.

**Why is a fan, power or SSD temperature reading missing?** Use the full installer so the hardware helper is installed with the app. A fanless Mac has no fan RPM to report, some sensors are model-specific, and some external enclosures do not pass SMART readings through.

**Where can I update or report an issue?** Use the app’s **Software Update** window or download an installer from Releases. For a bug report, include your Mac model, macOS version, MacMonitor version and steps to reproduce it. Use sample clips in screenshots so you can share them without exposing private content. [Release history](https://github.com/CarbonDL/MacMonitor/releases) · [Issue tracker](https://github.com/CarbonDL/MacMonitor/issues)

<details>
<summary>Building and testing from a full development checkout</summary>

On a Mac with Xcode installed, run these commands from the project root. The app packaging script copies the localizations and Sparkle framework and compiles the bundled Core ML models.

```bash
swift test
bash Scripts/package_app.sh debug
open .build/MacMonitor.app
```

Run `bash Scripts/build_pkg.sh` to create a Release installer with the hardware helper at `dist/MacMonitor Installer.pkg`.

</details>

## License

MacMonitor is proprietary software developed by Carbon and is free for personal, non-commercial use. Commercial use, redistribution and modification require prior written permission. Bundled third-party components and models carry their respective licenses. [Full MacMonitor license](https://github.com/CarbonDL/MacMonitor/blob/main/LICENSE)
