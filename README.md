# Truck Schedule Board

A simple drag-and-drop web app for tracking daily truck pickups and deliveries.

## Features
- Drag-and-drop stops between trucks
- Track Customer/Account, Driver, Notes / Exceptions
- Manage truck names (add, rename, remove)
- Per-day storage (local to your browser)
- Export/Import day as JSON so anyone can load the same schedule

## How to use
1. Open the HTML file in a browser, or enable GitHub Pages for a shared link.
2. Pick the date.
3. Click **+ Add Stop**, fill in customer, optional driver, notes, and assign a truck (or leave unassigned).
4. Drag cards between columns to reassign.
5. Use **Manage Trucks** to set your truck names.
6. **Export Day** downloads a JSON you can send to others; they use **Import Day** to load it.

Data stays in each browser's localStorage. Export/Import is the easy way to share a day's board.

## Host it for free (recommended)
1. In this repo go to **Settings → Pages**.
2. Source: Deploy from a branch → `main` / `/ (root)`.
3. Save. In a minute or two the site will be live at:
   https://danowhip.github.io/truck-schedule-board/

Everyone can open that URL. Each person still has their own local data unless you share via Export/Import.
