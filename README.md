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

```bash
git clone https://github.com/Shinghki/fitlog.git
cd fitlog
pip install pytest
```

## Usage

Run the app with no arguments to launch the interactive menu:

```bash
python fitlog.py
```

You will see:
Just enter a number and follow the prompts.

You can also run commands directly:

```bash
python fitlog.py water 32
python fitlog.py workout pilates 50
python fitlog.py workout walking 30 1.8
python fitlog.py summary
```

## Examples

**Example 1 — Logging a morning workout and water:**

**Example 2 — Viewing today's summary:**

**Example 3 — Viewing history:**

## Running Tests

```bash
pytest test_tracker.py -v
```

All 8 tests should pass.

## Known Limitations and Future Ideas

- Currently only runs on a laptop/desktop via the terminal — a mobile app version 
  would make daily logging much more convenient
- No way to edit or delete a log entry if you make a mistake
- Could add weekly or monthly summary views in the future
- Goal setting (e.g. "drink 64 oz per day") would be a useful addition