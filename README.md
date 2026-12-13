<h1 align="center">Universal Audio Luna - Multitrack Recording and Mixing DAW for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-3fb950?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Universal Audio Luna - multitrack recording, tape emulation, summing mixer, Windows DAW</i></p>

<p align="center"><img src="./assets/cover.png" alt="Universal Audio Luna on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Setup and Launch</h2>

<p align="center">
  <a href="https://bettydutta.github.io/universal-audio-luna/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Universal Audio Luna

Universal Audio Luna is a recording and mixing application from Universal Audio that runs multitrack productions through Apollo or Volt interfaces, applying tape emulation and summing at the mix bus. It is a Windows desktop DAW built around UAD plug-in processing.

## Requirements
​
| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit |
| CPU | Intel Core i5 or AMD Ryzen 5 | Intel Core i7 or AMD Ryzen 7 |
| RAM | 8 GB | 16 GB or more |
| Audio interface | Any ASIO device | Universal Audio Apollo or Volt |
| Storage | 20 GB free, 7200 rpm HDD | 50 GB free, NVMe SSD |
| Display | 1280x800 | 1920x1080 or higher |

## Recipes

### Recipe 1: Create a multitrack session from a template

Start a new project with pre-routed tracks and your usual bus layout.

1. Launch Luna and choose **New Session** from the start screen.
2. Pick a template under **Session Template**, for example a 16-track band layout.
3. Set the sample rate to 48 kHz and confirm the session folder location.
4. Click **Create** and save with **File > Save As** before recording.

**Gotcha:** Templates store interface assignments, so a session created on Apollo will prompt for remapping when opened on a Volt.

### Recipe 2: Record a vocal take with tape emulation armed

Capture a clean vocal while the Studer tape sound is printed to the monitor path.

1. Arm the vocal track and set input monitoring to **Auto**.
2. Insert the **Studer A800** tape extension on the track and pick a tape formula.
3. Set the record level so peaks sit around -12 dBFS on the track meter.
4. Press **Record** and capture the take, then stop with the spacebar.

**Gotcha:** Tape extensions on the record path add latency, so enable **Low Latency Monitoring** on the interface to avoid a delayed headphone mix.

### Recipe 3: Punch in a corrected guitar phrase

Replace a mistaken bar without overwriting the rest of the take.

1. Position the playhead just before the bad phrase and press **P** to set a punch point.
2. Enable **Loop Record** and set the loop range to the phrase boundaries.
3. Arm the track, roll playback, and play along until the loop captures a clean pass.
4. Open the take lanes with **View > Take Lanes** and promote the best take.
​
**Gotcha:** Crossfades are not created automatically at the punch boundary, so drag a short fade on each edge to avoid clicks.

### Recipe 4: Build a mix with the Summing extension

Route tracks through the Luna summing mixer for console-style gain staging.

1. Create a bus and assign the drum, bass, and guitar tracks to it.
2. Insert the **Summing** extension on the bus master.
3. Trim each track fader so the summing input meter stays below 0 VU.
4. Balance levels across the bus, then print the mix with **File > Export**.

**Gotcha:** Summing extensions consume DSP, so check the UAD meter and freeze unused plug-ins if you run out of processing.

### Recipe 5: Set up cue mixes for two headphone destinations

Send separate monitor mixes to a vocalist and a drummer from one interface.

1. Open the **Cue Mix** panel from the interface section of the mixer.
2. Assign Cue 1 to the vocalist's headphone output and Cue 2 to the drummer's.
3. Use the send knobs on each track to build independent balances per cue.
4. Solo each cue to verify the mix before tracking resumes.

**Gotcha:** Cue mixes follow pre-fader sends by default, so fader moves made during playback will not change what performers hear.

### Recipe 6: Export stems for an external mix engineer

Deliver individual track files with consistent levels and no master processing.

1. Select the tracks to export and choose **File > Export Stems**.
2. Set the format to WAV, 24-bit, and match the session sample rate.
3. Disable master bus processing and confirm the export start and end points.
4. Choose the destination folder and click **Export**.

**Gotcha:** Export Stems renders post-fader by default, so reset faders to unity if the receiving engineer expects raw multitracks.
​
## FAQ
​
### Does Luna need an Apollo interface to work?

Luna runs with any ASIO audio device, but tape extensions, summing, and low latency monitoring are tied to Universal Audio hardware.

### Can I open Pro Tools or Logic sessions in Luna?

Luna does not import native sessions from other DAWs. Export stems or AAF from the other application and import the files into a new Luna session.

### Where does Luna store its recordings and session data?

Sessions are saved to the folder you choose at creation. Audio files live inside a Media subfolder, and moving a session requires moving the entire folder.

### Can I use third-party VST plug-ins in Luna?

Luna hosts UAD and UADx plug-ins natively, and VST3 support depends on the Luna version, so check the plug-in list in the browser before relying on a third-party chain.

## Notes

Universal Audio and Luna are trademarks of Universal Audio, Inc. Feature names, extension availability, and system requirements are set by Universal Audio and may change between releases. This page is an independent guide and is not affiliated with Universal Audio.

<!-- m:5685ec05aa -->

