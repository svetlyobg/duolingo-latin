# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A personal log of English–Latin phrases from Duolingo lessons. All content is in [duolingo-latin.md](duolingo-latin.md). There is no code, build, lint or test setup.

The `duolingo-latin-log` skill covers the main task (turning lesson screenshots into new entries). Use it when screenshots arrive.

## File structure

1. `# Grammar notes`: explanations in plain English, grouped under `##` subsections, with short Latin examples and small tables for endings.
2. A `#############################` separator line.
3. The phrase log, under `# Section …` and `##` lesson headings.

## Editing rules

- Pair format, one per line with a blank line between pairs: `*en*= <English> *lat*= <Latin>`
- Append new pairs at the very bottom, in batch order. Do not insert them into earlier sections, and do not move, reorder or deduplicate existing ones.
- A pair is already present if English and Latin both match after lowercasing and removing everything but letters and digits. A different word order, different English wording or an added *ego*/*tu* makes it a new pair, so near-duplicates are intentional.
- Log the correct Latin (Duolingo's corrected answer), not a mistyped attempt.
- Grammar notes: add only points not already covered, extending an existing bullet or table where one fits.
- The file is UTF-8 with CRLF line endings. Keep them.
- Commit only when asked.
