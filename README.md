# FitLog 🏋️

A personal command-line health tracker for logging daily workouts and water intake.

## What it does

FitLog is a simple tool for tracking your daily fitness habits from the terminal. 
It was built around the activities I actually do — pilates, tennis, yoga, walking, 
running, and lifting — because keeping track of workouts and water intake in a notes 
app is slow and disorganized. FitLog asks you everything through a guided menu, so 
logging a workout takes seconds instead of typing out a messy note.

You can log water intake in ounces, record workouts with time and distance (for 
walking and running), view a summary of today's activity, and look back at your 
full history by date.

## Installation

Make sure you have Python 3.10 or higher installed. Then clone the repo and install 
pytest for running tests:

    git clone https://github.com/Shinghki/fitlog.git
    cd fitlog
    pip install pytest

## Usage

Run the app with no arguments to launch the interactive menu:

    python fitlog.py

You will see:

    🏋️  Welcome to FitLog!

    What would you like to do?
      1. Log water
      2. Log a workout
      3. View today's summary
      4. View all history
      5. Quit

Just enter a number and follow the prompts.

You can also run commands directly:

    python fitlog.py water 32
    python fitlog.py workout pilates 50
    python fitlog.py workout walking 30 1.8
    python fitlog.py summary

## Examples

**Example 1 — Logging a morning workout and water:**

    Enter 1, 2, 3, 4, or 5: 2
    Workout types: walking, running, tennis, yoga, pilates, lifting
    What type of workout? yoga
    How many minutes? 60
    Logged yoga for 60 min.

    Enter 1, 2, 3, 4, or 5: 1
    How many ounces of water? 24
    Logged 24.0 oz of water. Total today: 24.0 oz

**Example 2 — Viewing today's summary:**

    Enter 1, 2, 3, 4, or 5: 3

    === Summary for 2026-04-27 ===
    💧 Water:    64.0 oz
    🏃 Workouts: 2 session(s), 110 min total
       - Yoga       60 min
       - Tennis     50 min

**Example 3 — Viewing history:**

    Enter 1, 2, 3, 4, or 5: 4

    === Your FitLog History ===

    📅 2026-04-27
       💧 Water:    64.0 oz
       🏃 Workouts: 2 session(s), 110 min total
          - Yoga       60 min
          - Tennis     50 min

    📅 2026-04-26
       💧 Water:    32.0 oz
       🏃 Workouts: 1 session(s), 60 min total
          - Pilates    60 min

## Running Tests

    pytest test_tracker.py -v

All 8 tests should pass.

## Known Limitations and Future Ideas

- Currently only runs on a laptop/desktop via the terminal — a mobile app version 
  would make daily logging much more convenient
- No way to edit or delete a log entry if you make a mistake
- Could add weekly or monthly summary views in the future
- Goal setting (e.g. "drink 64 oz per day") would be a useful addition