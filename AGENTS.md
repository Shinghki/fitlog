# AGENTS.md — How I Used AI in This Project

## Overview

I used Claude (by Anthropic) as my primary AI assistant throughout this project.
This was my first time building a real Python project from scratch, so I leaned
on it heavily for guidance and structure.

## Where AI Helped

**Project idea and planning**
I came in knowing I wanted to build something health related around the activities
I actually do — pilates, tennis, and yoga. Claude helped me shape that idea into
a realistic scope for a beginner project and suggested the JSON file approach for
storing data, which turned out to be very manageable.

**Writing the code**
Claude wrote the initial versions of tracker.py and fitlog.py and walked me through
what each part did. I would not have known how to use argparse or structure a JSON
file on my own at this point in my learning.

**Interactive menu**
This was actually my own idea — I asked Claude to add a looping menu so I wouldn't
have to type long terminal commands every time. That made the app much more useful
for me personally.

**Tests and CI/CD**
Claude wrote the test suite and the GitHub Actions workflow. I learned what pytest
fixtures do and why testing with a temporary file matters instead of using real data.

**GitHub setup**
Claude walked me through every git command and helped me fix issues along the way,
including a token permissions error when pushing the workflow file.

## Where It Got Complicated

At one point I accidentally edited the wrong folder in VS Code — I was still in my
course labs repo instead of the new fitlog folder. Claude helped me realize the
mistake by looking at the file structure I shared.

There was also a moment where the middle of fitlog.py got deleted when I was making
edits, and Claude caught it by looking at what I pasted and providing the complete
correct version.

## What I Learned

- How Python projects are structured across multiple files
- How argparse works for command line tools
- How to read and write JSON files in Python
- What pytest fixtures are and why they matter
- How GitHub Actions automates testing on every push
- That scope matters — keeping the project small and focused made it actually work

## Reflection

I could not have built this alone at my current skill level, and I want to be honest
about that. But I understood every decision we made along the way, asked for changes
based on what I actually wanted (like the interactive menu and adding my specific
workouts), and debugged problems by sharing real error messages. The final product
is something I will actually use.