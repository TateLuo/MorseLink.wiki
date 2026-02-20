MorseLink User Manual (v1.9.0)

Applicable Version: MorseLink 1.9.0
Platform: Windows Desktop (PySide6-based)

1. Software Overview

MorseLink is a desktop application that integrates “online Morse QSO” with “stage-based training.” Its main features include:

* Online communication via MQTT channels
* CW transmission (mouse button / keyboard keying)
* Send/receive visualization and decoding panels
* Structured training system (beginner tutorial, Rx/Tx training, scoring and unlock system)
* QSO log management (filtering, export, timeline replay, batch delete with undo)
* Connector (serial port) key mapping configuration

[Image Placeholder-01] Main interface overview (menu bar, online QSO page, training entry)

2. Environment and Dependencies

2.1 Runtime Environment

* Operating System: Windows 10/11 (recommended)
* Python: 3.11+ recommended
* Audio device: Required for tone playback
* Network: Required for online QSO and update checks

2.2 Python Dependencies (Running from Source)

Run in the project root directory:

```powershell
pip install PySide6 numpy sounddevice paho-mqtt pyserial requests packaging
```

3. Launch

From the project root directory:

```powershell
python main.py
```

On startup, the application automatically checks for updates (if online). If a newer version is available, a notification dialog will appear.

[Image Placeholder-02] Startup screen and update notification dialog

4. Menu Structure

* Settings
* QSO Logs
* Online QSO
* Start Training
* Help
* About

5. First-Time Setup (Recommended Workflow)

6. Open Settings → Call Sign and Password Settings, enter your call sign and password, then save.

7. Open Settings → Server Settings and confirm the MQTT server address and port.

8. Open Settings → Transmission Settings and adjust WPM to a comfortable speed.

9. Open Settings → General Settings and confirm keying key, tone, and display options.

10. Switch to Online QSO and click Connect to Server.

11. Hold Click to Transmit or use the keyboard to send Morse.

12. Switch to Start Training, complete the beginner tutorial, then proceed to Unit training.

[Image Placeholder-03] First-time setup flow (Settings → Connect → Transmit)

6. Settings Details

6.1 Call Sign and Password Settings

Path: Settings → Call Sign and Password Settings

* Call sign cannot be empty
* Password length: 6–32 characters
* Must confirm password (both entries must match)
* Both call sign and password must be valid for online QSO

[Image Placeholder-04] Call sign and password settings window

6.2 General Settings

Path: Settings → General Settings

Configurable items:

* Font size
* Keying mode: Straight Key / Single Paddle / Iambic A / Iambic B
* Post-receive transmit lockout (ms)
* Keyboard transmit key (captured interactively)
* Transmit tone enable
* Receive tone enable
* Message display and translation toggle
* Morse animation toggle
* Tone frequency (Hz)

Additional notes:

* Single paddle dual-press strategy is fixed to DAH priority
* Restoring factory settings will reset training progress and clear QSO logs upon saving

[Image Placeholder-05] General settings window (including factory reset prompt)

6.3 Transmission Settings

Path: Settings → Transmission Settings

* Adjust WPM via slider (5–60)
* The system automatically calculates and displays:

  * Dot duration
  * Dash duration
  * Letter spacing
  * Word spacing

Core formula: dot (ms) ≈ 1200 / WPM.

[Image Placeholder-06] Transmission settings window (before and after WPM adjustment)

6.4 Server Settings

Path: Settings → Server Settings

Supported features:

* Protocol: mqtt / mqtts
* Add/edit/delete server entries
* Select active server
* TLS certificate validation (for MQTTS)
* Optional CA certificate file path

Notes:

* At least one server entry must remain
* When certificate validation is enabled, the CA file path must exist

[Image Placeholder-07] Server settings window (MQTT and MQTTS examples)

6.5 MorseLink Connector Settings (Serial Port)

Path: Settings → MorseLink Connector Settings

Recommended workflow:

1. Select serial port and refresh list
2. Click Read Keys to load current device configuration
3. Set Key 1 / Key 2 (keyboard/mouse/function key)
4. Click Write Keys to send configuration to the device

Notes:

* Controls are locked during serial operations
* Wait until read/write completes before closing the dialog

[Image Placeholder-08] Connector settings window (read/write process)

7. Online QSO Guide

Path: Online QSO (menu)

7.1 Page Layout

* Left panel: Send/receive content, decoded text, symbol decision, raw dot/dash stream, visualization
* Right panel: Station status, frequency control, channel operations, CW transmission

Center frequency range: 7000–7300 kHz.

7.2 Connect and Disconnect

1. Ensure call sign and password are configured
2. Click Connect to Server
3. Status will show: Connecting → Connected / Failed / Timeout
4. When connected, button changes to Disconnect

7.3 Transmission Methods

* Mouse: Hold Click to Transmit (release to stop)
* Keyboard: Use configured key in General Settings

