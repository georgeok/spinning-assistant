# Spinning Assistant
<table>
  <tr>
    <td align="center">
      <img height="450" alt="ss_prep" src="https://github.com/user-attachments/assets/e8f14522-c803-4de9-8e50-e04aacde4078" />
    </td>
    <td align="center">
     <img height="450" alt="ss_ready" src="https://github.com/user-attachments/assets/405bbf9d-1dfa-4cd3-99de-0d639790f95a" />
    </td>
    <td align="center">
     <img height="450" alt="ss_up" src="https://github.com/user-attachments/assets/437ada6d-23a8-4fca-a650-ab49df112646" />
    </td>
   <td align="center">
     <img height="450" alt="ss_down" src="https://github.com/user-attachments/assets/31f20d81-b588-449b-8806-761d87ee81da" />
    </td>
    <td>
     <img height="450" alt="ss_complete" src="https://github.com/user-attachments/assets/7f987511-ce05-429e-9688-25df69d29b22" />
    </td>
  </tr>
  <tr>
    
  </tr>
</table>
 
 



A single-file interval timer for spinning and cycling workouts. You set how long to stand up (high) and sit down (low), how many reps per round, and the break between rounds. The app tells you when to switch with colors, an animated bike, and distinct beeps, so you don't have to watch the screen.
 
No build step, no backend, no account. It's one HTML file: `spin-helper.html`.
 
## What it does
 
- **Rounds with their own settings.** Each round has its own seconds standing high, seconds sitting low, and number of reps. One rep is one high interval followed by one low interval.
- **Get ready countdown** before the first interval (default 5 s).
- **Break between rounds** (default 60 s). Set it to 0 to skip breaks.
- **Everything is in seconds** and configurable. The setup screen shows the total workout time.
- **Live timer** with the current phase, round, rep, a progress bar for the interval, and the next interval coming up.
- **Elapsed time** (e.g. `Elapsed 3:25 / 12:30`). This is real time spent. If you skip an interval, only the part you actually did counts. Paused time isn't counted either. The second number is the planned total.
- **Controls:** pause/resume, skip the current interval, stop and go back to setup.
- **Share a program by QR code.** A coach builds the program, shows the QR code, and you scan it with your phone camera to open the app with everything pre-filled.
- **Saves your settings** in the browser, so they're there next time.
- **Greek and English.** The app uses Greek when your browser's primary language is Greek and English for all other languages.
 
## The visual and audio cues
 
| Phase | Background | Animation | Sound |
|---|---|---|---|
| Stand high | Green | Bike doing a wheelie, rider standing | Three beeps rising in pitch |
| Stand low | Red | Road bike, rider flat and tucked | Three beeps falling in pitch |
| Break | Blue | None | Two long beeps, same pitch |
| Get ready | Blue | None | One short beep |
| Done | Green | None | Triple beep |
 
The last 3 seconds of every interval get a short countdown beep. Phones that support it also vibrate on each change, and the app asks the browser to keep the screen on while running.
 
On an iPhone, the silent switch can mute web audio. Turn it off or raise the volume if you hear nothing.
 
## How to use it
 
1. Open the app.
2. Set the get-ready time and the break length at the top.
3. Edit the first round (high seconds, low seconds, reps). Use **Add round** to add more. A new round copies the previous one, so you only change what's different. Use **×** to remove a round.
4. Press **Start**.

Open **Saved workouts**, enter a name, and choose **Save** to keep a copy of the current workout. Select a saved name to load it into the builder. Save again under the same name to update it, or use a new name to keep a variation. Saved workouts stay in this browser on this device. Clearing the site's browser data removes them.
 
## Sharing a program with a QR code
 
1. Build the program on the setup screen.
2. The QR code is visible below the rounds and updates as you edit.
3. The other person scans the QR code with their phone camera. The app opens with the same program loaded.
 
Press **Share workout** to open your device's share menu or copy the link to your clipboard.
 
### Code format
 
The program is stored in the link as a plain code after the `#`:
 
```
p-PREP-REST-HIGH-LOW-REPS-HIGH-LOW-REPS-...
```
 
Example: `p-5-60-30-30-6-20-40-4` means
 
- 5 s get ready
- 60 s break between rounds
- Round 1: 30 s high, 30 s low, 6 reps
- Round 2: 20 s high, 40 s low, 4 reps
 
Each number can be up to 4 digits. Invalid codes are rejected with a message instead of loading.
 
### Things to know
 
- If the page is hosted as a private Claude artifact, only you can open it. Share the artifact first, otherwise the QR code will lead others to a page they can't open.
- The share link is hardcoded in the `BASE` constant near the top of the script. If you host the file somewhere else, change `BASE` to your own URL.
- A code loaded from a link is applied once. If you edit the program afterwards and reload, your edits are kept instead of being overwritten by the old link.
 
## Hosting it yourself
 
Put `spin-helper.html` on any static host (GitHub Pages, Netlify, an S3 bucket) or just open it from your phone's files. Then update `BASE` if you want QR sharing to point at your copy.
 
The only external dependency is the [qrcode-generator](https://github.com/kazuhikoka/qrcode-generator) library, loaded from jsDelivr for the QR code. Without internet access the timer still works, but the QR code won't be drawn.
 
## Technical notes
 
- Plain HTML, CSS and JavaScript in one file. No framework.
- The timer runs off the system clock (`performance.now()`), not by counting ticks, so it stays accurate if the browser throttles timers.
- Sounds are generated with the Web Audio API. There are no audio files.
- The bikes are inline SVG animated with CSS.
- Settings are stored in `localStorage` under `spinhelper.v1`.
- Light and dark themes follow the system setting on the setup screen. During a workout the background color is the phase color.
 
## Known limitations
 
- Pausing and skipping are per interval. There's no going back to a previous interval.
- Browsers can still suspend a tab if the phone locks. The screen wake lock helps, but keep the app open and the screen on during a workout.
- The wake lock and vibration depend on the browser. Safari on iPhone doesn't support vibration.
 
