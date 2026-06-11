# MyFirstAI

My first AI project, created using Cursor. The repository contains two small, independent pieces:

## `index.html` — Hello HackerU page

A standalone demo page with a button that shows a toast message and changes the
background to a random color on each click.

**Run it:** open `index.html` in any browser — no build step or server needed.

## `Discover Weekly Archive.json` — n8n workflow

An [n8n](https://n8n.io) workflow that runs every Monday at 08:30 and archives the
tracks from your Spotify **Discover Weekly** playlist, so they aren't lost when the
playlist refreshes.

**Use it:** in n8n, go to *Workflows → Import from File*, select the JSON file, and
connect your own Spotify credentials to the Spotify nodes before activating it.
