# homework-timetable

A skill for Claude that turns a folder of homework into a realistic day-by-day timetable.

## What it does

1. Reads every assignment file and screenshot, and counts the actual questions
2. Compares the total work with the time you have
3. Asks you questions in short rounds: deadlines, weak topics, days off, daily limit
4. Builds a day-by-day plan with tick boxes, start times you can change and a progress bar

It keeps days off empty, finishes deadline work at least a day early, and picks questions for your weak topics when there is too much to do.

## Install

**Claude app:** download this repo, zip the `homework-timetable` folder that contains `SKILL.md`, and upload the zip as a skill in Claude's settings.

**Claude Code:** copy that same folder into `~/.claude/skills/`.

## Use

Attach your homework files and say something like:

> Make me a homework timetable
