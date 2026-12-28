This read me file will explain on how to use it and how it install it
# Dead by Daylight Killer Perk Tracker

A lightweight, external companion tool for *Dead by Daylight* players that helps you figure out the Killer's 4 perks during a match based on the clues you spot in-game.

> **Is this safe to use? (EAC Safe)**
> **Yes.** This is **not** a game mod and does **not** touch game files, inject into your graphics, or read game memory. It runs completely separately from Dead by Daylight, so it will not trigger Easy Anti-Cheat (EAC) or risk your account.

---

## What It Does
* **Deduce Killer Perks:** Enter events you notice during a match (like a generator exploding after a hook or a survivor screaming) and the tracker shows the matching perks to help you narrow down the Killer's loadout.
* **Skip Specific Killers:** Don't want the tracker active against certain Killers? Add them to your personal ignore list (`disabled_killers`) and it will automatically pause for those matches.
* **Always Up-to-Date:** Edit the included `perks.json` file anytime to add new perks, clues, or tweak your ignored Killers.

---

## How to Install & Run (Windows)

### Step 1: Install Python (One-Time Setup)
1. Go to [python.org/downloads](https://www.python.org/downloads/) and download the latest Python installer.
2. Run the installer.
3. **Important:** Before clicking *Install Now*, check the box at the bottom that says **"Add Python to PATH"**.

### Step 2: Download the Tracker
1. Scroll to the top of this GitHub page and click the green **`<> Code`** button.
2. Click **Download ZIP**.
3. Right-click the downloaded `.zip` file and choose **Extract All...** (extract it somewhere easy to find, like your Desktop).

### Step 3: Start the Tracker
1. Open the extracted folder.
2. Click the address bar at the top of the folder window, type `cmd`, and press **Enter** to open a Command Prompt inside that folder.
3. Type the following command and press **Enter**:
   ```bash
   python tracker.py
   How to Use It During a MatchWhen the match starts, type the name of the Killer you are facing (e.g., The Trapper) and press Enter.If that Killer is on your ignore list, the tracker will pause automatically.As you notice things happening in the match, pick a clue from the list shown on screen (for example: gen_explodes_after_hook) and press Enter.The tracker will display the possible Killer perks matching that clue.How to Disable Certain KillersIf you don't want the tracker to run against specific Killers:Open the perks.json file in Notepad.Find the "disabled_killers" section near the top:"disabled_killers": [
  "The Nurse",
  "The Legion"
]
Add or remove any Killer names inside the brackets (keep each name in quotes with a comma between them).Save the file and restart tracker.py.Troubleshooting'python' is not recognized...: You likely forgot to check "Add Python to PATH" when installing Python. Run the Python installer again, choose Modify, and make sure PATH is enabled.Clue not found: Check your spelling—clues must match the exact text shown in the tracker window (including underscores _).Coming SoonFull roster of all Killers and perksClickable floating overlay window (so you don't have to alt-tab)In-game hotkeys for faster tracking
