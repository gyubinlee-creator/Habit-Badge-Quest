# Habit Badge Quest

A gamified habit tracker. Complete every habit scheduled for a category today to earn that category's badge. Collect tiers, build streaks, level up, and review your history by week or month.

Single static `index.html`. No build step, no dependencies, no backend.

## Features

- **Category badges:** finish all of a category's habits for the day to earn its badge (one per category per day).
- **Character companions:** each category has a shape character whose face changes as you progress (sleepy, curious, beaming).
- **Tiers:** Sprout (1), Bronze (7), Silver (14), Gold (30), Diamond (100 badges) with progress bars.
- **Streaks and levels:** per-category streaks, an all-clear streak, and XP levels.
- **Weekly schedules:** set which weekdays each habit applies to. Rest days never break a streak.
- **History:** weekly and monthly views with a calendar heatmap, per-habit completion rates, and a daily log.
- **Edit past days:** tap any past date to check or uncheck habits; badges, streaks, and XP recalculate.
- **Daily note:** one line per day, shown in your history.
- **Insights:** average completion, longest streaks, best and weakest weekday, most and least consistent habits, weekday and 8-week trend charts.
- **Backup and restore:** export all data as JSON text, import by paste or file.
- **Bilingual:** Korean and English toggle, remembered per browser.
- **Dark mode:** Auto (follows your device), Light or Dark, set in Settings.
- **Focused pages:** a sidebar (a top-right menu button on phones) switches between Today, History, Badges and Settings.

## Getting started

Open `index.html` in any modern browser.

To host it with GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.

## Data and privacy

- All data is stored in your browser's `localStorage`. Nothing is sent to a server.
- Data is per browser and per device. It does not sync, and clearing site data erases it. Use **Export** regularly to keep a backup.
- To move data to another device, **Export** on one and **Import** on the other.

Storage keys: `habit-badge-quest-v1` (data), `habit-badge-quest-lang` (language).

## Tech notes

- Vanilla HTML, CSS, and JavaScript in a single file.
- Fonts loaded from CDNs, with system fallbacks if offline:
  - Source Serif 4 (headings) and Inter (body) via Google Fonts
  - Nanum Square for Korean via jsDelivr (`typeface-nanum-square`)
- Badge, streak, and XP values are recalculated from the stored daily records and schedules.

## Project structure

```
.
├── index.html       # the whole app
├── manifest.json    # "Add to Home Screen" settings (name, colors, icons)
├── icons/           # character icon (SVG + 180/192/512 px PNG)
└── README.md
```

After adding the page to a phone's home screen, it opens full-screen like an app with the character icon. If you already added an earlier version, remove it and add it again to refresh the icon.

## Customizing

- **Palette:** edit the `COLORS` array and the CSS variables in the `:root` blocks.
- **Tiers:** edit the `TIERS` array (badge counts and names live in the `I18N` strings).
- **Default categories and habits:** edit `defaults()`.
- **Languages:** add a new key to the `I` translation object and a button in the header.

## License

Add a license of your choice before publishing (for example MIT).