Keying mode follows the selection in General Settings.

7.4 Decoding and Display

* Decoded Result: Latest decoded text tail
* Symbol Decision: Most recent symbol decision sequence
* Raw Dot/Dash: Recent raw Morse sequence
* Clear: Clears current display

7.5 Frequency and Sideband

* Adjust center frequency via slider
* Supports ±5 kHz sideband mapping for nearby signals

[Image Placeholder-09] Online QSO page (connected state, transmitting, decode panel)

8. Training System Guide

Path: Start Training (menu)

8.1 Beginner Tutorial

First-time users enter the tutorial automatically:

* Learn character dot/dash mappings
* Click characters to preview audio
* Manually assemble dot/dash sequences and play
* Option to complete tutorial or skip

[Image Placeholder-10] Beginner tutorial page

8.2 Course Map

* Stage switching (Beginner / Elementary / Intermediate / Advanced)
* Unit card states: Current, Completed, Available, Locked
* Displays current goal, new characters, daily target, streak days, total XP
* Click a Unit card or Start Training to enter

8.3 Training Process

Typical Unit steps include:

* Rx Recognition
* Tx Rhythm
* Rx Speed-Up
* Boss Units use a no-hint workflow

Rx Training (dictation):

* Click Play to hear the prompt
* Enter answer and click Submit
* Click Next for the next question

Tx Training (transmission):

* Hold transmission key or use keyboard
* System records sent sequence and decoding result
* Submit to receive accuracy, rhythm, and total score feedback

[Image Placeholder-11] Training session page (Rx and Tx)

8.4 Scoring and Unlock Rules

Settlement page shows:

* Accuracy
* Rhythm score
* Grade (A/B/C)
* XP gained
* Streak
* Unlock status

Thresholds:

* Unit unlock: Accuracy ≥70% and Rhythm ≥65
* Stage unlock (Boss): Accuracy ≥75%, Rhythm ≥70%, Total ≥75

Scoring formula:

Unit total score = 0.7 × Accuracy + 0.3 × Rhythm

Grades:

* A ≥90
* B ≥75
* C otherwise

Stars:

* A = 3 stars
* B = 2 stars
* C = 1 star

XP:

* Normal Unit: +10 XP
* Boss Unit: +30 XP
* Daily goal reward: +20 XP (default daily goal: 3 Units)

[Image Placeholder-12] Training result page (pass and fail examples)

9. QSO Log Management

Path: QSO Logs (menu)

Features:

* Keyword filtering (call sign / translation / raw code)
* Direction filtering (sent / received)
* Time range filtering
* Pagination
* Detailed view (full translation, full raw code)
* Copy translation or raw code
* Timeline visualization replay (if timing data exists)
* Batch delete with undo
* Export CSV (selected or filtered records)

[Image Placeholder-13] QSO log window (filtering, details, export)

10. Help and About

10.1 Help Menu

* Common phrases reference table (searchable, double-click to copy)
* Morse reference table
* User guide (opens project Wiki)

10.2 About

* View version number
* One-click copy version
* Check for updates
* Open GitHub repository / Releases / Wiki

11. Data Files and Backup

Key files:

* Configuration: resources/config/config.ini
* Database: resources/database/database.db

Recommendations:

1. Back up both files before upgrading or reinstalling.

2. To reset training and QSO history, use General Settings → Restore Factory Settings and save.

3. For exporting QSO logs only, use the CSV export function in the QSO Logs page.

4. Frequently Asked Questions

12.1 Unable to Connect to Server

* Verify call sign and password
* Check protocol, server address, and port
* For mqtts, verify TLS configuration
* Check local network connectivity and firewall rules

12.2 No Sound or No Transmission Tone

* Check system audio output device
* Verify transmit/receive tone settings in General Settings
* Confirm sounddevice and numpy are installed

12.3 Keyboard Transmission Not Working

* Re-capture transmission key in General Settings
* Verify current keying mode
* Ensure transmission is not blocked (e.g., during post-receive lockout)

12.4 Serial Connector Read Failure

* Confirm correct port and no other software is using it
* Replug device and refresh port list
* Do not close dialog during read/write

12.5 Training Completed but Next Stage Not Unlocked

* Verify if it is a Boss Unit
* Confirm stage thresholds (accuracy/rhythm/total) are met
* Check overall stage progress (Unit or stage XP)

13. Version and Revision

Manual Version: v1.0
Program Version: v1.9.0
Generated Date: 2026-02-20

Summary of Key Points

MorseLink integrates MQTT-based online Morse communication with a structured training system. It supports multiple keying modes, configurable WPM timing, TLS-secured MQTT connections, serial connector mapping, detailed QSO log management, and a gamified progression system with XP, grades, and unlock thresholds. Back up config.ini and database.db before upgrades to prevent data loss.
