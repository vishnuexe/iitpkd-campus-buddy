# Live app data

The Android app and the web app both read these two files. Change one and push it to `main`. Then:

- **The web app** shows the change on its next load.
- **The Android app (v1.8 or later)** picks it up the next time someone opens it, or within about 3 hours for the widgets.

You don't need a new APK.

| File | What it holds |
| --- | --- |
| `mess.json` | Meal names and serving hours, and each mess's menus |
| `bus.json` | The shuttle timetable and the Palakkad Town / Wise Park trips |

You can edit them straight on github.com: open the file, click the pencil icon, then **Commit changes**.

**Safety net:** if a file has a mistake (a missing comma or quote, a bad time), the app ignores it and keeps the last good copy. Nothing breaks, but your change won't show up either. Paste the file into <https://jsonlint.com> to check it before committing.

## mess.json

```jsonc
{
  "format": 1,                    // leave at 1
  "updated": "2026-12-14",        // date you last edited (for reference)
  "meals": {                      // names and hours, 24-hour "HH:MM"
    "breakfast": { "label": "Breakfast", "opens": "07:20", "closes": "09:30" },
    "lunch":     { ... }, "tea": { ... }, "dinner": { ... }
  },
  "messes": {
    "nila": {
      "provider": "...", "rate": "...", "note": "...",
      "rotation": { ... },        // which menu a date uses (below)
      "menus": {
        "week13": {
          "label": "Week 1 & 3 menu",
          "days": { "monday": { "breakfast": "...", "lunch": "...", "tea": "...", "dinner": "..." }, ... },
          "common": { "breakfast": "...", ... }   // "Every day also includes"
        },
        "week24": { ... }
      },
      "specialDays": {            // optional one-off changes, e.g. a festival
        "2026-12-25": { "label": "Christmas special", "dinner": "..." }
      }
    },
    "kedaram": null               // replace null with a menu like "nila" to show Kedaram
  }
}
```

Keep the meal keys `breakfast`, `lunch`, `tea`, `dinner` and the day keys `monday` … `sunday` exactly as written. The text inside them is free.

**Rotation options:**

- **A single menu every week:** `{ "type": "fixed", "menu": "week13" }`.
- **By week of the month,** with weeks starting on Sunday. This is the current setup. In the example, week 1 is the 1st through the first Saturday:
  `{ "type": "weekOfMonth", "weekStart": "sunday", "weeks": { "1": "week13", "2": "week24", "3": "week13", "4": "week24", "5": "week13", "6": "week24" } }`
- **Strict alternation:** each week takes the next menu in `cycle`. The week containing `start` gets the first one:
  `{ "type": "alternateWeeks", "start": "2026-12-13", "cycle": ["week13", "week24"] }`

## bus.json

```jsonc
{
  "version": 1,                   // leave at 1
  "effectiveDate": "2026-07-29",  // when this timetable starts
  "shuttle": {
    "working":  { "nilaToSahyadri": ["07:45", ...], "sahyadriToNila": [ ... ] },
    "saturday": { ... },          // Saturdays and holidays
    "sunday":   { ... }
  },
  "specialRoutes": { ... }        // Palakkad Town / Wise Park trips
}
```

Times are 24-hour `"HH:MM"`, in order. Times after midnight (such as `"00:00"`) go at the end.

**Imports on the phone:** someone may have pasted a timetable into the app. If it has an `effectiveDate` later than this file's, the app keeps using theirs, so update `effectiveDate` whenever you post a new timetable.
