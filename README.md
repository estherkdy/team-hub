# Team Hub

A self-contained, single-file web app that gives an AV programming team a shared, always-current view of project status and internal documentation — no server, no database, no external dependencies.

**Live demo:** https://estherkdy.github.io/team-hub/

## What it does

**Room / Project Tracker** — track every room or project by type, status (Not Started / In Progress / Tested / Deployed), owner, and notes, with live counts and filtering/search.

**Knowledge Base** — a searchable, categorized library of internal guides (device configuration, troubleshooting, naming conventions, deployment checklists) so the same standards get followed on every room.

**Data persistence** — all data is stored locally in the browser (`localStorage`); an Export/Import button lets the team back up or hand off the data as a JSON file.

## Why

Built to replace scattered notes and inconsistent naming/config practices across a multi-room AV deployment with one shared source of truth the whole team could open and trust.

## Tech

Vanilla HTML, CSS, and JavaScript — no build step, no framework, no backend. Open `index.html` in any browser to run it, or host it anywhere as a static file (this repo is deployed via GitHub Pages).

## Running locally

Just open `index.html` in a browser — that's the whole app.
